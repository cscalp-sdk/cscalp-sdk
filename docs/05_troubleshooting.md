# 5. Решение типовых проблем (Troubleshooting & FAQ)

Частые ошибки при настройке окружения и разработке роботов на базе **CScalp .NET SDK** (`PbSdk`) и способы их устранения.

---

## 5.1. Ошибка `Authorization failed` при вызове `await sdk.AuthAsync()`

**Симптомы:** программа падает на шаге `Authorization...` с исключением `Authorization failed`.

**Причины и решение:**
1. **Отсутствует файл лицензии:** убедитесь, что действующий `cs.license` лежит в `%APPDATA%\PbSdk\cs.license` (или в каталоге, указанном в `PbSdkManagerOptions.LicenseStorageDirectory`).
2. **Истёк срок действия лицензии:** проверьте файл в терминале CScalp или запросите обновлённый ключ в поддержке.
3. **Нет доступа к серверу авторизации:** проверьте интернет-соединение и правила фаервола для исходящих HTTPS-запросов процесса.

---

## 5.2. Криптобиржа (Binance / Bybit / OKX) подключается, но заявки не выставляются или не приходят балансы

**Симптомы:** слот подключился (`OnConnected`), стакан идёт, но торговые операции не выполняются или подключение прошло без авторизации по API-ключам.

**Причины и решение:**
1. **Не отключён режим просмотра (`ViewMarketOnly`):** у новых слотов Binance и Bybit по умолчанию `slot.ViewMarketOnly == true` (у OKX может быть `false`, но полагаться на значение по умолчанию не стоит). Перед `ConnectAsync` всегда явно установите:
   ```csharp
   if (slot.CheckFeature(DispatcherSlotFeature.ViewMarketOnlyAvailable))
   {
       slot.ViewMarketOnly = false;
   }
   ```
2. **Для OKX не задана парольная фраза:** помимо `slot.Account` и `slot.Password` необходимо заполнить `slot.AdditionalLoginData.Okex_PassPhrase`.
3. **Невалидные или неполные учётные данные:** перед `ConnectAsync` проверяйте `slot.IsEnoughDataToConnect` и `slot.IsValidLoginData(out string error)`.

---

## 5.3. Не восстанавливается пакет `PbSdk` при `dotnet restore`

**Симптомы:** ошибка `NU1101: Unable to find package PbSdk` или `NU1102`.

**Причины и решение:**
1. Запускайте `dotnet restore` из корня решения, где лежит `nuget.config` и папка `nupkg/`.
2. Убедитесь, что версия в `<PackageReference Include="PbSdk" Version="0.1.44" />` совпадает с именем `.nupkg` файла в `nupkg/`.

---

## 5.4. Ошибка `ERROR: Ticker not found` или пустой `ContractsTable.Contracts`

**Симптомы:** подключение успешно (`OnConnected`, `OnContractsTableUpdatedAsync`), но `SearchContractByID` возвращает `null` либо `ContractsTable.Contracts` пуст.

**Причины и решение:**
1. Вы подключились к серверу другой секции/рынка (например, FORTS вместо фондовой секции `TQBR`, или спот вместо фьючерсов).
2. Передан краткий тикер (`"GAZP"`) вместо полного `SecurityID` (`"TQBR.GAZP"`).
3. `ContractsTable` имеет иерархическую структуру (`Contracts` + дочерние `SubTables`). Чтобы вывести реальные коды всех доступных инструментов на площадке, используйте `GetAllContracts(ref list)`:
   ```csharp
   var allContracts = new List<IContractInfo>();
   sender.Slot.ContractsTable.GetAllContracts(ref allContracts);
   foreach (IContractInfo c in allContracts.Take(20))
   {
       Console.WriteLine($"Symbol: {c.Symbol} | SecurityID: {c.SecurityID} | Step: {c.Step}");
   }
   ```

---

## 5.5. Слой создан, но `layer.IsReplicationsDone` всегда `false`

**Симптомы:** `InvokeLayerAsync` вернул `ILayer`, стакан может обновляться, но `OnReplicationBegin` / `OnReplicationEnd` не приходят, и робот бесконечно ждёт готовности.

