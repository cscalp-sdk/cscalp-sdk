# 2. Жизненный цикл и автомат состояний (SDK Lifecycle)

Архитектура **CScalp SDK** (`PbSdk` + `ICore`) построена вокруг четырёх сущностей:
1. **`IPbSdkManager`** — корневой менеджер жизненного цикла ядра, лицензии и диспетчеров площадок.
2. **`IDispatcher`** — коннектор конкретной торговой площадки (`PrivodBondar`, `PropBroker`, `Binance`, `Bybit`, `Okx`).
3. **`IDispatcherSlot`** — отдельное торговое подключение (сессия) на выбранной площадке.
4. **`ILayer`** — рабочий слой конкретного инструмента (стакан, лента тиков, позиция и управление ордерами).

Нарушение порядка инициализации приведёт к исключениям или отсутствию данных от площадки.

---

## 2.1. Фаза 1: Инициализация и остановка ядра (`IPbSdkManager`)

> [!IMPORTANT]
> **Одноразовый цикл и один экземпляр на сессию Windows:** `PbSdkFactory.Create(...)` создаёт единственный `IPbSdkManager` в процессе и единственный активный экземпляр SDK в пользовательской сессии Windows (повторный вызов или запуск второго процесса бросает `InvalidOperationException`). Вызов `await sdk.StopAsync()` является финальным: повторный `StartAsync()` запрещён и выбрасывает `InvalidOperationException` — для нового цикла требуется перезапуск процесса.

По умолчанию SDK инициализирует все 5 диспетчеров площадок. Чтобы загрузить только нужные площадки или задать нестандартную папку для `cs.license`, передайте `PbSdkManagerOptions`:

```csharp
using ICore;
using PbSdk;

// 1. Создание единственного экземпляра менеджера SDK (опции необязательны)
var options = new PbSdkManagerOptions
{
    // Необязательно: если не задать, используется %APPDATA%\PbSdk
    // LicenseStorageDirectory = @"C:\MyBot\License",
    // Необязательно: если не задать, создаются все 5 площадок
    DispatchersList = new List<TradingDispatcherType>
    {
        TradingDispatcherType.PrivodBondar,
        TradingDispatcherType.Binance
    }
};
IPbSdkManager sdk = PbSdkFactory.Create(options);

// 2. Проверка лицензии cs.license
if (!await sdk.AuthAsync())
{
    throw new Exception(@"Authorization failed: проверьте наличие %APPDATA%\PbSdk\cs.license");
}

// 3. Внутренняя инициализация выбранных диспетчеров площадок
sdk.Initialize();

// 4. Запуск фоновых служб и восстановление ранее сохранённых слотов
await sdk.StartAsync();

// ... работа со слотами и торговля ...

// 5. Корректная остановка (закрывает соединения и сохраняет конфигурацию слотов)
await sdk.StopAsync();
```

> [!WARNING]
> Никогда не обращайтесь к свойствам `sdk.*Dispatcher` до завершения `sdk.Initialize()` и `await sdk.StartAsync()`.

---

## 2.2. Фаза 2: Выбор площадки, создание и подключение слота (`IDispatcherSlot`)

> [!NOTE]
> При вызове `await sdk.StopAsync()` библиотека сохраняет добавленные слоты. При следующем запуске `await sdk.StartAsync()` ранее созданный слот уже будет присутствовать в `dispatcher.Slots`.

Рекомендуемый паттерн получения или создания слота:
```csharp
// Выберите нужную площадку: PrivodBondarDispatcher, PropBrokerDispatcher,
// BinanceDispatcher, BybitDispatcher или OkxDispatcher
IDispatcher dispatcher = sdk.PrivodBondarDispatcher;
IDispatcherSlot? slot = null;

if (dispatcher.Slots.Count == 0)
{
    // Допустимые типы слотов для площадки всегда доступны в dispatcher.AvailableSlotTypes
    DispatcherSlotType slotType = dispatcher.AvailableSlotTypes.First();
    dispatcher.TryAddSlot(slotType, out slot, out string error);
}
else
{
    slot = dispatcher.GetSlot(0);
}
```

