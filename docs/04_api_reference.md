# 4. Справочник интерфейсов и торговых команд (API Reference)

Единый справочник публичных интерфейсов, матрицы площадок и торговых команд **CScalp .NET SDK** (пространства имён `PbSdk` и `ICore`).

---

## 4.1. Матрица поддерживаемых площадок

По умолчанию при `sdk.Initialize()` создаются все пять диспетчеров площадок (ограничить набор можно через `PbSdkManagerOptions.DispatchersList`).

| Площадка | `TradingDispatcherType` | Диспетчер в `IPbSdkManager` | `PublicServerInfo` | Обязательные поля авторизации | Режим `ViewMarketOnly` |
|---|---|---|---|---|---|
| **Привод Бондаря 1.0** | `PrivodBondar` | `sdk.PrivodBondarDispatcher` | Ограниченный доступ (по запросу в поддержку; из `PublicServersInfo`) | `Account`, `Password` | Не требуется |
| **Prop-Broker** (ПБ 2.0) | `PropBroker` | `sdk.PropBrokerDispatcher` | Обязателен (учебные тренажёры из `PublicServersInfo`) | `Account`, `Password` | Не требуется |
| **Binance** | `Binance` | `sdk.BinanceDispatcher` | Не задаётся (зашит внутри) | `Account` (API Key), `Password` (API Secret) | По умолчанию `true` — **отключить до коннекта** (`false`) |
| **Bybit** | `Bybit` | `sdk.BybitDispatcher` | Не задаётся (зашит внутри) | `Account` (API Key), `Password` (API Secret) | По умолчанию `true` — **отключить до коннекта** (`false`) |
| **OKX** | `Okx` | `sdk.OkxDispatcher` | Не задаётся (зашит внутри) | `Account`, `Password`, `AdditionalLoginData.Okex_PassPhrase` | Задавать явно до коннекта (`false` для торговли, `true` для просмотра; у спота по умолчанию `false`) |

* **Допустимые `DispatcherSlotType`** для каждой площадки всегда берите из `dispatcher.AvailableSlotTypes` (например, для Привода Бондаря — `XDealingCommon`, для Prop-Broker — `XPropBrokerCommon`, для Binance — `BinanceSpot`, `BinanceFutures`, `BinanceDelivery` и др., для Bybit — `BybitUta`, для OKX — `OkexSpot`, `OkexPerpetualSwap`, `OkexFutures` и др.).
* **Определение крипто-площадки в рантайме:** `dispatcher.IsCryptoDispatcher`.
* **Проверка полноты и валидности логина перед `ConnectAsync`:** `slot.IsEnoughDataToConnect`, `slot.AdditionalLoginData.Schema.HasFlag(...)`, `slot.LoginDataValidator`, `slot.IsValidLoginData(out string error)`.

---

## 4.2. Фабрика, опции и менеджер SDK (`PbSdk`)

| Тип / Член | Описание |
|---|---|
| `PbSdkFactory.Create(PbSdkManagerOptions? options = null)` | Создаёт единственный активный экземпляр `IPbSdkManager` в процессе и пользовательской сессии Windows (повторный вызов или второй процесс бросает `InvalidOperationException`). |
| `PbSdkManagerOptions.LicenseStorageDirectory` | Пользовательский каталог хранения `cs.license` (по умолчанию `%APPDATA%\PbSdk`). |
| `PbSdkManagerOptions.DispatchersList` | Список `TradingDispatcherType` для инициализации (по умолчанию все 5 площадок). |
| `Task<bool> sdk.AuthAsync()` | Проверяет файл лицензии `cs.license` и загружает системные настройки и адреса серверов. |
| `void sdk.Initialize()` | Создаёт выбранные диспетчеры площадок (вызывать строго после `AuthAsync`). |
| `Task sdk.StartAsync()` | Запускает сетевую подсистему и восстанавливает сохранённые слоты. |
| `Task sdk.StopAsync()` | Финально останавливает слоты, закрывает соединения и освобождает блокировку экземпляра (повторный `StartAsync` бросает `InvalidOperationException`). |
| `IReadOnlyCollection<IDispatcher> sdk.Dispatchers` | Коллекция всех инициализированных диспетчеров площадок. |
| `sdk.AppDataDirectory`, `sdk.IsRunning`, `sdk.IsAuthenticatedOnce`, `sdk.LicenseLoadResult` | Служебные свойства состояния менеджера и результата загрузки лицензии. |

