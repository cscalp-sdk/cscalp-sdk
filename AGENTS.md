# Инструкция для ИИ-агентов (CScalp SDK — Invariants & Pitfalls)

Этот файл задаёт жёсткие правила и типовые ловушки **CScalp .NET SDK** (NuGet-пакет `PbSdk`, пространства имён `PbSdk` и `ICore`) для ИИ-ассистентов. Полный справочник методов и матрица площадок находятся в [`docs/04_api_reference.md`](docs/04_api_reference.md), жизненный цикл — в [`docs/02_lifecycle.md`](docs/02_lifecycle.md).

## 1. Базовые ограничения среды
* **Целевая платформа:** `.NET 7.0` (`net7.0-windows`), `PlatformTarget: x64`, `AllowUnsafeBlocks: true`.
* **Закрытое ядро:** сборки в `PbSdk.nupkg` обфусцированы. Запрещено использовать рефлексию к внутренним типам — работайте строго через публичные интерфейсы `PbSdk` и `ICore`.
* **Одноразовый цикл и один экземпляр на сессию Windows:** `PbSdkFactory.Create()` создаёт единственный `IPbSdkManager` в процессе и единственный активный экземпляр SDK в пользовательской сессии Windows (повторный вызов или второй процесс бросает `InvalidOperationException`). После `await sdk.StopAsync()` повторный `StartAsync()` запрещён (`InvalidOperationException`).
* **Встроенные лимитеры (антифлуд):** диспетчеры проп-площадок ограничивают частоту подключений, выставления и отмены заявок. Не отправляйте пакеты заявок в плотном цикле без пауз и проверки результата.
* **Порядок запуска:** `PbSdkFactory.Create(options?)` ➔ `await sdk.AuthAsync()` ➔ `sdk.Initialize()` ➔ `await sdk.StartAsync()` ➔ работа с диспетчерами ➔ `await sdk.StopAsync()`. Обращаться к диспетчерам до `Initialize()` и `StartAsync()` запрещено.
* **Секреты и лицензия (безопасность):** запрещено вписывать торговые логины, пароли, API-ключи, API-секреты и пассфразы OKX в исходный код, передавать пароли открытым текстом в командах терминала (оседают в истории команд) или коммитить `cs.license` / `.env` в Git. Читайте реквизиты из переменных окружения или менеджера секретов, а при интерактивном запуске запрашивайте пароль в скрытом режиме.

## 2. Площадки и настройка слота (`IDispatcher` / `IDispatcherSlot`)
SDK поддерживает 5 площадок: `PrivodBondar`, `PropBroker`, `Binance`, `Bybit`, `Okx` (по умолчанию создаются все 5; ограничить список можно через `PbSdkManagerOptions.DispatchersList`).
* **Не угадывайте `DispatcherSlotType`:** берите допустимые типы слотов из `dispatcher.AvailableSlotTypes`.
* **КРИТИЧНО для криптобирж (`dispatcher.IsCryptoDispatcher == true`):**
  1. Режим «только просмотр» (`slot.ViewMarketOnly`) у Binance и Bybit по умолчанию включён (`true`), а у OKX может быть выключен (`false`). Всегда задавайте его явно **до** вызова `ConnectAsync`: `false` для авторизованного подключения и торговли, `true` для просмотра без ключей (доступность режима проверяется через `slot.CheckFeature(DispatcherSlotFeature.ViewMarketOnlyAvailable)`).
  2. Свойство `slot.PublicServerInfo` для криптобирж **не задаётся** — эндпоинт зашит внутри слота.
  3. Для OKX помимо `Account` и `Password` требуется `slot.AdditionalLoginData.Okex_PassPhrase`. Проверяйте состав обязательных полей через `slot.AdditionalLoginData.Schema.HasFlag(...)`, `slot.IsEnoughDataToConnect` и `slot.IsValidLoginData(out string error)`.
* **Проп-площадки (`PrivodBondar`, `PropBroker`):** обязательно выбрать сервер из актуального `slot.PublicServersInfo` и присвоить `slot.PublicServerInfo`, затем задать `slot.Account` и `slot.Password`. В текущей версии поддержка **Привода Бондаря 1.0** (`PrivodBondar`) ограничена (доступ для проп-компаний и их трейдеров активируется по отдельному запросу в поддержку при согласовании правообладателя), а для **Prop-Broker / ПБ 2.0** (`PropBroker`) без запроса доступны учебные серверы-тренажёры из `slot.PublicServersInfo`; попытка подключиться к недоступному серверу бросает `NotSupportedException`.

