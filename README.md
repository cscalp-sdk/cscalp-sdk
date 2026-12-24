# CScalp .NET SDK

Официальная клиентская библиотека .NET 7 для создания торговых роботов и алгоритмических систем на базе высокопроизводительного ядра **CScalp** (`ICore`) без графических зависимостей (WPF).

SDK предоставляет единый API для работы с **пятью торговыми площадками**:
* **Привод Бондаря** (`sdk.PrivodBondarDispatcher`)
* **Prop-Broker** / Привод Бондаря 2.0 (`sdk.PropBrokerDispatcher`)
* **Binance** (`sdk.BinanceDispatcher`)
* **Bybit** (`sdk.BybitDispatcher`)
* **OKX** (`sdk.OkxDispatcher`)

> [!NOTE]
> **Об именовании и назначении репозитория:** Это базовый технический репозиторий **CScalp SDK** — здесь публикуются официальный NuGet-пакет (`PbSdk.nupkg`), минимальный консольный пример запуска (`PbSdkConsole`) и техническая документация API. Пакет, пространства имён (`PbSdk`) и проект `PbSdkConsole` сохраняют исторический префикс `PbSdk`. Готовый консольный пример демонстрирует подключение к учебному серверу-тренажёру **Prop-Broker (Привод Бондаря 2.0)**, а архитектура слотов и слоёв едина для всех пяти площадок.

---

## ⚡ Быстрый старт за 5 минут

В репозитории подготовлен готовый демонстрационный проект — **`PbSdkConsole`**, включающий подключение к учебному серверу-тренажёру **Prop-Broker (Привод Бондаря 2.0)**, подписку на финансовые показатели счёта, стакан котировок, ленту сделок и автоматическое выставление заявок (лимитный тейк-профит и серверный стоп-лосс).