### Вариант А: Проп-площадки (`PrivodBondar`, `PropBroker`)
Для проп-площадок обязательно выбрать сервер из `slot.PublicServersInfo`:
```csharp
if (slot != null)
{
    // 1. Сначала регистрируем получателя событий слота
    var slotReceiver = new DispatcherSlotEventsReceiver(slot);

    // 2. Выбираем сервер из справочника
    IServerInfo? serverInfo = slot.PublicServersInfo
        .FirstOrDefault(a => a.StockLongName == findStockLongName);

    if (serverInfo != null)
    {
        slot.PublicServerInfo = serverInfo;
        slot.Account = account;
        slot.Password = password;

        if (slot.IsEnoughDataToConnect && slot.IsValidLoginData(out string err))
        {
            await slot.ConnectAsync(CancellationToken.None);
        }
    }
}
```

### Вариант Б: Криптобиржи (`Binance`, `Bybit`, `OKX`)
У крипто-диспетчеров (`dispatcher.IsCryptoDispatcher == true`) действуют три важных правила:
1. **`PublicServerInfo` не задаётся** — эндпоинт биржи один и зашит внутри слота.
2. **Явно задавайте `ViewMarketOnly` до подключения:** у новых слотов Binance и Bybit по умолчанию включён режим «только просмотр» (`true`), а у OKX он может быть выключен (`false`). Перед `ConnectAsync` всегда явно ставьте `false` для торговли или `true` для просмотра без API-ключей.
3. **Дополнительные поля авторизации:** для OKX требуется `slot.AdditionalLoginData.Okex_PassPhrase`. Состав дополнительных полей можно проверять программно через `slot.AdditionalLoginData.Schema.HasFlag(...)`.

```csharp
IDispatcher cryptoDispatcher = sdk.OkxDispatcher; // или BinanceDispatcher / BybitDispatcher
// Пример: выбор нужного типа слота из cryptoDispatcher.AvailableSlotTypes
DispatcherSlotType slotType = DispatcherSlotType.OkexPerpetualSwap;
if (cryptoDispatcher.TryAddSlot(slotType, out IDispatcherSlot slot, out _))
{
    var slotReceiver = new DispatcherSlotEventsReceiver(slot);

    // 1. Отключаем режим «только просмотр» до подключения
    if (slot.CheckFeature(DispatcherSlotFeature.ViewMarketOnlyAvailable))
    {
        slot.ViewMarketOnly = false;
    }

    // 2. Задаём API-ключи (Account = API Key, Password = API Secret)
    slot.Account = apiKey;
    slot.Password = apiSecret;

    // 3. Для OKX (и любых площадок с доп. полями) заполняем AdditionalLoginData
    if (slot.AdditionalLoginData.Schema.HasFlag(DispatcherSlotAdditionalLoginDataType.Okex_PassPhrase))
    {
        slot.AdditionalLoginData.Okex_PassPhrase = passPhrase;
    }

    // 4. Проверяем полноту и валидность данных и подключаемся
    if (slot.IsEnoughDataToConnect && slot.IsValidLoginData(out string error))
    {
        await slot.ConnectAsync(CancellationToken.None);
    }
}
```

### Последовательность событий слота при подключении:
1. **`OnConnected(slot)`** — соединение установлено, авторизация принята (`slot.IsConnected == true`).
2. **`OnContractsTableUpdatedAsync(slot, ct)`** — загружен справочник торгуемых инструментов (`slot.IsContractsUpdated == true`, доступен в `slot.ContractsTable`, пока активно соединение). **С этого момента разрешено создавать слои `ILayer`.**
3. **`OnFinDataUpdate(slot, key, update)`** — поступают данные о балансах и финрезе счёта.
4. Завершение первичной репликации слота — флаг **`slot.IsReady`** становится `true` (`IsConnected && IsContractsUpdated && IsReplicationsDone`).

---

## 2.3. Фаза 3: Создание слоя инструмента (`ILayer`) и запуск репликации

