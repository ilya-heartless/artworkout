# Архитектура multiplayer drawing в ArtWorkout

Я бы строил веб-версию ArtWorkout так: **весь интерфейс на React, а сам canvas-рендер вынес бы в Pixi.js**.

React отвечает за продуктовый интерфейс:

```text
урок / workout
выбранный artwork
панель инструментов
участники комнаты
прогресс
модалки
статус подключения
```

А Pixi.js отвечает за realtime-рисование:

```text
strokes
remote cursors
interpolation
smoothing
render loop
отрисовку canvas
```

Такое разделение важно, потому что React хорошо подходит для UI, но плохо подходит для высокочастотного рисования, где события могут приходить десятки раз в секунду. Если каждую точку кисти класть в React state, приложение начнёт делать лишние rerender’ы и может лагать. Поэтому React управляет приложением, а Pixi.js императивно управляет сценой.

---

# Как держал бы state на клиенте

Я бы разделил клиентский state на несколько слоёв.

## 1. React / Zustand state

В React/Zustand я бы держал обычное состояние интерфейса:

```ts
type AppState = {
  lessonId: string;
  workoutId?: string;
  artworkId: string;
  currentStep: number;
  selectedTool: ToolState;
  participants: Participant[];
  connectionStatus: 'connected' | 'reconnecting' | 'offline';
};
```

Сюда относятся:

```text
выбранный рисунок
текущий этап урока
выбранный инструмент
цвет и размер кисти
список участников
статус подключения
```

Эти данные не меняются 60 раз в секунду, поэтому их нормально хранить в React/Zustand.

---

## 2. Pixi Drawing Engine state

Само рисование я бы не хранил напрямую в React state.  
Для этого нужен отдельный `DrawingEngine`.

Примерно так:

```ts
type Point = {
  x: number;
  y: number;
  pressure?: number;
  t: number;
};

type Stroke = {
  strokeId: string;
  userId: string;
  tool: {
    type: 'brush' | 'eraser' | 'marker';
    color: string;
    size: number;
    opacity: number;
  };
  points: Point[];
  status: 'pending' | 'confirmed' | 'rejected';
};
```

Pixi Drawing Engine хранит:

```text
active local stroke
remote active strokes
confirmed strokes
remote cursors
buffer входящих точек
render loop
```

Условно:

```ts
class DrawingEngine {
  startStroke(stroke: Stroke): void {}
  appendPoints(strokeId: string, points: Point[]): void {}
  endStroke(strokeId: string): void {}
  rollbackStroke(strokeId: string): void {}
  markStrokeConfirmed(strokeId: string): void {}
  renderRemoteCursor(userId: string, point: Point): void {}
}
```

React не должен знать про каждую точку.  
React говорит: “выбрана кисть 8px, чёрный цвет”, а Pixi уже рисует.

---

## 3. Network state

Отдельно я бы держал сетевое состояние:

```ts
type NetworkState = {
  lastServerSeq: number;
  pendingEvents: Map<string, ClientEvent>;
  connectionStatus: 'connected' | 'reconnecting' | 'offline';
};
```

Здесь хранятся:

```text
события, которые отправили, но ещё не получили подтверждение
последний serverSeq
статус сокета
логика reconnect
```

---

# Какие данные кэшируются на клиенте

На клиенте я бы кэшировал:

```text
artwork/template
lesson/workout metadata
настройки инструмента
confirmed strokes
pending local strokes
lastServerSeq
participants/presence state
```

Где хранить:

```text
React Query — данные урока, artwork, metadata
Zustand — UI/tool/network state
IndexedDB — локальные pending strokes или draft
Pixi memory — активная сцена и визуальные объекты
```

Например, если пользователь временно потерял интернет или обновил страницу, можно восстановить локальные pending strokes из IndexedDB и после reconnect попробовать отправить их снова.

---

# Что происходит, когда пользователь рисует

Когда пользователь зажимает мышь или палец на canvas:

```text
pointerdown
  → создаём strokeId
  → рисуем stroke локально через Pixi
  → отправляем stroke.start
```

Пока пользователь ведёт мышкой:

```text
pointermove
  → добавляем точки в local buffer
  → сразу рисуем их локально через Pixi
  → раз в 50–100 ms отправляем batch stroke.points
```

Когда отпустил:

```text
pointerup
  → заканчиваем stroke локально
  → отправляем stroke.end
```