### 1. Требования к окружению
* **ОС:** Windows 10 / 11 / Windows Server (строго `x64`)
* **Платформа:** [.NET 7.0 SDK](https://dotnet.microsoft.com/download/dotnet/7.0) (`net7.0-windows`, платформа `x64`)
* **Среда выполнения:** .NET 7 Desktop Runtime (`windowsdesktop`, `x64`)
* **Лицензия:** действующий файл лицензии CScalp (`cs.license`)

### 2. Размещение файла лицензии
Скопируйте файл `cs.license` в рабочую папку настроек SDK по умолчанию (либо укажите свой каталог через `PbSdkManagerOptions.LicenseStorageDirectory`):
```text
%APPDATA%\PbSdk\cs.license
```

### 3. Подключение NuGet-пакета
Пакет `PbSdk` подключается локально из папки `nupkg/` через `nuget.config` в корне решения:
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="local-pbsdk" value="nupkg" />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" protocolVersion="3" />
  </packageSources>
  <packageSourceMapping>
    <packageSource key="local-pbsdk">
      <package pattern="PbSdk" />
    </packageSource>
    <packageSource key="nuget.org">
      <package pattern="*" />
    </packageSource>
  </packageSourceMapping>
</configuration>
```

В файле `PbSdkConsole/PbSdkConsole.csproj` уже настроена ссылка на пакет:
```xml
<ItemGroup>
  <PackageReference Include="PbSdk" Version="0.1.44" />
</ItemGroup>
```

### 4. Настройка учётных данных и тикера
Пример `PbSdkConsole/Program.cs` не хранит пароли в исходном коде: название сервера (`CSCALP_SERVER_NAME`) и логин (`CSCALP_ACCOUNT`) читаются из переменных окружения, а пароль запрашивается при запуске в скрытом режиме (чтобы не попадать ни в Git, ни в историю команд PowerShell). Для автоматического запуска пароль можно передать через переменную `CSCALP_PASSWORD` из менеджера секретов или CI/CD.

Код инструмента при необходимости меняется в `PbSdkConsole/Program.cs`:
```csharp
string _tickerSecurityID = "TQBR.GAZP";         // Уникальный идентификатор инструмента (SecurityID)
```

> [!CAUTION]
> Не вписывайте логины, пароли, API-ключи и пассфразы в исходный код, не передавайте пароли открытым текстом в командах терминала и не коммитьте `cs.license` в Git.

### 5. Сборка и запуск
В PowerShell из корня репозитория выполните:
```powershell
dotnet restore
$env:CSCALP_SERVER_NAME="YOUR_SERVER_NAME"; $env:CSCALP_ACCOUNT="YOUR_LOGIN"; dotnet run --project PbSdkConsole
```
После инициализации ядра программа запросит пароль торгового счёта в скрытом режиме.

При успешном подключении консоль выведет этапы старта, финансовые данные счёта и запустит демонстрационный цикл ожидания позиции по выбранному инструменту:
```text
Creating...
Created
Authorization...
Authorized
Starting...
Started
Slot: OnConnected
Slot: OnContractsTableUpdated
Slot: OnFinDataUpdate
Layer (GAZP): OnReplicationBegin
Layer (GAZP): OnReplicationEnd
LayerTradingSample_1
LayerTradingSample_1: Waiting for PositionAmount > 0
```

---

## 🧱 Архитектура и жизненный цикл

Работа с CScalp SDK строится на трёх уровнях: **менеджер ядра (`IPbSdkManager`)**, **подключение к площадке (`IDispatcher` ➔ `IDispatcherSlot`)** и **рабочий слой инструмента (`ILayer`)**.

```mermaid
flowchart TD
    A["PbSdkFactory.Create(options?)"] --> B["sdk.AuthAsync()"]
    B --> C["sdk.Initialize() & sdk.StartAsync()"]
    C --> D["Выбор площадки: sdk.*Dispatcher & TryAddSlot(...)"]
    D --> E["Настройка слота (ViewMarketOnly=false для крипто)"]
    E --> F["slot.ConnectAsync()"]
    F --> G["OnContractsTableUpdatedAsync -> SearchContractByID"]
    G --> H["slot.InvokeLayerAsync(tickerInfo) & InvokeLayerEndAsync"]
    H --> I["Подписка ILayerEventsReceiver"]
    I --> J["Торговля: SendOrder / SendStopOrder / CancelOrder"]
    J --> K["sdk.StopAsync()"]
```

### Порядок вызовов:
1. **`PbSdkFactory.Create(options?)`** — создание единственного экземпляра фасада `IPbSdkManager` (при необходимости через `PbSdkManagerOptions` задаются список площадок и каталог лицензии).
2. **`await sdk.AuthAsync()`** — проверка подлинности и валидация файла `cs.license`.
3. **`sdk.Initialize()` и `await sdk.StartAsync()`** — инициализация выбранных диспетчеров площадок и запуск сетевых служб.
4. **Настройка слота (`IDispatcherSlot`):** выбор диспетчера нужной площадки (например, `sdk.PrivodBondarDispatcher`, `sdk.BinanceDispatcher`, `sdk.BybitDispatcher`, `sdk.OkxDispatcher`, `sdk.PropBrokerDispatcher`), создание слота из `dispatcher.AvailableSlotTypes` и регистрация обработчика `IDispatcherSlotEventsReceiver`.
5. **`await slot.ConnectAsync(...)`** — подключение к площадке (для криптобирж перед подключением обязательно отключить `slot.ViewMarketOnly = false`, а `PublicServerInfo` задавать не требуется).
6. **Создание слоя инструмента (`ILayer`):** после `OnContractsTableUpdatedAsync` выполняется поиск тикера, вызов `slot.InvokeLayerAsync(...)`, подписка `ILayerEventsReceiver` и обязательный вызов `slot.InvokeLayerEndAsync(...)` для нового слоя.
7. **Торговые операции:** после готовности слота и слоя (`slot.IsReady`, `layer.IsReplicationsDone`, `layer.IsStockReceived`) выполняются `SendOrder`, `SendStopOrder`, `CancelOrder`, `CancelStopOrder`.
8. **`await sdk.StopAsync()`** — корректное завершение работы, сохранение конфигурации слотов и закрытие соединений.

---

## 📡 Двухуровневая модель событий

В проекте `PbSdkConsole` обработка разделена на два класса:
* **`DispatcherSlotEventsReceiver`** (`IDispatcherSlotEventsReceiver`) — состояние подключения (`OnConnected`, `OnConnectionFailed`, `OnDisconnected`), готовность справочника инструментов (`OnContractsTableUpdatedAsync`) и финансовые показатели счёта (`OnFinDataUpdate`).
* **`LayerEventsReceiver`** (`ILayerEventsReceiver`) — репликация портфеля (`OnReplicationBegin`, `OnReplicationEnd`), биржевой стакан (`OnStockUpdate`), лента тиков (`OnTick`), позиции и сделки (`OnPositionUpdate`, `OnTrade`, `OnClosingTrade`), активные лимитные и стоп-заявки (`OnLimitOrdersChanged`, `OnStopOrdersChanged`) и ошибки операций.

> [!IMPORTANT]
> Все обратные вызовы приходят из фоновых потоков диспетчера. При переборе уровней стакана (`stock.Asks` / `stock.Bids`) в `OnStockUpdate` обязательно используйте `lock (stock)` и проверку `if (!stock.IsDisposed)`.

---

## 🔐 Передача данных

SDK передаёт на серверы правообладателя данные для проверки лицензии и статистику использования. Подробнее: [PRIVACY.md](PRIVACY.md).

---

## ⚠️ Известные ограничения

* SDK собран под .NET 7 (`net7.0-windows`, `x64`). Поддержка .NET 7 со стороны Microsoft завершена, при сборке появится предупреждение `NETSDK1138`.
* При восстановлении пакетов `dotnet` может сообщить об известных уязвимостях в транзитивных зависимостях: `DotNetZip 1.16.0`, `System.Formats.Asn1 5.0.0`, `System.Text.Json 7.0.2` (High), `RestSharp 110.2.0` (Moderate).
* **Один экземпляр на сессию Windows:** `PbSdkFactory.Create()` разрешает только один активный экземпляр `IPbSdkManager` в процессе и в пользовательской сессии Windows (повторный вызов или запуск второго процесса бросает `InvalidOperationException`). После `StopAsync()` повторный `StartAsync()` запрещён и также выбрасывает `InvalidOperationException`.
* **Доступные серверы проп-площадок:**
  * **Привод Бондаря 1.0 (`PrivodBondar`):** поддержка в текущей версии SDK ограничена — доступ для проп-компаний и их трейдеров предоставляется по отдельному запросу в поддержку ([support@in.fsr-develop.com](mailto:support@in.fsr-develop.com)) при наличии технической возможности и согласования правообладателя.
  * **Prop-Broker / Привод Бондаря 2.0 (`PropBroker`):** для свободного тестирования без запроса доступны учебные серверы-тренажёры из справочника `slot.PublicServersInfo`. Попытка подключения к недоступному серверу отклоняется с `NotSupportedException`.
* **Встроенные лимитеры операций:** в SDK встроена защита от флуда подключений и торговых команд — при превышении частоты вызовы автоматически задерживаются или отклоняются.

---

## 📚 Структура документации проекта

* [`docs/01_getting_started.md`](docs/01_getting_started.md) — Установка, лицензия `cs.license`, подключение `PbSdk.nupkg` и настройка подключения к площадкам.
* [`docs/02_lifecycle.md`](docs/02_lifecycle.md) — Жизненный цикл `IPbSdkManager`, выбор площадок, настройка проп- и крипто-слотов, создание слоёв `ILayer` и готовность к торговле.
* [`docs/03_event_handling.md`](docs/03_event_handling.md) — Обработка финансовых данных, потокобезопасное чтение стакана, тиков, позиций и заявок.
* [`docs/04_api_reference.md`](docs/04_api_reference.md) — Справочник интерфейсов, матрица пяти площадок, свойства ордеров и торговые команды.
* [`docs/05_troubleshooting.md`](docs/05_troubleshooting.md) — Диагностика и решение типовых проблем при разработке роботов.

---

## 🤖 Для ИИ-ассистентов и автономных агентов

Если вы используете Cursor, Copilot, Windsurf, Claude Code, Codex или другие ИИ-агенты для разработки торговых роботов на базе CScalp SDK:
* Машиночитаемый индекс репозитория: [`llms.txt`](llms.txt)
* Строгие инварианты и ловушки компиляции/рантайма: [`AGENTS.md`](AGENTS.md)

---

## ✉️ Поддержка

Все вопросы и обращения: [support@in.fsr-develop.com](mailto:support@in.fsr-develop.com).

---

## 📄 Лицензия

Бинарные файлы SDK (`PbSdk.nupkg`) можно бесплатно использовать для любых целей без изменения кода. Документация и примеры распространяются по лицензии MIT. Подробнее: [LICENSE](LICENSE).

SDK, документация и примеры предоставляются «как есть», без каких-либо гарантий. Все риски, связанные с их использованием, включая ошибки, уязвимости и торговые потери, несёт пользователь.

© 2026 BAVInvest Ltd
