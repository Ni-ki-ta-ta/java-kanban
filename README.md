# Java Kanban

Менеджер задач на Java с поддержкой эпиков и подзадач, историей просмотров, планированием по времени, сохранением данных в файл и HTTP API.

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Gson](https://img.shields.io/badge/Gson-2.9.0-4285F4?logo=google&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit-5.14.0-25A162?logo=junit5&logoColor=white)

Учебный проект курса «Java-разработчик» Яндекс Практикума.

## Содержание

- [О проекте](#о-проекте)
- [Возможности](#возможности)
- [Быстрый старт](#быстрый-старт)
- [Использование из кода](#использование-из-кода)
- [Архитектура](#архитектура)
- [Правила предметной области](#правила-предметной-области)
- [Формат файла сохранения](#формат-файла-сохранения)
- [HTTP API](#http-api)
- [Тестирование](#тестирование)
- [Известные ограничения](#известные-ограничения)
- [Планы развития](#планы-развития)

## О проекте

**Java Kanban** — приложение для управления задачами. Оно позволяет создавать, редактировать и удалять задачи, отслеживать их статусы, планировать выполнение и просматривать историю обращений.

Поддерживаются три типа объектов:

| Тип | Описание |
|---|---|
| `Task` | Самостоятельная задача |
| `Epic` | Большая задача, объединяющая несколько подзадач. Статус и временные параметры рассчитываются автоматически |
| `Subtask` | Подзадача, принадлежащая одному эпику |

Менеджером можно пользоваться как библиотекой из Java-кода, через консольную демонстрацию (`Main`) или по HTTP.

## Возможности

- **Управление задачами:** создание, обновление, получение по идентификатору и списком, удаление одной или всех задач.
- **Автоматический статус эпика:** рассчитывается на основании статусов его подзадач.
- **История просмотров:** двусвязный список и `HashMap` обеспечивают добавление и удаление элементов за O(1). Повторные просмотры не создают дубликатов.
- **Планирование по времени:** задачи имеют время начала и продолжительность. Пересекающиеся задачи не принимаются.
- **Приоритизация:** задачи и подзадачи сортируются по времени начала.
- **Сохранение в CSV:** `FileBackedTaskManager` сохраняет состояние после изменений и восстанавливает его из файла.
- **HTTP API:** встроенный `com.sun.net.httpserver.HttpServer` и обмен данными в JSON.
- **Тестирование:** JUnit 5 для моделей, менеджеров, истории и HTTP-сервера.

## Быстрый старт

### Требования

- JDK 21.
- Gson 2.9.0 — для работы приложения.
- JUnit 5.14.0 — для запуска тестов.

Maven и Gradle не используются. Библиотеки необходимо разместить в каталоге `lib/` самостоятельно. JAR-файлы не хранятся в репозитории.

### 1. Клонирование

```bash
git clone https://github.com/Ni-ki-ta-ta/java-kanban.git
cd java-kanban
```

### 2. Подключение Gson

**Linux / macOS:**

```bash
mkdir -p lib
curl -L -o lib/gson-2.9.0.jar \
  https://repo1.maven.org/maven2/com/google/code/gson/gson/2.9.0/gson-2.9.0.jar
```

**Windows (PowerShell):**

```powershell
mkdir lib
Invoke-WebRequest -OutFile lib/gson-2.9.0.jar `
  https://repo1.maven.org/maven2/com/google/code/gson/gson/2.9.0/gson-2.9.0.jar
```

### 3. Компиляция

**Linux / macOS:**

```bash
mkdir -p out/production
javac -encoding UTF-8 -cp lib/gson-2.9.0.jar \
  -d out/production $(find src -name "*.java")
```

**Windows (PowerShell):**

```powershell
mkdir out/production
javac -encoding UTF-8 -cp lib/gson-2.9.0.jar `
  -d out/production (Get-ChildItem -Path src -Recurse -Filter *.java).FullName
```

### 4. Запуск

В проекте доступны две точки входа:

| Компонент | Класс |
|---|---|
| HTTP-сервер на порту `8080` | `ru.practicum.http.HttpTaskServer` |
| Консольная демонстрация | `ru.practicum.Main` |

**Linux / macOS — HTTP-сервер:**

```bash
java -Dfile.encoding=UTF-8 \
  -cp "out/production:lib/gson-2.9.0.jar" \
  ru.practicum.http.HttpTaskServer
```

**Windows — HTTP-сервер:**

```powershell
java -Dfile.encoding=UTF-8 `
  -cp "out/production;lib/gson-2.9.0.jar" `
  ru.practicum.http.HttpTaskServer
```

Для запуска консольной демонстрации замените `ru.practicum.http.HttpTaskServer` на `ru.practicum.Main`.

Демонстрация создаёт файл `tasks.csv` в текущей рабочей директории.

Проект также можно открыть в IntelliJ IDEA: необходимо подключить Gson к модулю и настроить JUnit для тестов.

> HTTP-сервер по умолчанию использует `InMemoryTaskManager`. После остановки сервера данные теряются.

## Использование из кода

Создание эпика и подзадачи:

```java
TaskManager manager = Managers.getDefault();

Epic epic = manager.createEpic(
    new Epic("Переезд", "Организовать переезд")
);

Subtask boxes = new Subtask(
    "Собрать коробки",
    "Книги и посуда",
    epic.getId()
);

boxes.setDuration(Duration.ofMinutes(60));
boxes.setStartTime(LocalDateTime.of(2026, 11, 4, 12, 0));

manager.createSubtask(boxes);

manager.getEpicById(epic.getId()); // Просмотр попадёт в историю
manager.getPrioritizedTasks();     // Список по времени начала
```

Для сохранения состояния в файл и восстановления после перезапуска используется `FileBackedTaskManager`:

```java
File file = new File("tasks.csv");

TaskManager manager = new FileBackedTaskManager(file);

// Изменения автоматически записываются в файл

TaskManager restored = FileBackedTaskManager.loadFromFile(file);
```

При пересечении по времени методы `createTask`, `updateTask`, `createSubtask` и `updateSubtask` выбрасывают `IllegalArgumentException`.

## Архитектура

Приложение разделено на три основных слоя:

- **model** — модели задач, типы и статусы.
- **manager** — бизнес-логика: управление задачами, проверка пересечений, история просмотров и сохранение.
- **http** — обработчики HTTP-запросов и сериализация JSON.

### Основные компоненты

```mermaid
classDiagram
    class TaskManager {
        <<interface>>
    }
    class HistoryManager {
        <<interface>>
    }
    class InMemoryTaskManager
    class FileBackedTaskManager
    class InMemoryHistoryManager
    class Managers
    class Task
    class Epic
    class Subtask

    TaskManager <|.. InMemoryTaskManager
    InMemoryTaskManager <|-- FileBackedTaskManager
    HistoryManager <|.. InMemoryHistoryManager
    InMemoryTaskManager --> HistoryManager
    Managers ..> TaskManager : создаёт
    Managers ..> HistoryManager : создаёт
    Task <|-- Epic
    Task <|-- Subtask
    Epic "1" o-- "*" Subtask : subtaskIds
```

- `TaskManager` определяет операции над задачами.
- `InMemoryTaskManager` хранит данные в памяти.
- `FileBackedTaskManager` наследует `InMemoryTaskManager` и сохраняет состояние в файл после изменений.
- `Managers` выступает фабрикой для создания менеджеров.
- `HistoryManager` выделяет работу с историей просмотров в отдельный интерфейс.

### HTTP-слой

```mermaid
flowchart LR
    C["Клиент"] --> S["HttpTaskServer<br/>Порт 8080"]
    S --> T["/tasks<br/>TasksHandler"]
    S --> E["/epics<br/>EpicsHandler"]
    S --> ST["/subtasks<br/>SubtasksHandler"]
    S --> H["/history<br/>HistoryHandler"]
    S --> P["/prioritized<br/>PrioritizedHandler"]
    T & E & ST & H & P --> M["TaskManager"]
```

Обработчики наследуют `BaseHttpHandler`, который содержит общие методы отправки ответов и HTTP-коды.

Для JSON используется Gson. Типы `Duration` и `LocalDateTime` обрабатываются с помощью адаптеров `DurationAdapter` и `LocalDateTimeAdapter`.

### Структура проекта

```text
java-kanban/
├── .github/
│   └── workflows/
│       └── api-tests.yml              # GitHub Actions
├── src/ru/practicum/
│   ├── Main.java                      # Консольная демонстрация
│   ├── http/
│   │   ├── adapters/
│   │   │   ├── DurationAdapter.java
│   │   │   └── LocalDateTimeAdapter.java
│   │   ├── BaseHttpHandler.java
│   │   ├── HttpTaskServer.java
│   │   ├── TasksHandler.java
│   │   ├── EpicsHandler.java
│   │   ├── SubtasksHandler.java
│   │   ├── HistoryHandler.java
│   │   └── PrioritizedHandler.java
│   ├── manager/
│   │   ├── TaskManager.java
│   │   ├── InMemoryTaskManager.java
│   │   ├── FileBackedTaskManager.java
│   │   ├── HistoryManager.java
│   │   ├── InMemoryHistoryManager.java
│   │   ├── Managers.java
│   │   └── ManagerSaveException.java
│   └── model/
│       ├── Task.java
│       ├── Epic.java
│       ├── Subtask.java
│       ├── TaskStatus.java
│       └── TaskType.java
└── test/ru/practicum/                 # Модульные и HTTP-тесты
```

## Правила предметной области

### Статус эпика

Статус эпика рассчитывается автоматически на основании статусов его подзадач.

| Состояние подзадач | Статус эпика |
|---|---|
| Подзадач нет или все имеют статус `NEW` | `NEW` |
| Все подзадачи имеют статус `DONE` | `DONE` |
| Во всех остальных случаях | `IN_PROGRESS` |

### Время и пересечения

- Время окончания задачи рассчитывается как время начала плюс продолжительность.
- Начало эпика определяется самым ранним началом его подзадач.
- Окончание эпика определяется самым поздним окончанием подзадач.
- Продолжительность эпика равна сумме продолжительностей его подзадач.
- Задачи пересекаются, если временные интервалы имеют общую часть.
- Если одна задача заканчивается ровно в момент начала другой, пересечения нет.
- Задачи без времени начала не участвуют в проверке пересечений.
- `getPrioritizedTasks()` возвращает задачи и подзадачи с указанным временем начала. Эпики в список не входят.

### История просмотров

- Порядок элементов соответствует времени последнего просмотра.
- Повторный просмотр переносит задачу в конец истории.
- Размер истории не ограничен.
- При удалении задачи она удаляется и из истории.
- При удалении эпика удаляются также его подзадачи и соответствующие записи истории.

## Формат файла сохранения

`FileBackedTaskManager` использует CSV-файл.

Первая строка содержит заголовок. Далее записываются задачи, эпики и подзадачи. После пустой строки сохраняются идентификаторы элементов истории просмотров.

Пример формата:

```csv
id,type,name,status,description,duration,startTime,epic
2,EPIC,Переезд,NEW,Организовать переезд,60,2026-11-04T12:00,
1,TASK,Купить молоко,NEW,В магазине у дома,30,2026-11-04T10:00,
3,SUBTASK,Собрать коробки,NEW,Книги и посуда,60,2026-11-04T12:00,2

1,2,3
```

- `duration` хранится в минутах.
- `startTime` использует формат ISO-8601.
- Для подзадачи в последнем столбце хранится идентификатор эпика.
- При загрузке восстанавливаются задачи, связи эпиков с подзадачами, история и счётчик идентификаторов.

## HTTP API

HTTP-сервер по умолчанию слушает порт `8080`. Данные передаются в формате JSON.

### Эндпоинты

| Метод | Endpoint | Описание |
|---|---|---|
| GET | `/tasks` | Получить все задачи |
| GET | `/tasks/{id}` | Получить задачу по идентификатору |
| POST | `/tasks` | Создать или обновить задачу |
| DELETE | `/tasks/{id}` | Удалить задачу |
| GET | `/epics` | Получить все эпики |
| GET | `/epics/{id}` | Получить эпик |
| GET | `/epics/{id}/subtasks` | Получить подзадачи эпика |
| POST | `/epics` | Создать или обновить эпик |
| DELETE | `/epics/{id}` | Удалить эпик вместе с подзадачами |
| GET | `/subtasks` | Получить все подзадачи |
| GET | `/subtasks/{id}` | Получить подзадачу |
| POST | `/subtasks` | Создать или обновить подзадачу |
| DELETE | `/subtasks/{id}` | Удалить подзадачу |
| GET | `/history` | Получить историю просмотров |
| GET | `/prioritized` | Получить задачи в порядке времени начала |

### Создание и обновление

`POST` создаёт объект, если `id` равен `0`, и пытается обновить существующий объект, если передан ненулевой `id`.

Тип объекта (`type`) устанавливается сервером самостоятельно.

При обновлении эпика изменяются только название и описание. Его статус и временные параметры рассчитываются по подзадачам.

### Коды ответов

| Код | Значение |
|---|---|
| `200` | Успешный GET или DELETE |
| `201` | POST обработан |
| `404` | Запрашиваемый объект не найден |
| `405` | HTTP-метод не поддерживается |
| `406` | Ошибка, перехваченная как `IllegalArgumentException`; в частности, конфликт времени |
| `500` | Другая ошибка обработки запроса |

**Особенность текущей реализации:** код `406` используется не только для пересечений по времени. Например, некорректный числовой идентификатор также может привести к этому ответу. Некоторые операции с несуществующими идентификаторами не возвращают `404`: поведение зависит от конкретного метода менеджера.

### Формат данных

| Поле | Тип | Описание |
|---|---|---|
| `id` | число | Идентификатор. При создании равен `0` или не указывается |
| `name` | строка | Название |
| `description` | строка | Описание |
| `status` | строка | `NEW`, `IN_PROGRESS` или `DONE` |
| `duration` | число | Продолжительность в минутах |
| `startTime` | строка | Время начала в формате ISO-8601 |
| `epicId` | число | Идентификатор эпика для подзадачи |

В ответе эпик дополнительно содержит `subtaskIds` и `endTime`.

### Примеры запросов

Создание задачи:

```bash
curl -X POST http://localhost:8080/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Реализация HTTP API",
    "description": "Разработка API для менеджера задач",
    "status": "NEW",
    "duration": 60,
    "startTime": "2026-11-04T10:00:00"
  }'
```

Создание эпика:

```bash
curl -X POST http://localhost:8080/epics \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Переезд",
    "description": "Организовать переезд"
  }'
```

Создание подзадачи:

```bash
curl -X POST http://localhost:8080/subtasks \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Собрать коробки",
    "description": "Книги и посуда",
    "status": "NEW",
    "duration": 60,
    "startTime": "2026-11-04T12:00:00",
    "epicId": 2
  }'
```

Получение приоритизированного списка и истории:

```bash
curl http://localhost:8080/prioritized
curl http://localhost:8080/history
```

## Тестирование

Тесты находятся в каталоге `test/` и написаны на JUnit Jupiter 5.14.0.

| Тестовый класс | Что проверяет |
|---|---|
| `TaskManagerTest<T>` | Общие сценарии для реализаций `TaskManager`: создание, поиск, статусы эпиков, приоритизация и пересечения |
| `InMemoryTaskManagerTest` | Операции с задачами, равенство по `id`, связи эпиков и подзадач, историю |
| `FileBackedTaskManagerTest` | Сохранение и загрузку, восстановление связей, времени, истории и счётчика идентификаторов |
| `InMemoryHistoryManagerTest` | Порядок истории, отсутствие дубликатов, перенос в конец и удаление |
| `HttpTaskServerTest` | HTTP-операции с задачами, эпиками и подзадачами, историю, приоритеты и удаление |
| `TaskTest` | Равенство моделей, сохранение полей и типы задач |

### Запуск из IntelliJ IDEA

1. Подключите библиотеки JUnit к модулю.
2. Убедитесь, что каталог `test` отмечен как Test Sources Root.
3. Запустите тесты через **Run All Tests**.

### Запуск из командной строки

Для упрощённого запуска можно использовать JUnit Platform Console Standalone версии `1.14.0`.

Скачайте файл `junit-platform-console-standalone-1.14.0.jar` в каталог `lib/`:

[JUnit Platform Console Standalone 1.14.0 — Maven Central](https://repo1.maven.org/maven2/org/junit/platform/junit-platform-console-standalone/1.14.0/)

**Linux / macOS:**

```bash
mkdir -p out/test

javac -encoding UTF-8 \
  -cp "out/production:lib/*" \
  -d out/test $(find test -name "*.java")

java -jar lib/junit-platform-console-standalone-1.14.0.jar execute \
  --class-path "out/production:out/test:lib/gson-2.9.0.jar" \
  --scan-class-path
```

**Windows (PowerShell):**

```powershell
mkdir out/test

javac -encoding UTF-8 `
  -cp "out/production;lib/*" `
  -d out/test (Get-ChildItem -Path test -Recurse -Filter *.java).FullName

java -jar lib/junit-platform-console-standalone-1.14.0.jar execute `
  --class-path "out/production;out/test;lib/gson-2.9.0.jar" `
  --scan-class-path
```

> `HttpTaskServerTest` запускает HTTP-сервер на порту `8080`. Перед тестированием остановите вручную запущенный экземпляр `HttpTaskServer`.

Проверка pull request выполняется автоматически через GitHub Actions (`.github/workflows/api-tests.yml`).

## Известные ограничения

- В CSV не поддерживаются запятые и переводы строк в названиях и описаниях задач.
- HTTP-сервер использует `InMemoryTaskManager`, поэтому данные не сохраняются после перезапуска.
- Порт `8080` задан непосредственно в коде.
- Некорректный числовой идентификатор в URL может приводить к ответу `406`, поскольку `NumberFormatException` обрабатывается как `IllegalArgumentException`.
- При обновлении объекта с несуществующим идентификатором сервер может вернуть `201`, даже если объект фактически не был сохранён.
- Удаление несуществующего объекта может завершиться ответом `200`.
- Некорректный JSON или другие необработанные ошибки могут приводить к ответу `500`.
- При передаче явного `null` для некоторых полей адаптеры подставляют значения: `startTime` может заменяться текущим временем, а `duration` — нулём.

## Планы развития

- [ ] Перейти на Maven или Gradle для управления зависимостями и сборкой.
- [ ] Добавить полноценную валидацию HTTP-запросов и корректную обработку ошибок.
- [ ] Добавить экранирование спецсимволов в CSV.
- [ ] Поддержать запуск HTTP-сервера с `FileBackedTaskManager`.
- [ ] Добавить настройку порта сервера.
