# Архитектура сервиса Trip Builder

## Общая архитектура

Trip Builder построен на микросервисной архитектуре, где каждый сервис отвечает за свою предметную область и может масштабироваться независимо.

```mermaid
graph TB
    Client[Web Client]
    
    subgraph Gateway Layer
        API[API Gateway]
    end
    
    subgraph Services
        Auth[Auth Service]
        User[User Service]
        Route[Route Service]
        Event[Event Service]
        Task[Task Service]
        Chat[Chat Service]
        Media[Media Service]
        Notif[Notification Service]
        Search[Search Service]
    end
    
    subgraph Storage
        PG[(PostgreSQL)]
        Redis[(Redis)]
        MinIO[(MinIO)]
    end
    
    subgraph Message Queue
        Kafka[Apache Kafka]
    end
    
    Client --> API
    API --> Auth
    API --> User
    API --> Route
    API --> Event
    API --> Task
    API --> Chat
    API --> Media
    API --> Notif
    API --> Search
    
    Auth --> PG
    User --> PG
    Route --> PG
    Event --> PG
    Task --> PG
    Chat --> PG
    Media --> PG
    Notif --> PG
    
    Auth --> Redis
    Event --> Redis
    Chat --> Redis
    
    Media --> MinIO
    
    Auth -.-> Kafka
    User -.-> Kafka
    Route -.-> Kafka
    Event -.-> Kafka
    Task -.-> Kafka
    Media -.-> Kafka
    Notif -.-> Kafka
```

---

## Коммуникация между сервисами

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Auth
    participant User
    participant Kafka
    participant Notif
    
    Client->>Gateway: POST /auth/register
    Gateway->>Auth: register
    Auth->>PG: create user
    Auth->>Kafka: user.created event
    Auth-->>Gateway: user created
    Gateway-->>Client: 201 Created
    
    Kafka->>User: user.created
    User->>PG: create profile
    Kafka->>Notif: user.created
    Notif->>Notif: send welcome email
```

---

## Событийная модель (Kafka)

```mermaid
graph LR
    subgraph Producers
        A[Auth Service]
        R[Route Service]
        E[Event Service]
        T[Task Service]
        M[Media Service]
    end
    
    subgraph Kafka Topics
        T1[user.created]
        T2[user.updated]
        T3[route.created]
        T4[event.created]
        T5[event.completed]
        T6[task.completed]
        T7[media.uploaded]
        T8[waypoint.visited]
        T9[participant.joined]
    end
    
    subgraph Consumers
        U[User Service]
        N[Notification Service]
        C[Chat Service]
        S[Search Service]
    end
    
    A --> T1
    A --> T2
    R --> T3
    E --> T4
    E --> T5
    E --> T8
    E --> T9
    T --> T6
    M --> T7
    
    T1 --> U
    T1 --> N
    T2 --> S
    T3 --> S
    T3 --> U
    T4 --> T
    T4 --> N
    T5 --> U
    T6 --> C
    T6 --> N
    T7 --> C
    T7 --> U
    T8 --> C
    T9 --> C
    T9 --> N