Слот не пересылает стаканы и не выставляет заявки напрямую — для каждого торгуемого тикера создаётся **`ILayer`** (ровно один `ILayer` на один `IContractInfo` в рамках активного подключения).

Рекомендуемый асинхронный паттерн внутри `OnContractsTableUpdatedAsync`:
```csharp
public async Task OnContractsTableUpdatedAsync(IDispatcherSlot sender, CancellationToken cancellationToken)
{
    // 1. Поиск описания инструмента
    IContractInfo? tickerInfo = sender.ContractsTable.SearchContractByID(_tickerSecurityID);
    if (tickerInfo == null)
    {
        Console.WriteLine($"ERROR: Ticker not found ({_tickerSecurityID})");
        return;
    }

    // 2. Создание или получение слоя инструмента: возвращает (ILayer layer, bool isnew)
    var (layer, isNew) = await sender.InvokeLayerAsync(tickerInfo, cancellationToken);
    if (layer == null)
    {
        return;
    }

    // 3. Подписка получателя событий слоя ДО вызова InvokeLayerEndAsync
    // Внимание: если ваш класс сам вызывает AddLayerEventsReceiverAsync в конструкторе
    // (как LayerEventsReceiver в PbSdkConsole), повторно вызывать его не требуется.
    var layerReceiver = new MyLayerEventsReceiver(layer);
    await layer.AddLayerEventsReceiverAsync(layerReceiver, cancellationToken);

    // 4. ОБЯЗАТЕЛЬНЫЙ ШАГ для нового слоя: запуск репликаций портфеля по тикеру
    if (isNew)
    {
        await sender.InvokeLayerEndAsync(this, layer, cancellationToken);
    }
}
```

> [!IMPORTANT]
> **Зачем нужен `InvokeLayerEndAsync`?**
> Двухфазная инициализация (`InvokeLayerAsync` ➔ подписка `ILayerEventsReceiver` ➔ `InvokeLayerEndAsync`) гарантирует, что обработчик подключён до старта первичной репликации (открытая позиция, сделки за сессию, активные заявки). Без `InvokeLayerEndAsync` репликации по слою не начнутся, и `layer.IsReplicationsDone` останется `false`.
>
> *Примечание:* в консольном примере `PbSdkConsole/Program.cs` вызовы обёрнуты в синхронный `Action` с `.GetAwaiter().GetResult()`. В реальных роботах используйте `await` напрямую внутри `OnContractsTableUpdatedAsync`, а первым аргументом `InvokeLayerEndAsync` передавайте объект-инициатор (в `static` или top-level коде `this` недоступен).

---

## 2.4. Фаза 4: Проверка полной готовности к торговле

Отправлять ордера разрешено только после завершения репликаций и получения валидного стакана:

```csharp
bool IsLayerReadyForTrading(ILayer? layer)
{
    return layer != null
        && layer.DispatcherSlot.IsReady          // Слот подключен, справочник и общие репликации получены
        && !layer.IsReplications                 // Репликация слоя не в процессе
        && layer.IsReplicationsDone              // Репликация слоя завершена
        && layer.IsStockReceived                 // Получен хотя бы один стакан
        && IsStockReady(layer.LastStock);
}

bool IsStockReady(ContractOrderStock? stock)
{
    return stock != null
        && stock.BestAsk != 0D
        && stock.BestBid != 0D
        && stock.BestAsk >= stock.BestBid;
}
```

---

## 2.5. Поведение при разрыве связи (`OnDisconnected` / `OnLayerDestroyedAsync`)

* При отключении от площадки (плановом, при обрыве сети или неудачной попытке подключения) в `IDispatcherSlotEventsReceiver` вызывается `OnDisconnected`.
* **Все ранее созданные слои `ILayer` автоматически уничтожаются** (`OnLayerDestroyedAsync`) и **не подлежат повторному использованию**.
* После повторного подключения и прихода нового `OnContractsTableUpdatedAsync` слои инструментов нужно создать заново через `InvokeLayerAsync` + `InvokeLayerEndAsync`.