**Причина и решение:**
Не вызван завершающий метод `InvokeLayerEndAsync`. Сразу после создания нового слоя (`isnew == true`) и подписки `ILayerEventsReceiver` обязательно вызовите:
```csharp
if (layerData.isnew)
{
    await slot.InvokeLayerEndAsync(senderObj, layer, CancellationToken.None);
}
```

---

## 5.6. Ошибки компиляции при генерации кода (частые ловушки)

* **`LimitOrder` / `StopOrder` does not contain a definition for `ID`:** используйте `limitOrder._ID` и `stopOrder._ID` (с ведущим подчёркиванием).
* **`IServerInfo` does not contain `Host` / `Port`:** используйте `srv.EndpointStr`, `srv.StockLongName`, `srv.StockShortName`.
* **`LayerEventsReceiverSubscriptions` not found:** в ядре имя типа пишется через `b` — `LayerEventsReceiverSubscribtions`.
* **`OnPositionUpdate` не реализует интерфейс:** проверьте порядок параметров — в `IDispatcherSlotEventsReceiver` сначала `double price, decimal amount`, а в `ILayerEventsReceiver` сначала `decimal amount, double price`.
* **`CS1009: Unrecognized escape sequence` в пути Windows:** используйте verbatim-строку `@"%APPDATA%\PbSdk\cs.license"` или двойные слэши `\\`.

---

## 5.7. Исключение при чтении стакана (`OnStockUpdate`)

**Симптомы:** периодические `InvalidOperationException` или `NullReferenceException` при обходе `stock.Asks` / `stock.Bids`.

**Причина и решение:**
Ядро переиспользует буферы стакана между потоками. Перебор `Asks` и `Bids` выполняйте строго под блокировкой с проверкой `!stock.IsDisposed`:
```csharp
lock (stock)
{
    if (!stock.IsDisposed)
    {
        foreach (var row in stock.Asks)
        {
            double price = row.Price;
            decimal amount = row.Amount;
        }
    }
}
```
Свойства `stock.BestBid` и `stock.BestAsk` доступны напрямую без `lock`.

---

## 5.8. Исключение `InvalidOperationException` при создании SDK или после `StopAsync`

**Причина и решение:**
1. В одной пользовательской сессии Windows может работать только **один активный экземпляр SDK** (проверьте, не запущен ли второй процесс с `PbSdk`).
2. Экземпляр `IPbSdkManager` одноразовый в рамках процесса: не вызывайте `PbSdkFactory.Create()` повторно и не вызывайте `StartAsync()` после `StopAsync()`. Для переподключения используйте `slot.DisconnectAsync(...)` и `slot.ConnectAsync(...)` на уровне слота, не останавливая весь `IPbSdkManager`.

---

## 5.9. Заявка отклоняется (`SendOrder` возвращает `false`, срабатывает `OnLimitOrderOpFailed`)

**Причины и решение:**
1. **Цена не кратна шагу цены:** вычисляйте цену через `layer.ContractInfo.Step` и `Math.Round(price, layer.ContractInfo.Decimals)` (или `layer.ContractInfo.NormalizePrice(...)`).
2. **Недостаточно средств или лимиты риска:** проверьте `FreeAssets` в `OnFinDataUpdate` и ограничения счёта/биржи (`MinOrderAmount`, `MinNotional`).
3. **Отправка до готовности слоя:** проверьте `layer.DispatcherSlot.IsReady`, `!layer.IsReplications`, `layer.IsReplicationsDone` и `layer.IsStockReceived`.
4. **Срабатывание встроенного лимитера:** в SDK встроена защита от флуда операций — при частой отправке заявок или подключений вызовы могут задерживаться или отклоняться. Соблюдайте паузы и не дублируйте команды в цикле.

---

## 5.10. Исключение `NotSupportedException: Server is not available in SDK mode`

**Причина и решение:**
Выбранный сервер недоступен в текущей версии SDK:
1. Поддержка **Привода Бондаря 1.0** ограничена — подключение для проп-компаний и их трейдеров предоставляется по отдельному запросу в поддержку ([support@in.fsr-develop.com](mailto:support@in.fsr-develop.com)) при согласовании правообладателя.
2. Для свободного тестирования без запроса используйте учебные серверы-тренажёры **Prop-Broker (Привод Бондаря 2.0)** строго из актуального справочника `slot.PublicServersInfo` (или прямые криптобиржи).
