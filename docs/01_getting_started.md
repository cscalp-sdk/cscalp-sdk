# 1. Установка и настройка окружения (Getting Started)

Это руководство описывает подготовку рабочего места, настройку лицензии `cs.license`, подключение NuGet-пакета `PbSdk` и первый запуск демонстрационного проекта `PbSdkConsole` на базе **CScalp .NET SDK**.

Готовый консольный пример `PbSdkConsole` подключается к учебному серверу-тренажёру **Prop-Broker (Привод Бондаря 2.0)**. Особенности подключения остальных четырёх площадок (Привод Бондаря 1.0, Binance, Bybit, OKX) разобраны в разделе 1.5 и в [`docs/04_api_reference.md`](04_api_reference.md).

---

## 1.1. Системные требования

* **Операционная система:** Windows 10, Windows 11 или Windows Server 2019/2022 (строго 64-разрядная архитектура `x64`).
* **Платформа разработки:** [.NET 7.0 SDK](https://dotnet.microsoft.com/download/dotnet/7.0) (`net7.0-windows`, `x64`).
* **Среда выполнения (для запуска готового приложения):** .NET 7 Desktop Runtime (`windowsdesktop`, `x64`).
* **IDE:** Visual Studio 2022, JetBrains Rider или VS Code (с расширением C# Dev Kit).
* **Доступы:**
  1. Действующий файл пользовательской лицензии CScalp — **`cs.license`**.
  2. Учётные данные выбранной площадки (логин и пароль для проп-площадок либо API-ключ и секрет для криптобирж; для OKX дополнительно парольная фраза).

---

## 1.2. Размещение файла лицензии (`cs.license`)

При вызове `await sdk.AuthAsync()` библиотека проверяет наличие и цифровую подпись файла лицензии, после чего загружает настройки и каталог доступных серверов проп-площадок.

По умолчанию поместите файл `cs.license` по пути:
```text
%APPDATA%\PbSdk\cs.license
```
*(Полный путь: `C:\Users\<ИмяПользователя>\AppData\Roaming\PbSdk\cs.license`.)*

Если нужно хранить лицензию в другом каталоге, передайте путь при создании менеджера SDK:
```csharp
var options = new PbSdkManagerOptions
{
    LicenseStorageDirectory = @"C:\Path\To\LicenseDir"
};
IPbSdkManager sdk = PbSdkFactory.Create(options);
```

---

## 1.3. Устройство проекта и подключение `PbSdk.nupkg`

NuGet-пакет CScalp SDK (исторический идентификатор `PbSdk`) распространяется локально в папке `nupkg/` репозитория, а транзитивные зависимости (`Serilog`, `Newtonsoft.Json`, `Grpc.Net.Client` и др.) восстанавливаются с `nuget.org`.

В корне решения расположен файл `nuget.config`:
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

Проект (`.csproj`) должен использовать `net7.0-windows`, `x64` и `AllowUnsafeBlocks` (см. `PbSdkConsole/PbSdkConsole.csproj`):
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net7.0-windows</TargetFramework>
    <OutputType>Exe</OutputType>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <PlatformTarget>x64</PlatformTarget>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="PbSdk" Version="0.1.44" />
  </ItemGroup>
</Project>
```

---

## 1.4. Настройка подключения в `PbSdkConsole/Program.cs` (Prop-Broker / ПБ 2.0)

Пример [`PbSdkConsole/Program.cs`](../PbSdkConsole/Program.cs) читает название сервера (`CSCALP_SERVER_NAME`) и логин (`CSCALP_ACCOUNT`) из переменных окружения, а пароль запрашивает в консоли в скрытом режиме (либо берёт из `CSCALP_PASSWORD`, если переменная передана из менеджера секретов).

Задайте сервер и логин перед запуском в PowerShell:

```powershell
$env:CSCALP_SERVER_NAME = "YOUR_SERVER_NAME" # Точное название сервера из справочника слота
$env:CSCALP_ACCOUNT     = "YOUR_LOGIN"       # Логин торгового счёта
dotnet run --project PbSdkConsole/PbSdkConsole.csproj
```

Код инструмента при необходимости меняется в [`PbSdkConsole/Program.cs`](../PbSdkConsole/Program.cs):

```csharp
string _tickerSecurityID = "TQBR.GAZP";      // Уникальный код инструмента (РежимТоргов.Тикер)
```

> [!CAUTION]
> Не храните пароли, API-ключи и пассфразы в исходном коде и не передавайте пароли открытым текстом в командах PowerShell (команды сохраняются в истории терминала Windows).

### Как узнать точное название сервера (`StockLongName`)?
После `await _sdk.AuthAsync()`, `Initialize()`, `StartAsync()` и создания слота `IDispatcherSlot` коллекция `slot.PublicServersInfo` содержит список серверов (`IServerInfo`), доступных по вашей лицензии. Вывести их в консоль можно так:
```csharp
foreach (IServerInfo srv in slot.PublicServersInfo)
{
    Console.WriteLine($"Сервер: '{srv.StockLongName}' ({srv.StockShortName}) | Эндпоинт: {srv.EndpointStr}");
}
```
Передайте нужное значение `StockLongName` в переменную окружения `CSCALP_SERVER_NAME`.

### Почему лучше использовать `SecurityID`, а не `Symbol`?
На площадках с несколькими режимами торгов или секциями краткий тикер (`Symbol`, например `GAZP`) может повторяться. Полный `SecurityID` (например, `TQBR.GAZP`) гарантирует однозначный поиск через `slot.ContractsTable.SearchContractByID(_tickerSecurityID)`.

---

## 1.5. Подключение к другим площадкам (Привод Бондаря 1.0, Binance, Bybit, OKX)

* **Привод Бондаря 1.0 (`PrivodBondar`):** используется `sdk.PrivodBondarDispatcher` (слот `XDealingCommon`). Поддержка Привода Бондаря 1.0 в текущей версии SDK ограничена: доступ для проп-компаний и их трейдеров предоставляется по отдельному запросу в поддержку ([support@in.fsr-develop.com](mailto:support@in.fsr-develop.com)) при наличии технической возможности и согласования правообладателя.
* **Prop-Broker (Привод Бондаря 2.0):** используется `sdk.PropBrokerDispatcher` (слот `XPropBrokerCommon`). Выбирается доступный учебный сервер-тренажёр из `slot.PublicServersInfo`, затем задаются `slot.Account` и `slot.Password`.
* **Криптобиржи (Binance, Bybit, OKX):** используются `sdk.BinanceDispatcher`, `sdk.BybitDispatcher`, `sdk.OkxDispatcher`. Два главных отличия:
  1. **Не нужно задавать `slot.PublicServerInfo`** — эндпоинт биржи зашит внутри слота.
  2. **Явно задавайте режим просмотра до подключения:** у новых слотов Binance и Bybit по умолчанию `slot.ViewMarketOnly == true`, а у OKX может быть `false`. Всегда выставляйте `slot.ViewMarketOnly = false` для авторизации по API-ключам и торговли (или `true` для режима просмотра) до вызова `slot.ConnectAsync(...)`.
  3. Для **OKX** кроме `Account` (API Key) и `Password` (API Secret) требуется `slot.AdditionalLoginData.Okex_PassPhrase`.

Подробные примеры и матрица площадок — в [`docs/02_lifecycle.md`](02_lifecycle.md) и [`docs/04_api_reference.md`](04_api_reference.md).

---

## 1.6. Сборка и первый запуск

Выполните в терминале из корня репозитория:
```bash
dotnet restore PbSdk.sln
dotnet run --project PbSdkConsole/PbSdkConsole.csproj
```

Что произойдёт при запуске `PbSdkConsole`:
1. Создастся `IPbSdkManager`, пройдёт авторизация лицензии `AuthAsync()`, инициализируется и запустится ядро (`Initialize()`, `StartAsync()`).
2. В диспетчере Prop-Broker (`_sdk.PropBrokerDispatcher`) создастся или восстановится слот `DispatcherSlotType.XPropBrokerCommon` и подключится слушатель `DispatcherSlotEventsReceiver`.
3. Слот установит соединение с выбранным сервером (`slot.ConnectAsync`).
4. После получения таблицы инструментов (`OnContractsTableUpdatedAsync`) программа найдёт `TQBR.GAZP`, создаст слой `ILayer`, подпишет `LayerEventsReceiver` и запустит репликацию (`InvokeLayerEndAsync`).
5. В фоновом потоке запустится `RunLayerTradingSample_1()`, который дождётся готовности стакана и при наличии открытой лонговой позиции по `TQBR.GAZP` выставит лимитную заявку на закрытие (`+30` шагов) и серверный стоп-лосс (`-30` шагов).
6. Для штатной остановки нажмите любую клавишу — `await _sdk.StopAsync()` закроет соединения и сохранит конфигурацию слота.
