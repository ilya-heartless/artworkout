# Вопрос 2. Что изменится при росте в 10 раз

При росте в 10 раз я бы ожидал, что основные проблемы появятся не в React-интерфейсе, а в realtime-части: WebSocket-соединениях, количестве stroke events, fan-out рассылке по комнатам, хранении истории strokes и восстановлении после reconnect.

Если в MVP у нас небольшое количество комнат и пользователей, можно держать room state in-memory и просто рассылать события через один WebSocket Gateway. Но при росте в 10 раз такой подход начнёт упираться в масштабирование.

---

## 1. Первое бутылочное горлышко - WebSocket connections

Когда пользователей становится больше, растёт количество постоянных WebSocket-соединений.

Проблема не только в том, что соединений много, а в том, что каждое соединение держит память, heartbeat, состояние пользователя и подписку на комнату.

Что бы я заложил заранее:

```text
connection lifecycle
heartbeat / ping-pong
reconnect with backoff
лимиты на комнату
метрики по active connections
```

Я бы сразу проектировал WebSocket Gateway как stateless насколько возможно, чтобы потом можно было горизонтально масштабировать несколько gateway-инстансов.

---

## 2. Второе бутылочное горлышко - fan-out внутри комнат

В ArtWorkout один пользователь рисует, а сервер должен разослать его stroke events всем остальным участникам комнаты.

Если в комнате 2 человека — это просто.

Но если комнат много и пользователей больше, сервер начинает тратить много ресурсов именно на рассылку:

```text
1 событие от User A
  → отправить User B
  → отправить User C
  → отправить User D
  → ...
```

Что бы я заложил заранее:

```text
room-based routing
batching stroke.points
throttling cursor.move
не отправлять событие обратно автору, если оно уже применено optimistic
```

То есть для ArtWorkout важно уменьшать количество сообщений, но не ломать ощущение realtime.

---

## 3. Третье бутылочное горлышко - слишком частые drawing events

Если отправлять событие на каждый `pointermove`, сервер быстро начнёт получать слишком много сообщений.

Поэтому я бы заранее отправлял не каждую точку отдельно, а batch точек:

```text
pointermove → local buffer
каждые 50–100 ms → stroke.points batch
```

Для менее критичных событий, например `cursor.move`, можно использовать ещё более редкую отправку:

```text
100–500 ms
```

Это снижает нагрузку на сервер и сеть, но UX остаётся нормальным, потому что локальный пользователь видит свою линию сразу, а удалённый пользователь видит её через interpolation/smoothing.

---

## 4. Четвёртое бутылочное горлышко - Redis / синхронизация между gateway

Когда WebSocket Gateway станет несколько, появится проблема: пользователи одной комнаты могут оказаться на разных серверах.

Например:

```text
User A подключён к Gateway 1
User B подключён к Gateway 2
```

Если User A рисует, Gateway 2 тоже должен узнать об этом событии.

Поэтому я бы заранее заложил Redis Pub/Sub или Redis Streams:

```text
Gateway 1 получил stroke
  → публикует событие в Redis channel room-1
  → Gateway 2 получает событие
  → отправляет его своим клиентам
```

На MVP можно начать с одного gateway, но архитектурно room manager и event protocol я бы делал так, чтобы потом легко вынести синхронизацию в Redis.

---

## 5. Пятое бутылочное горлышко - база данных

Я бы не писал каждое мелкое событие синхронно в базу перед broadcast.

Плохой вариант:

```text
client event
  → write DB
  → broadcast
```

Так база начнёт влиять на latency рисования.

Лучше:

```text
client event
  → validate
  → assign serverSeq
  → broadcast
  → async persist
```

При росте в 10 раз база может начать страдать от большого количества insert’ов, особенно если сохранять каждый `stroke.points` как отдельную запись.

Что бы я пересмотрел:

```text
сохранять stroke целиком после stroke.end
агрегировать points в chunks
писать batch'ами
не сохранять cursor.move
не сохранять presence events
```

То есть в базе должен быть не весь realtime-шум, а только значимое состояние: strokes, rooms, progress, lessons/workouts.

---

## 6. Шестое бутылочное горлышко - replay всех strokes

В MVP нормально при входе в комнату получить все confirmed strokes и отрисовать их через Pixi.

Но при росте может появиться проблема: если рисунок большой, strokes много, replay станет долгим.

Тогда я бы добавил snapshots как оптимизацию, но не обязательно как картинку.

Например:

```text
snapshot до serverSeq = 5000
+
strokes после 5000
=
актуальное состояние canvas
```

Важно: основной источник правды всё равно остаётся stroke history.  
Картинка может быть нужна для preview или галереи, но не как основное состояние редактируемого canvas.

---

## 7. Седьмое бутылочное горлышко - reconnect storm

На мобильной сети пользователи могут массово терять соединение и переподключаться.

Если 10 000 клиентов одновременно сделают reconnect и каждый запросит все strokes заново, серверу будет тяжело.

Что бы я заложил заранее:

```text
lastServerSeq
room.resume
missed events
exponential backoff
rate limiting reconnect
fallback на full resync только если нужно
```

То есть клиент при reconnect не должен каждый раз загружать всё заново. Он должен сказать:

```json
{
  "type": "room.resume",
  "roomId": "room-1",
  "lastServerSeq": 503
}
```

А сервер должен дослать только события после `503`.

---

## 8. Восьмое бутылочное горлышко - клиентский рендер

При росте нагрузки проблемы могут быть не только на сервере. Слабые устройства тоже начнут страдать.

Если на canvas много strokes, remote cursors, interpolation и smoothing, Pixi-сцена может стать тяжёлой.

Что бы я заложил:

```text
не хранить всё в React state
не делать React rerender на каждый stroke
батчить изменения
чистить inactive objects
оптимизировать Pixi containers/layers
ограничивать детализацию старых strokes
```

То есть React остаётся для UI, а Pixi — для рендера. Это как раз помогает пережить рост нагрузки на клиенте.

---

# Что бы я заложил заранее

Заранее я бы заложил не “тяжёлую enterprise-архитектуру”, а правильные точки расширения:

```text
1. clientEventId для retry и deduplication
2. serverSeq для порядка событий и reconnect
3. batching stroke.points
4. throttling cursor.move
5. room-based architecture
6. возможность вынести room sync в Redis
7. async persistence
8. метрики по latency, reconnect, queue size, dropped events
9. replay через strokes, а snapshots — только как будущая оптимизация
```

---

# Что бы я пересмотрел при росте

При росте в 10 раз я бы пересмотрел:

```text
1. Один WebSocket Gateway → несколько gateway-инстансов
2. In-memory room state → Redis-backed room state
3. Сохранение каждого события → batch/chunk persistence
4. Full replay всех strokes → snapshot + incremental events
5. JSON messages → возможно MessagePack/Protobuf
6. Простые метрики → полноценный monitoring realtime latency
```

Но я бы не стал сразу тащить CRDT, Kafka, binary protocol и микросервисы. Для ArtWorkout это было бы преждевременно.
