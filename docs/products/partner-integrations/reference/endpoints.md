# Методы API, модели и значения

Во всех путях `<baseUrl>` — адрес API CARGO.RUN. Адреса тестовой и промышленной сред запрашиваются у команды CARGO.RUN при подключении. Все методы, кроме `Account/Token`, требуют `Authorization: Bearer <token>`.

## Сводная таблица

| Метод | Назначение |
|---|---|
| `POST /api/Account/Token` | Получить M2M-токен |
| `GET /api/integrations/Organizations/Check` | Проверить организацию по ИНН |
| `POST /api/integrations/Organizations/Apply` | Создать организацию или получить доступ |
| `POST /api/integrations/Bids/Apply` | Создать или обновить заявку |
| `POST /api/integrations/Bids/Cancel` | Отменить заявку |
| `GET /api/integrations/Bids/GetList` | Получить созданные партнёром и транслируемые ему заявки |
| `GET /api/integrations/Bids/Get` | Получить карточку заявки |
| `GET /api/integrations/Bids/GetEvents` | Получить события заявки |
| `GET /api/integrations/Bids/GetPlannedRoute` | Получить плановый маршрут |
| `GET /api/integrations/Bids/GetActualRoute` | Получить фактический маршрут |
| `GET /api/integrations/Bids/GetDriverMessages` | Получить сообщения и файлы водителя |
| `POST /api/integrations/Tasks/Queue` | Поставить команды в очередь |
| `GET /api/integrations/Tasks/Queue` | Получить результат задачи |
| `POST /api/integrations/Tasks/Ping` | Проверить callback |

## `POST /api/Account/Token`

Получает токен по `client_credentials`. Авторизация не требуется.