Важно: мы **не отправляем картинку canvas** и **не отправляем каждую точку отдельно на каждый `pointermove`**. Это может перегрузить сеть и сервер, особенно если в комнате несколько пользователей.

Вместо этого клиент складывает точки в локальный buffer и отправляет их батчами. Для активного рисования я бы выбрал примерно **50–100 ms**. Для менее критичных событий, например cursor position или presence, можно использовать **100–500 ms**.

---

# Что приходит по WebSocket

По WebSocket идут не изображения, а команды рисования:

```text
room.join
room.resume
stroke.start
stroke.points
stroke.end
stroke.ack
stroke.reject
cursor.move
presence.update
sync.required
```

Пример `stroke.start`:

```json
{
  "type": "stroke.start",
  "roomId": "room-1",
  "strokeId": "stroke-123",
  "clientEventId": "evt-1",
  "tool": {
    "type": "brush",
    "color": "#000000",
    "size": 8,
    "opacity": 1
  },
  "point": {
    "x": 100,
    "y": 200,
    "pressure": 0.7,
    "t": 0
  }
}
```

Пример batch точек:

```json
{
  "type": "stroke.points",
  "roomId": "room-1",
  "strokeId": "stroke-123",
  "clientEventId": "evt-2",
  "points": [
    { "x": 120, "y": 300, "pressure": 0.7, "t": 0 },
    { "x": 124, "y": 304, "pressure": 0.8, "t": 16 },
    { "x": 130, "y": 312, "pressure": 0.6, "t": 32 }
  ]
}
```

Пример `stroke.end`:

```json
{
  "type": "stroke.end",
  "roomId": "room-1",
  "strokeId": "stroke-123",
  "clientEventId": "evt-3"
}
```

---

# Как рисуются remote strokes

На стороне другого пользователя точки тоже не обязательно рисуются ровно “как пришли”.

Я бы делал небольшой remote buffer:

```text
получили stroke.points
  → положили точки в remote buffer
  → сгладили / интерполировали
  → Pixi отрисовал плавную линию через requestAnimationFrame
```

Это нужно, потому что сеть нестабильная. События могут приходить неравномерно: одно быстро, другое с задержкой. Если рисовать их сразу без сглаживания, линия у другого пользователя может дёргаться.

Поэтому Pixi Drawing Engine получает точки, делает interpolation/smoothing и уже потом отрисовывает stroke.

---

# Optimistic updates

Optimistic update здесь обязательный.

Пользователь должен видеть свою линию сразу, без ожидания сервера. Поэтому локальный flow такой:

```text
пользователь рисует
  → Pixi сразу рисует stroke локально
  → событие кладётся в pendingQueue
  → событие отправляется на сервер
  → сервер подтверждает событие
  → клиент помечает событие как confirmed
```

То есть сервер не участвует в том, чтобы пользователь увидел собственную линию. Сервер нужен для синхронизации с другими участниками и для сохранения официального порядка событий.

---

# `strokeId`, `clientEventId`, `serverSeq` и `ack`

Для реконсиляции я бы использовал три идентификатора:

```text
strokeId       — ID одного мазка / линии
clientEventId  — ID конкретного события, которое отправил клиент
serverSeq      — официальный порядок события на сервере
```

## `strokeId`

`strokeId` — это ID одного мазка от `pointerdown` до `pointerup`.

Например:

```text
зажал мышку
  → провёл линию
  → отпустил мышку
```

Это один stroke.

Все события внутри этого мазка имеют один `strokeId`:

```text
stroke.start  → stroke-123
stroke.points → stroke-123
stroke.points → stroke-123
stroke.end    → stroke-123
```

Он нужен, чтобы Pixi понял: эти точки относятся к одной линии, а не к разным мазкам.

---

## `clientEventId`

`clientEventId` — это ID конкретного сообщения, которое клиент отправил серверу.

Один stroke может состоять из нескольких сообщений:

```text
stroke.start
stroke.points
stroke.points
stroke.points
stroke.end
```

И у каждого сообщения будет свой `clientEventId`.

Например:

```json
{
  "type": "stroke.points",
  "strokeId": "stroke-123",
  "clientEventId": "evt-001",
  "points": [
    { "x": 110, "y": 205 }
  ]
}
```

Клиент кладёт это событие в `pendingQueue`, потому что он уже нарисовал его локально, но ещё не знает, принял ли его сервер.

