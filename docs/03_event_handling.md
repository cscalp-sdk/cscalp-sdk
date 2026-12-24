# 3. Обработка событий и потокобезопасность (Event Handling)

Модель событий **CScalp SDK** едина для всех пяти поддерживаемых площадок (Привод Бондаря, Prop-Broker, Binance, Bybit, OKX) и строится на двух интерфейсах обратного вызова:
* **`IDispatcherSlotEventsReceiver`** — уровень подключения и финансового состояния счёта (пример: [`PbSdkConsole/DispatcherSlotEventsReceiver.cs`](../PbSdkConsole/DispatcherSlotEventsReceiver.cs)).
* **`ILayerEventsReceiver`** — уровень конкретного инструмента: стакан, тики, позиция, сделки и ордера (пример: [`PbSdkConsole/LayerEventsReceiver.cs`](../PbSdkConsole/LayerEventsReceiver.cs)).

---

## 3.1. Получение финансовых показателей счёта (`OnFinDataUpdate`)

После подключения в метод `OnFinDataUpdate(IDispatcherSlot sender, object updateKey, IFinDataUpdate update)` начинают поступать данные о состоянии счёта.

### Особенности протокола финансовых обновлений:
1. **Ключ строки (`updateKey`):** один счёт может иметь несколько субсчетов, кошельков или валют. Каждый уникальный `updateKey` соответствует одной строке финансовой таблицы.
2. **Частичные (дельта) обновления:** в одном вызове может прийти только изменившееся поле (например, `FreeAssets` или `PnL`), остальные свойства `update` будут равны `null`.
3. **Схема поддерживаемых полей (`sender.FinDataUpdateSchema`):** битовая маска `FinDataUpdateType`, показывающая, какие поля поддерживает конкретная площадка.

```csharp
FinDataUpdateType schema = sender.FinDataUpdateSchema;

if (schema.HasFlag(FinDataUpdateType.TotalAssets) && update.TotalAssets.HasValue)
    model.TotalAssets = update.TotalAssets;       // Общий баланс счёта

if (schema.HasFlag(FinDataUpdateType.FreeAssets) && update.FreeAssets.HasValue)
    model.FreeAssets = update.FreeAssets;         // Свободные средства

if (schema.HasFlag(FinDataUpdateType.BlockedAssets) && update.BlockedAssets.HasValue)
    model.BlockedAssets = update.BlockedAssets;   // Заблокировано под заявки и маржу/ГО

if (schema.HasFlag(FinDataUpdateType.PnL) && update.PnL.HasValue)
    model.PnL = update.PnL;                       // Текущий финансовый результат

if (schema.HasFlag(FinDataUpdateType.Commission) && update.Commission.HasValue)
    model.Commission = update.Commission;         // Накопленная комиссия
```

> [!TIP]
> При отключении (`OnDisconnected` и `OnDisposed`) очищайте локальный кэш финансовых моделей, чтобы после переподключения не оставались устаревшие балансы.

---

## 3.2. Подписка на события инструмента (`LayerEventsReceiverSubscribtions`)

Свойство `LayerSubscriptions` в `ILayerEventsReceiver` задаёт битовую маску событий, которые робот получает от слоя `ILayer`:

```csharp
// Внимание: в имени перечисления в ядре ICore используется буква 'b' — Subscribtions (не Subscriptions)
readonly LayerEventsReceiverSubscribtions _layerSubscriptions =
    LayerEventsReceiverSubscribtions.Assets |
    LayerEventsReceiverSubscribtions.OrderStates |
    LayerEventsReceiverSubscribtions.OrderStock |
    LayerEventsReceiverSubscribtions.Position |
    LayerEventsReceiverSubscribtions.Replications |
    LayerEventsReceiverSubscribtions.Trades |
    LayerEventsReceiverSubscribtions.Ticks;
```
Если роботу не нужны тики (`Ticks`) или стакан (`OrderStock`), исключите эти флаги для снижения нагрузки на CPU.