---

## 4.3. Слот подключения (`IDispatcherSlot`) и контракт (`IContractInfo`)

| Член `IDispatcherSlot` | Описание |
|---|---|
| `PublicServersInfo` | Коллекция серверов `IServerInfo` (`StockLongName`, `StockShortName`, `EndpointStr`, `EndpointIsSet`) для проп-площадок. |
| `PublicServerInfo` | Выбранный сервер `IServerInfo` (только для Привода Бондаря и Prop-Broker; для криптобирж не задаётся). |
| `Account` / `Password` | Логин/пароль (проп) или API Key / API Secret (криптобиржи). |
| `AdditionalLoginData` | Дополнительные поля авторизации (`Schema`, `Okex_PassPhrase` и др.). |
| `ViewMarketOnly` | Режим «только просмотр». У Binance и Bybit по умолчанию `true`, у OKX может быть `false` — всегда задавайте явно до `ConnectAsync` (`false` для торговли, `true` для просмотра). |
| `IsEnoughDataToConnect` / `IsValidLoginData(out string error)` | Проверка заполненности и корректности данных авторизации до подключения. |
| `ConnectAsync(CancellationToken)` / `DisconnectAsync(CancellationToken)` | Асинхронное подключение и штатное отключение слота. |
| `IsConnected`, `IsContractsUpdated`, `IsReplicationsDone`, `IsReady` | Флаги состояния слота (`IsReady` = подключён + справочник + первичная репликация). |
| `ContractsTable` | Справочник инструментов: `SearchContractByID(string id)`, `SearchContractBySymbol(string symbol)`, `GetAllContracts(ref List<IContractInfo> list)`. |
| `InvokeLayerAsync(IContractInfo, CancellationToken)` | Возвращает или создаёт слой инструмента `(ILayer layer, bool isnew)`. |
| `InvokeLayerEndAsync(object sender, ILayer, CancellationToken)` | Запускает первичную репликацию для нового слоя (`isnew == true`). |
| `CheckFeature(DispatcherSlotFeature)` | Проверка поддержки возможностей площадки (например, `StopOrdersAvailable`, `ViewMarketOnlyAvailable`, `CancelAllOrdersAvailable`). |
| `SendCancelAllOrders(ILayer)` / `SendClosePosition(ILayer)` | Команды массовой отмены заявок и закрытия позиции на уровне слота. |

### Основные члены `IContractInfo` (`layer.ContractInfo`):
* **`Symbol`** (`string`) — краткий тикер (например, `"GAZP"`, `"BTCUSDT"`).
* **`SecurityID`** (`string`) — уникальный код инструмента с режимом/секцией (например, `"TQBR.GAZP"`).
* **`Step`** (`double`) — минимальный шаг цены.
* **`Decimals`** (`int`) — количество знаков после запятой в цене.
* **`MinOrderAmount`**, **`MaxOrderAmount`**, **`OrderAmountStep`**, **`LotSize`**, **`MinNotional`** — ограничения объёма заявки.
* **`NormalizePrice(...)`** / **`NormalizeAmount(...)`** — встроенные методы нормализации цены и объёма по правилам инструмента.

---

## 4.4. Выставление биржевых заявок (`layer.SendOrder`)

Метод `layer.SendOrder` отправляет заявку на площадку, **дожидается ответа сервера** и возвращает `bool` (`true` — заявка принята, `false` — отклонена, детали приходят в `OnLimitOrderOpFailed`).