---

## `ack`

`ack` — это сокращение от **acknowledgement**, то есть подтверждение от сервера.

Клиент отправил событие:

```json
{
  "type": "stroke.points",
  "clientEventId": "evt-001",
  "strokeId": "stroke-123",
  "points": [
    { "x": 110, "y": 205 }
  ]
}
```

Сервер отвечает:

```json
{
  "type": "stroke.ack",
  "clientEventId": "evt-001",
  "serverSeq": 501
}
```

Это значит:

```text
сервер получил evt-001
сервер принял это событие
событие получило официальный номер 501
клиент может убрать evt-001 из pendingQueue
```

Также `clientEventId` помогает при reconnect. Если клиент повторно отправит то же событие, сервер сможет понять, что это дубликат, и не применит его второй раз.

---

## `serverSeq`

`serverSeq` — это порядковый номер события, который назначает сервер внутри комнаты.

Например сервер получил события так:

```text
serverSeq = 501 → User A stroke.points
serverSeq = 502 → User B stroke.start
serverSeq = 503 → User A stroke.points
serverSeq = 504 → User B stroke.points
```

Все клиенты должны применить события именно в этом порядке.

Это важно, потому что по сети события могут прийти в разном порядке. У одного клиента сначала может прийти событие от User A, у другого — от User B. Но сервер задаёт официальный порядок.

При reconnect клиент отправляет:

```json
{
  "type": "room.resume",
  "roomId": "room-1",
  "lastServerSeq": 503
}
```

Сервер понимает:

```text
клиент видел все события до 503
надо дослать всё после 503
```

Если событий немного — сервер досылает missed events.  
Если клиент сильно отстал — можно отдать весь список confirmed strokes и заново отрисовать canvas через Pixi.

---

# Почему нельзя обойтись одним ID

Одного `strokeId` недостаточно, потому что один stroke состоит из нескольких сообщений. Нужно понимать, какое конкретное сообщение подтверждено сервером.

Одного `clientEventId` недостаточно, потому что он описывает конкретное сообщение, но не говорит, к какой линии относятся точки.

Одного `serverSeq` тоже недостаточно, потому что клиент создаёт событие до того, как сервер его получил. Пока сервер не ответил, у события ещё нет `serverSeq`.

Поэтому они работают вместе:

```text
strokeId       — собирает точки в одну линию
clientEventId  — подтверждает конкретную отправку клиента
serverSeq      — задаёт общий порядок событий в комнате
```

---

# Серверная часть: протокол и формат сообщений

На сервере я бы выбрал **WebSocket + JSON на старте**.

WebSocket подходит, потому что у нас двусторонний realtime:

```text
клиент → сервер: я рисую
сервер → клиенты: другой пользователь рисует
```

HTTP polling дал бы лишнюю задержку.  
SSE больше подходит для server-to-client, а здесь нужно активно отправлять события в обе стороны.  
WebRTC для первого решения был бы сложнее: NAT, reconnect, запись истории, модерация и поддержание общего состояния комнаты.

JSON на старте тоже нормальный выбор, потому что сообщения простые:

```text
координаты
цвет
размер кисти
tool type
strokeId
clientEventId
serverSeq
```

JSON легко дебажить, логировать и менять. Если позже появится высокая нагрузка, можно перейти на MessagePack или Protobuf, но я бы не начинал с этого.

---

# Серверный flow

На сервере я бы сделал такие компоненты:

```text
WebSocket Gateway
Room Manager
Event Sequencer
Persistence Worker
Redis Pub/Sub или Redis Streams
Database
```

Flow обработки события:

```text
client sends stroke event
  → WebSocket Gateway принимает сообщение
  → проверяет auth, roomId, права пользователя и формат события
  → Room Manager определяет комнату
  → Event Sequencer назначает serverSeq
  → сервер отправляет ack автору события
  → сервер broadcast'ит событие другим участникам комнаты
  → Persistence Worker асинхронно сохраняет событие в базу
```

Важно: я бы не ждал запись в базу перед broadcast.  
Иначе latency базы начнёт влиять на плавность рисования.

Для realtime UX лучше:

```text
validate
  → assign serverSeq
  → broadcast
  → async persist
```

---

# Что хранится в базе

В базе я бы хранил persistent-данные:

```text
users
lessons / workouts
artworks / templates
rooms / sessions
room_participants
strokes
progress
```

Основной источник правды для canvas — это **не картинка**, а список strokes.

Пример stroke в базе:

```json
{
  "strokeId": "stroke-123",
  "roomId": "room-1",
  "userId": "user-1",
  "tool": {
    "type": "brush",
    "color": "#000000",
    "size": 8,
    "opacity": 1
  },
  "points": [
    { "x": 100, "y": 200, "pressure": 0.7, "t": 0 },
    { "x": 105, "y": 205, "pressure": 0.7, "t": 16 }
  ],
  "serverSeqStart": 501,
  "serverSeqEnd": 506,
  "createdAt": "2026-05-13T10:00:00Z"
}
```

Cursor events и presence я бы в базу не писал. Это ephemeral realtime state. Его можно держать в памяти или Redis.

---

# Как восстанавливать canvas при входе или reconnect

Для MVP я бы восстанавливал canvas через stroke history.

То есть при входе в комнату:

```text
client joins room
  → server returns confirmed strokes
  → Pixi Drawing Engine заново отрисовывает canvas
  → дальше клиент получает realtime events по WebSocket
```

При reconnect:

```text
client reconnects
  → отправляет lastServerSeq
  → server возвращает missed events после lastServerSeq
  → Pixi применяет эти events
```

Если клиент сильно отстал или server не может быстро дослать missed events:

```text
server отдаёт весь список confirmed strokes
  → Pixi полностью пересобирает canvas
```

Это проще и надёжнее для MVP, чем хранить canvas как картинку.

Snapshots я бы добавлял позже только как оптимизацию, если strokes станет слишком много и replay начнёт занимать заметное время. Но snapshot не обязательно должен быть PNG/JPEG. Картинку можно хранить как preview для галереи или обложку завершённого workout, но не как основной источник состояния.

Основной источник состояния лучше оставить таким:

```text
strokes/events
```

---

# Как организована синхронизация между серверами

Если сервер один, active room state можно держать in-memory:

```text
roomId → participants
roomId → sockets
roomId → lastServerSeq
roomId → activeStrokes
```

Если серверов несколько, нужен Redis Pub/Sub или Redis Streams.

Например:

```text
Client A → WebSocket Gateway 1
Client B → WebSocket Gateway 2

Gateway 1 получил stroke
  → публикует событие в Redis channel room-1
  → Gateway 2 получает событие
  → отправляет его Client B
```

В Redis можно держать ephemeral-состояние:

```text
room:{roomId}:participants
room:{roomId}:lastServerSeq
room:{roomId}:activeStrokes
```

База хранит долгоживущие данные, Redis — состояние активных комнат, WebSocket Gateway — соединения пользователей.

---

# Почему это подходит именно ArtWorkout

Для ArtWorkout важно разделить обычный продуктовый UI и высокочастотный drawing engine.

React хорош для:

```text
уроков
выбора рисунка
панелей
прогресса
участников
модалок
настроек
```

Pixi.js хорош для:

```text
canvas/WebGL-рендера
большого количества strokes
remote cursors
сглаживания
интерполяции
render loop
```

WebSocket event model хорошо ложится на природу рисования, потому что рисование — это поток событий:

```text
stroke.start
stroke.points
stroke.end
```

ArtWorkout — это не Figma и не Google Docs. Здесь не нужно тяжёлое CRDT/OT-редактирование сложной структуры объектов. Пользователи в основном добавляют strokes на общий canvas, и серверу достаточно упорядочить эти события через `serverSeq`.

---

# Почему не альтернативы

## Почему не чистый React-rendering

React не должен быть render loop для кисти.  
Если хранить каждую точку в React state, будут лишние rerender’ы и проблемы с производительностью.

## Почему не bitmap streaming

Отправлять картинку canvas плохо:

```text
много трафика
сложно делать undo/redo
сложно делать replay
сложно анализировать прогресс
сложно восстанавливаться после reconnect
```

Лучше отправлять данные stroke: координаты, pressure, цвет, размер кисти и tool type.

## Почему не CRDT/OT

CRDT/OT нужны, когда много пользователей редактируют одну сложную структуру с конфликтами.

В ArtWorkout модель проще:

```text
один пользователь добавил stroke
другой пользователь добавил stroke
сервер упорядочил события
клиенты применили события
```

Поэтому event-based модель проще и практичнее.