## 3. Слои инструментов (`ILayer`) и готовность к торговле
* Создавать `ILayer` можно только после `OnContractsTableUpdatedAsync` (или при `slot.IsConnected && slot.IsContractsUpdated`).
* **Обязательная двухфазная инициализация:** `var (layer, isNew) = await slot.InvokeLayerAsync(contract, ct);` ➔ подписка `ILayerEventsReceiver` ➔ если `isNew == true`, **обязательно** вызвать `await slot.InvokeLayerEndAsync(senderObj, layer, ct);` (где `senderObj` — экземпляр-инициатор, не используйте `this` в `static` или top-level коде). Без `InvokeLayerEndAsync` репликация не стартует и `layer.IsReplicationsDone` останется `false`.
* **Условие готовности перед отправкой ордеров:**
  `layer != null && layer.DispatcherSlot.IsReady && !layer.IsReplications && layer.IsReplicationsDone && layer.IsStockReceived && layer.LastStock != null && layer.LastStock.BestAsk != 0D && layer.LastStock.BestBid != 0D && layer.LastStock.BestAsk >= layer.LastStock.BestBid`.
* При разрыве связи (`OnDisconnected`) все слои уничтожаются (`OnLayerDestroyedAsync`) и не подлежат повторному использованию — после переподключения их нужно создать заново.

## 4. Частые ловушки компиляции и рантайма (НЕ ДЕЛАТЬ)
1. **Идентификаторы ордеров — с подчёркиванием:** у `LimitOrder` и `StopOrder` свойство называется `_ID` (а не `ID`), а также `_Price`, `_SourceAmount`, `_RemainAmount`, `_Direction`, `_Type`, `_LastState`, `_StopPrice`, `_Amount`.
2. **Свойства `IServerInfo`:** у элементов `slot.PublicServersInfo` **нет** `Host` и `Port` — используйте `EndpointStr`, `StockShortName`, `StockLongName`.
3. **Опечатка в имени enum ядра:** перечисление подписок слоя называется `LayerEventsReceiverSubscribtions` (через `b`, а не `Subscriptions`).
4. **Разный порядок аргументов `OnPositionUpdate`:**
   * `IDispatcherSlotEventsReceiver.OnPositionUpdate(IDispatcherSlot sender, ILayer source, double price, decimal amount)` — сначала `price`, потом `amount`.
   * `ILayerEventsReceiver.OnPositionUpdate(ILayer sender, decimal amount, double price)` — сначала `amount`, потом `price`.
5. **Обход всех контрактов:** `ContractsTable` может быть иерархичной (`Contracts` + `SubTables`). Чтобы получить все инструменты, вызывайте `var all = new List<IContractInfo>(); slot.ContractsTable.GetAllContracts(ref all);` (обязателен модификатор `ref`).
6. **Потокобезопасность стакана:** `stock.BestAsk` / `stock.BestBid` читаются напрямую; перебор `stock.Asks` / `stock.Bids` — **строго** внутри `lock (stock) { if (!stock.IsDisposed) { ... } }`.
7. **Экранирование путей Windows в C#:** в строках используйте `@"%APPDATA%\PbSdk\cs.license"` или двойные `\\`.
8. **Асинхронность:** `OnContractsTableUpdatedAsync` уже возвращает `Task` — используйте `await` вместо `.GetAwaiter().GetResult()`, чтобы не блокировать поток диспетчера.

## 5. Куда смотреть дальше
* Установка, лицензия и первый запуск: [`docs/01_getting_started.md`](docs/01_getting_started.md)
* Жизненный цикл и настройка слотов: [`docs/02_lifecycle.md`](docs/02_lifecycle.md)
* События, финансы, стакан, позиции: [`docs/03_event_handling.md`](docs/03_event_handling.md)
* Матрица площадок и справочник API: [`docs/04_api_reference.md`](docs/04_api_reference.md)
* Диагностика типовых проблем: [`docs/05_troubleshooting.md`](docs/05_troubleshooting.md)