```

---

## API Gateway маршрутизация

```mermaid
flowchart TD
    Request[HTTP Request]
    Gateway{API Gateway}
    
    Request --> Gateway
    
    Gateway -->|/api/v1/auth/*| Auth[Auth Service]
    Gateway -->|/api/v1/users/*| User[User Service]
    Gateway -->|/api/v1/routes/*| Route[Route Service]
    Gateway -->|/api/v1/events/*| Event[Event Service]
    Gateway -->|/api/v1/tasks/*| Task[Task Service]
    Gateway -->|/api/v1/chat/*| Chat[Chat Service]
    Gateway -->|/api/v1/media/*| Media[Media Service]
    Gateway -->|/api/v1/search/*| Search[Search Service]
    Gateway -->|/api/v1/notifications/*| Notif[Notification Service]
    
    Gateway -->|/api/v1/chat/ws/*| ChatWS[Chat Service WebSocket]
```

---

## Структура базы данных (схемы PostgreSQL)

```mermaid
erDiagram
    tpb_auth {
        uuid id PK
        string email
        string password_hash
        boolean is_verified
    }
    
    tpb_user {
        uuid user_id PK
        string first_name
        string last_name
        string avatar_url
        text bio
    }
    
    tpb_route {
        uuid id PK
        uuid user_id FK
        string title
        boolean is_public
    }
    
    tpb_event {
        uuid id PK
        uuid route_id FK
        uuid owner_id FK
        date start_date
        string status
    }
    
    tpb_event ||--o{ tpb_user : participants
    tpb_user ||--o{ tpb_route : creates
    tpb_route ||--o{ tpb_event : has
```

---

## WebSocket и горизонтальное масштабирование чата

```mermaid
graph TB
    subgraph Users
        U1[User 1]
        U2[User 2]
        U3[User 3]
    end
    
    subgraph Gateway
        GW1[Gateway Instance 1]
        GW2[Gateway Instance 2]
    end
    
    subgraph Chat Service
        C1[Chat Instance 1]
        C2[Chat Instance 2]
    end
    
    subgraph Redis
        PubSub[Redis Pub/Sub]
    end
    
    U1 --> GW1
    U2 --> GW2
    U3 --> GW2
    
    GW1 --> C1
    GW2 --> C2
    
    C1 <--> PubSub
    C2 <--> PubSub
```

---

## CI/CD Pipeline

```mermaid
flowchart LR
    Commit[Git Commit]
    PR[Pull Request]
    Merge[Merge to develop/release]
    
    Commit --> PR
    PR -->|review| Merge
    
    Merge --> Build[Docker Build]
    Build --> Push[Push to GHCR]
    Push --> Deploy[Deploy to Server]
    
    Deploy --> Pull[Pull images]
    Pull --> Down[Stop old containers]
    Down --> Up[Start new containers]
    Up --> Nginx[Update Nginx config]
    Nginx --> Reload[Reload Nginx]
```

---

## Компоненты системы

### API Gateway

Единая точка входа для всех клиентских запросов. Выполняет:
- маршрутизацию запросов к соответствующим сервисам;
- проверку JWT токенов;
- ограничение частоты запросов (rate limiting);
- проксирование WebSocket соединений.

### Auth Service

Отвечает за аутентификацию и авторизацию пользователей:
- регистрация и вход;
- генерация и валидация JWT токенов;
- хранение refresh токенов;
- подтверждение email;
- сброс пароля.

### User Service

Управляет профилями пользователей и социальными функциями:
- профили пользователей (имя, аватар, контакты);
- статистика активности;
- достижения;
- подписки (follow/followers).

### Route Service

Управляет маршрутами (шаблонами путешествий):
- создание и редактирование маршрутов;
- управление точками маршрута;
- управление трансферами (перемещениями между точками);
- лайки маршрутов;
- теги маршрутов.

### Event Service

Управляет поездками:
- создание поездок на основе маршрутов;
- управление участниками (приглашения, заявки, принятие/отклонение);
- управление точками поездки (фактические даты, отметки о посещении);
- управление комментариями к точкам;
- управление медиафайлами поездки;
- автоматическое обновление статусов поездок.

### Task Service

Управляет задачами в рамках поездок:
- создание, редактирование, удаление задач;
- назначение ответственных;
- комментарии к задачам;
- подтверждение задач организатором.

### Chat Service

Обеспечивает общение участников поездки:
- отправка и получение сообщений в реальном времени (WebSocket);
- системные сообщения о событиях в поездке;
- история сообщений;
- отметки о прочтении.

### Media Service

Управляет загрузкой и хранением файлов:
- загрузка изображений;
- генерация превью (thumbnail, medium);
- хранение файлов в MinIO.

### Notification Service

Отвечает за уведомления пользователей:
- email уведомления;
- in-app уведомления;
- ограничение количества писем на пользователя в день.

---

## Хранение данных

### PostgreSQL

Основное хранилище данных. Для каждого сервиса выделена отдельная схема:
- tpb_auth - пользователи и refresh токены
- tpb_user - профили, статистика, достижения, подписки
- tpb_route - маршруты, точки, трансферы, теги, лайки
- tpb_event - поездки, участники, точки поездки, комментарии, медиа
- tpb_task - задачи, комментарии к задачам
- tpb_chat - сообщения, отметки о прочтении
- tpb_media - метаданные медиафайлов
- tpb_notification - уведомления, устройства, шаблоны писем

### Redis

Используется для:
- rate limiting;
- хранения временных ссылок-приглашений;
- pub/sub для WebSocket.

### MinIO

Объектное хранилище для:
- аватарок пользователей;
- изображений маршрутов;
- фотографий поездок.

---

## Масштабируемость

- Каждый сервис может быть запущен в нескольких экземплярах.
- API Gateway распределяет нагрузку между экземплярами.
- WebSocket чат использует Redis Pub/Sub, что позволяет горизонтально масштабировать Chat Service.
- Kafka обеспечивает надёжную доставку событий между сервисами.