```csharp
double orderPrice = layer.Posmonitor._PositionPrice + (layer.ContractInfo.Step * 30);
orderPrice = Math.Round(orderPrice, layer.ContractInfo.Decimals);

decimal orderAmount = Math.Abs(layer.Posmonitor._PositionAmount);

// Аргументы: цена, объём (> 0), направление (OrderAction.Buy / Sell), тип (OrderFlags.Limit / Market)
bool orderSuccess = layer.SendOrder(orderPrice, orderAmount, OrderAction.Sell, type: OrderFlags.Limit);
```

> [!NOTE]
> Поддержку рыночных заявок (`OrderFlags.Market`) на текущей площадке проверяйте через `layer.IsServerMarketOrdersAvailable`.

---

## 4.5. Выставление стоп-заявок (`layer.SendStopOrder`)

Метод `layer.SendStopOrder` выставляет стоп-лосс, тейк-профит или трейлинг-стоп и также синхронно ожидает подтверждения:

```csharp
double slPrice = layer.Posmonitor._PositionPrice - (layer.ContractInfo.Step * 30);
slPrice = Math.Round(slPrice, layer.ContractInfo.Decimals);

bool slSuccess = layer.SendStopOrder(
    stop_price: slPrice,                // Цена триггера (активации)
    price: 0,                           // Цена лимитной заявки при срабатывании (при bymarket: true передаётся 0)
    amount: 0m,                         // 0m — закрытие всей позиции для StopLoss (на поддерживаемых площадках)
    direction: OrderAction.Sell,        // Направление закрывающей сделки
    type: StopOrderType.StopLoss,       // StopLoss, TakeProfit, Stop, Limit, TrailingStop
    method: StopOrderMethod.TickPrice,  // Условие срабатывания (проверяйте slot.AvailableStopOrdersMethods)
    location: StopOrderLocation.Server, // Server или Application
    bymarket: true                      // Рыночное исполнение (проверяйте layer.IsServerMarketStopOrdersAvailable)
    // trailing: ...                    // Опциональный параметр для StopOrderType.TrailingStop
);
```

### Проверки возможностей стоп-заявок:
* Поддержка стоп-заявок на слоте: `slot.CheckFeature(DispatcherSlotFeature.StopOrdersAvailable)`.
* Доступные методы триггера: `slot.AvailableStopOrdersMethods`.
* Поддержка рыночного исполнения серверных стопов: `layer.IsServerMarketStopOrdersAvailable`.

---

## 4.6. Свойства активных ордеров и отмена (`CancelOrder` / `CancelStopOrder`)

Активные заявки хранятся в коллекциях слоя:
* **`layer.Lomonitor._List`** (`ReadOnlyCollection<LimitOrder>`) — свойства `LimitOrder`: `_ID`, `_Price`, `_SourceAmount`, `_RemainAmount`, `_Direction`, `_Type`, `_LastState`, `_IsAnsweredOnce`.
* **`layer.Somonitor._List`** (`ReadOnlyCollection<StopOrder>`) — свойства `StopOrder`: `_ID`, `_StopPrice`, `_Amount`, `_Direction`, `_Type`, `_Method`, `_Location`, `_LastState`, `Trailing`.

> [!WARNING]
> Свойство идентификатора у `LimitOrder` и `StopOrder` называется **`_ID`** (с ведущим подчёркиванием), а не `ID`.

Пример снятия всех активных заявок по инструменту:
```csharp
// 1. Отмена всех активных лимитных заявок по инструменту
foreach (LimitOrder limitOrder in layer.Lomonitor._List.ToList())
{
    bool canceled = layer.CancelOrder(limitOrder._ID, wait_cancel: true);
}

// 2. Отмена всех активных стоп-заявок по инструменту
foreach (StopOrder stopOrder in layer.Somonitor._List.ToList())
{
    bool stopCanceled = layer.CancelStopOrder(stopOrder._ID, wait_cancel: true);
}

// Также доступна массовая отмена (при поддержке площадкой):
// layer.CancelAllOrders(method); или slot.SendCancelAllOrders(layer);
```