Тело: [`ClientCredentialsTokenModel`](#clientcredentialstokenmodel). Ответ: [`ClientCredentialsTokenResponse`](#clientcredentialstokenresponse).

```json
{
  "grantType": "client_credentials",
  "clientId": "partner-client-id",
  "clientSecret": "partner-client-secret"
}
```

Успех: `200 OK`. Используйте `accessToken.token` и `accessToken.expiresIn`. Не вызывайте метод чаще двух раз за 30 секунд.

## `GET /api/integrations/Organizations/Check`

| Параметр | Где | Тип | Обязательно | Описание |
|---|---|---|---:|---|
| `inn` | query | string | Да | ИНН организации |

Успех: `200 OK`, модель [`IntegrationOrganizationCheckModel`](#integrationorganizationcheckmodel).

## `POST /api/integrations/Organizations/Apply`

Тело: [`CreateIntegrationOrganizationContext`](#createintegrationorganizationcontext).

Поля `name` и `inn` необязательны. С `inn` CARGO.RUN ищет организацию по ИНН.
Без `inn` метод использует общую техническую организацию и возвращает её `id`.
См. [правила выбора организации](../access.md#organization-selection).

Для новой организации, создаваемой партнёрским сервисом, сразу включается модуль
«Температурный режим». Успех: `200 OK`, модель
[`OrganizationApplyResult`](#organizationapplyresult).

## `POST /api/integrations/Bids/Apply`

Тело: [`ApplyBidFromIntegrationContext`](#applybidfromintegrationcontext). Результат: [`ApplyBidResultModel`](#applybidresultmodel).

Создаёт или полностью обновляет заявку, создаёт недостающие транспорт, водителей и
контрагента, применяет характеристики ТС и температурный режим и запускает заявку в
работу. Если координаты точки не переданы, CARGO.RUN определяет их по обязательному
адресу.

Метод принимает `bid.externalPlatformOrderId` (`string`) для связи заявки с заказом
на платформе текущего интеграционного клиента. Внешние идентификаторы заявки
`bid.externalId` и точек `bid.bidPoints[].externalId` имеют тип `string`. Если
заполнено `driver.fullName`, CARGO.RUN разделяет ФИО на фамилию, имя и отчество, а
отдельные поля имени не учитывает.

При обновлении заявка определяется в следующем порядке:

1. если передан `bid.externalId` и по нему найдена заявка организации, найденный
   `id` имеет приоритет над `bid.id`;
2. если после этого внутренний `id` не определён, а у интеграционного клиента
   настроена платформа, выполняется поиск по сочетанию организации, платформы и
   `bid.externalPlatformOrderId`;
3. если существующая заявка не найдена и `bid.id` не указан, создаётся новая.

`externalPlatformOrderId` не заменяет внутренний идентификатор CARGO.RUN и не
гарантируется как уникальный на уровне хранилища. Передавайте для одного заказа
стабильное значение, а после успешного создания сохраняйте возвращённый `id`.

Успех: `200 OK`:

```json
{
  "id": 12345,
  "isRouteBuilt": true
}
```

При нарушении валидации возвращается `400 Bad Request` с текстовым сообщением.

## `POST /api/integrations/Bids/Cancel`

Тело: [`CancelBidFromIntegrationContext`](#cancelbidfromintegrationcontext).
Отменяет доступную текущему партнёру заявку: как созданную партнёром, так и
созданную перевозчиком и транслируемую платформе.

Предпочтительный запрос — по внутреннему `id` CARGO.RUN:

```json
{
  "id": 12345
}
```

Если `id` неизвестен, заявку можно найти по строковому идентификатору заказа
платформы и ИНН перевозчика:

```json
{
  "externalPlatformOrderId": "2471970",
  "inn": "7701234567"
}
```

Если передан `id`, поля `externalPlatformOrderId` и `inn` не используются. При
поиске без `id` у интеграционного клиента должна быть настроена платформа, а `inn`
обязателен. Метод не принимает причину отмены и не требует заголовок
`X-Organization-Id`.

Успех: `200 OK` с пустым телом. Заявка получает статус `Canceled`, а в событийной
модели появляется `BidCanceled`. Уже завершённую или отменённую заявку повторно
отменить нельзя: метод возвращает бизнес-ошибку `400`. Асинхронной команды отмены
в `Tasks/Queue` нет.

## `GET /api/integrations/Bids/GetList`

Возвращает [`IntegrationBidListModel[]`](#integrationbidlistmodel):

- заявки, созданные текущим партнёром;
- заявки перевозчиков, транслируемые платформе партнёра.

Поле `isCreatedByPlatform` различает эти виды. `externalId` содержит
`bid.externalId`, а отдельное поле `externalPlatformOrderId` — строковый ID заказа,
с которым заявка связана на партнёрской платформе. Значение может быть передано
партнёром через `Bids/Apply` или указано перевозчиком в CARGO.RUN. Для последующих
вызовов методов чтения используйте `id` CARGO.RUN.

| Заголовок | Обязательно | Поведение |
|---|---:|---|
| `X-Organization-Id` | Нет | Если передан, возвращаются заявки только этой доступной организации. Без заголовка возвращаются заявки всех организаций, доступных интеграционному клиенту. |

Без непустого `$filter` сервер ограничивает список заявками, изменёнными за последние
30 дней. Любой явно переданный непустой `$filter` отменяет это окно, поэтому для
инкрементальной синхронизации всегда указывайте границу по `updatedAt`.

Сортировка по умолчанию — `updatedAt,id`. Ответ также содержит точки, кроме
начальных и сервисных, и события `events`. Поля `counterparty`, `vehicleType`,
`organizationInn` и `events` добавляются после основной выборки и не участвуют в
`$filter` и `$orderby`.

Поддерживает OData-параметры и заголовок `X-MetaCount`. Для пагинации используйте
`$top` не более `1000` и `$skip` либо курсор `(updatedAt,id)`.

Поля `counterparty`, `temperatureRegime` и `vehicleType` являются частью модели
ответа. Отдельного режима `GetList` без этих объектов нет; клиент должен игнорировать
неиспользуемые поля.

Для ближайшей непосещённой точки ответ содержит на уровне заявки:

- `estimatedBidPointId` — ID точки CARGO.RUN;
- `estimatedBidPointExternalId` — строковый идентификатор этой точки в системе партнёра;
- `estimatedEnterDate` — расчётное время прибытия в часовом поясе точки;
- `estimatedDuration` — оставшееся время до прибытия в формате `d.hh:mm:ss`.

Если расчётное время уже прошло, `estimatedDuration` равно нулю. Если ETA не
рассчитано или все точки посещены, эти поля отсутствуют или равны `null`.
`estimatedDuration` вычисляется на момент формирования ответа и не участвует в
`$filter` и `$orderby`.

!!! warning "Миграция с GetCurrentList"
    `GET /api/integrations/Bids/GetCurrentList` удалён. Используйте `GetList` и
    определяйте источник заявки по `isCreatedByPlatform`. Отсутствие
    `X-Organization-Id` означает выборку по всем доступным организациям, а не по одной
    текущей организации.

## `GET /api/integrations/Bids/Get`

| Параметр | Где | Тип | Обязательно | Описание |
|---|---|---|---:|---|
| `id` | query | int64 | Да | ID заявки CARGO.RUN |

Успех: `200 OK`, модель [`IntegrationBidModel`](#integrationbidmodel).

Если заявка не существует, удалена или недоступна интеграционному клиенту, в
обычном случае возвращается `200 OK` с пустым телом. Клиент должен проверять тело
ответа до десериализации модели.

## `GET /api/integrations/Bids/GetEvents`

Параметр `id` — обязательный ID заявки CARGO.RUN. Успех:
[`IntegrationBidEventModel[]`](#integrationbideventmodel). Значения `type`:
[`IntegrationBidEventType`](#integrationbideventtype).

События самой заявки возвращаются в часовом поясе организации, события точек — в
часовом поясе соответствующей точки. События сервисных точек не возвращаются.
Массив представляет текущее состояние, вычисленное по фактическим датам, а не
полный журнал изменений.

## `GET /api/integrations/Bids/GetPlannedRoute`

Параметр `id` — обязательный ID заявки. Успех: [`RouteSimpleModel`](#routesimplemodel). Модель содержит расчётные показатели; геометрия планового маршрута в базовом синхронном ответе не используется партнёрским сценарием.

```http
GET <baseUrl>/api/integrations/Bids/GetPlannedRoute?id=12345
Authorization: Bearer <accessToken.token>
```

```json
{
  "id": 98765,
  "distance": 820000,
  "duration": 43200,
  "distanceWithoutEmptyMileage": 820000,
  "emptyMileageDistance": 0,
  "durationWithoutEmptyMileage": 43200
}
```

Расстояния указаны в метрах, продолжительность — в секундах.

## `GET /api/integrations/Bids/GetActualRoute`

| Параметр | Тип | Обязательно | По умолчанию | Описание |
|---|---|---:|---:|---|
| `id` | int64 | Да | — | ID заявки CARGO.RUN |
| `coordinateIntervalSeconds` | int32 | Нет | `60` | Минимальный интервал между координатами; `0` отключает прореживание |

Успех: [`CarRouteForExternalModel[]`](#carrouteforexternalmodel).

## `GET /api/integrations/Bids/GetDriverMessages`

Параметр `id` — обязательный ID заявки. Возвращает [`ChatMessageGetModel[]`](#chatmessagegetmodel), поддерживает OData и `X-MetaCount`.

Ссылки `files[].accessUrlLink` временные; не храните их как постоянные.

## `POST /api/integrations/Tasks/Queue`

Тело: [`QueuedApiTaskCommandsCollectionModel`](#queuedapitaskcommandscollectionmodel). Ответ: [`EnqueueApiTasksResponseModel`](#enqueueapitasksresponsemodel).

Необязательный заголовок:

| Заголовок | Ограничение | Назначение |
|---|---|---|
| `Idempotency-Key` | До 100 символов | Возвращает те же задачи при повторе в течение 24 часов |

Поддерживаются только комбинации `Write/Read/ReadQuery` для `Bid`, перечисленные в
разделе [Асинхронная очередь](../async-queue.md). `Write` использует тот же контракт,
что `Bids/Apply`. `ReadQuery` эквивалентен `Bids/GetList` без
`X-Organization-Id`.

Успешная постановка возвращает сведения о созданных задачах и их `id`. Для каждой команды может быть `status="Success"` или `status="Failed"`.

## `GET /api/integrations/Tasks/Queue`

| Параметр | Тип | Обязательно | Описание |
|---|---|---:|---|
| `id` | int64 | Да | ID задачи текущего интеграционного клиента |

Успех: [`QueuedApiTaskGetResultsModel`](#queuedapitaskgetresultsmodel). Пока задача выполняется, ответ содержит `Retry-After`.

## `POST /api/integrations/Tasks/Ping`

Не принимает тело. Отправляет тестовый подписанный webhook на настроенный callback и возвращает результат доставки.

## Общие HTTP-коды

| Код | Значение |
|---:|---|
| `200` | Успешное чтение или синхронная команда |
| `202` | Асинхронная команда принята в обработку; фактическое поведение постановки задач |
| `400` | Ошибка формата, валидации или бизнес-правила |
| `401` | Токен отсутствует, недействителен или истёк |
| `403` | Нет доступа к операции или организации |
| `404` | Ресурс не найден в методах, где этот статус явно предусмотрен; чтение недоступной заявки обычно возвращает `200` с пустым телом |
| `429` | Превышена допустимая частота запросов |

## Дополнительные интеграционные методы

Методы `Organizations/GetClients`, `Organizations/MarkClientPaid` и `Drivers/ConfirmAuthorization` относятся к привлечению клиентов и подтверждению авторизации водителей, а не к основному сценарию обмена заявками. Их нельзя включать в реализацию партнёра без отдельного согласования бизнес-сценария и прав с CARGO.RUN.

---

--8<-- "docs/products/partner-integrations/reference/models.md"

---

--8<-- "docs/products/partner-integrations/reference/enums.md"