---

## 3.3. Потокобезопасная работа со стаканом (`OnStockUpdate`)

Событие `OnStockUpdate(ILayer sender, ContractOrderStock stock)` вызывается при изменении котировок в стакане. Последний снимок также доступен в `layer.LastStock`.

### Правила потокобезопасности для `ContractOrderStock`:
1. **Лучшие цены (`stock.BestAsk` и `stock.BestBid`):** читаются напрямую без блокировки.
2. **Массивы уровней (`stock.Asks` и `stock.Bids`):** ядро переиспользует буферы памяти между потоками. Перебор уровней **строго обязателен** внутри `lock (stock)` с проверкой `!stock.IsDisposed`:

```csharp
public void OnStockUpdate(ILayer sender, ContractOrderStock stock)
{
    double bestBid = stock.BestBid;
    double bestAsk = stock.BestAsk;

    lock (stock)
    {
        if (!stock.IsDisposed)
        {
            foreach (var row in stock.Asks) // аналогично для stock.Bids
            {
                double price = row.Price;
                decimal volume = row.Amount;
            }
        }
    }
}
```

---

## 3.4. Лента обезличенных сделок (`OnTick`)

В `ILayerEventsReceiver` предусмотрены две перегрузки:
* `OnTick(ILayer sender, TickGraphicData tick)` — одиночный тик;
* `OnTick(ILayer sender, List<TickGraphicData> ticks)` — пакет тиков.

В рамках конкретного типа подключения работает один из этих двух каналов. Последний тик также хранится в `layer.LastTick`.

---

## 3.5. Репликации, позиции и собственные сделки

После создания слоя и вызова `InvokeLayerEndAsync` первичное состояние по инструменту приходит внутри окна репликации:
1. **`OnReplicationBegin(ILayer sender)`** (`layer.IsReplications == true`).
2. События текущей позиции (`OnPositionUpdate`), сделок за сессию (`OnTrade`, `OnClosingTrade`) и активных заявок (`OnLimitOrdersChanged`, `OnStopOrdersChanged`).
3. **`OnReplicationEnd(ILayer sender)`** (`layer.IsReplicationsDone == true`). После этого все события означают изменения в реальном времени.

> [!WARNING]
> **Разный порядок аргументов `OnPositionUpdate` в двух интерфейсах:**
> * `IDispatcherSlotEventsReceiver.OnPositionUpdate(IDispatcherSlot sender, ILayer source, double price, decimal amount)` — **сначала `price`, затем `amount`**.
> * `ILayerEventsReceiver.OnPositionUpdate(ILayer sender, decimal amount, double price)` — **сначала `amount`, затем `price`**.

### Чтение текущей позиции (`layer.Posmonitor`):
* **`layer.Posmonitor._PositionAmount`** (`decimal`) — текущий объём позиции (`> 0` — лонг, `< 0` — шорт, `0` — вне рынка).
* **`layer.Posmonitor._PositionPrice`** (`double`) — средняя цена открытой позиции.
* **`layer.Posmonitor._Trades`** — коллекция совершённых сделок.
* **`layer.Posmonitor._ClosingTrades`** — сделки, приведшие к частичному или полному закрытию позиции.

---

## 3.6. Мониторинг активных заявок и ошибок

* **`OnLimitOrdersChanged(ILayer sender, ReadOnlyCollection<LimitOrder> list)`** — изменение активных лимитных заявок (список также доступен в `layer.Lomonitor._List`).
* **`OnLimitOrderOpFailed(ILayer sender, int code, string msg)`** — отказ площадки в выставлении или снятии лимитной заявки.
* **`OnStopOrdersChanged(ILayer sender, ReadOnlyCollection<StopOrder> list)`** — изменение активных стоп-заявок (список также доступен в `layer.Somonitor._List`).
* **`OnStopOrderOpFailed(ILayer sender, int code, string msg)`** — отказ площадки в операции со стоп-заявкой.
