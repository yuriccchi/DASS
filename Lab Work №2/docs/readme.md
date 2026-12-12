# Лабораторная работа №2. C4 model для проектирования архитектуры программной системы

| Поле | Значение |
|---|---|
| **Студент** | Рычкова Юлия Андреевна |
| **Группа** | РИС-23-3 |
| **Вариант** | "Автоматизация работы учебных ассистентов" |
| **Ссылка на ЛР №1** | [README ЛР №1](/Lab%20Work%20№1/docs/readme.md)|
| **Репозиторий** | https://github.com/yuriccchi/DASS |
| **Инструмент диаграмм** | C4-PlantUML |

**Тема:** Использование нотации C4 model для проектирования архитектуры программной системы.

**Цель:** Получить опыт использования графической нотации для фиксации архитектурных решений.

---

## Краткое описание системы

Веб-платформа для централизации и организации проверки студенческих работ учебными ассистентами. Более подробно в [ЛР №1](/Lab%20Work%20№1/docs/readme.md)|

**Ключевые NFR из ЛР №1, влияющие на архитектуру:** NFR-01, NFR-02 и NFR-04.

---

## Оглавление

1. [Диаграмма системного контекста](#1-диаграмма-системного-контекста)
2. [Диаграмма контейнеров](#2-диаграмма-контейнеров)
3. [Диаграмма компонентов](#3-диаграмма-компонентов)
4. [Компоненты второго контейнера](#4-компоненты-второго-контейнера)

---

## 1. Диаграмма системного контекста

Диаграмма показывает систему на уровне C4-L1. Включены только акторы из ЛР №1, которые имеют взаимодействие с системой (SH-01-SH-04), центральная проектируемая в контексте ВКР система и внешние сервисы, используемые для сбора результатов взаимного рецензирования и доставки уведомлений.

### Диаграмма

![System Context](./01-context.png)

### Описание элементов

| Элемент | Тип | Назначение |
|---|---|---|
| Администратор системы (SH-04) | Person | Управление учётными записями и ролями |
| Преподаватель (SH-01) | Person | Управление курсами, студентами и группами, заданиями и ассистентами |
| Ассистент-бригадир (SH-02) | Person | Управление таблицами, наборами критериев, проверка работ |
| Ассистент (SH-03) | Person | Согласование критериев, управление таблицами, проверка работ |
| Веб-платформа проверки студенческих работ | System | Централизация процесса проверок студенческих работ учебными ассистентами |

### Внешние интеграции

| Внешняя система | Протокол | Назначение |
|---|---|---|
| Google Forms / Яндекс Формы | HTTPS/API | Получение рецензий взаимной проверки от студентов |
| Email рассылка | SMTP | Отправление напоминаний о дедлайнах |

---

## 2. Диаграмма контейнеров

Архитектура системы включает 7 основных контейнеров, представленных отдельными единицами развёртывания: Web-клиент, Backend API, Realtime Service, Background Worker, Redis, PostgreSQL и MinIO. Web-клиент взаимодействует с Backend API по HTTPS/REST и с Realtime Service по WebSocket. Backend API реализует основную бизнес-логику и взаимодействует с базой данных, файловым хранилищем и очередью фоновых задач. Worker выполняет длительные асинхронные операции, получая задачи через Redis и используя PostgreSQL и MinIO для чтения и сохранения результатов. Realtime Service обеспечивает синхронизацию рабочих таблиц между ассистентами в реальном времени.

### Диаграмма

![Containers](./02-containers.png)

### Описание контейнеров

| Контейнер | Тип | Технология | Назначение | Какие FR покрывает |
|---|---|---|---|---|
| Web Client | Container: SPA | React + TypeScript + Tailwind | Пользовательский интерфейс для всех ролей | FR-01–FR-18, FR-20, FR-22 |
| Backend API | Container: API | Node.js / NestJS | Бизнес-логика, REST API | FR-01–FR-18, FR-20, FR-22 |
| Realtime Service | Container: Service | WebSocket Server / Node.js + Socket.IO | Асинхронные уведомления | FR-15 |
| Background Worker | Container: Worker | Python | Асинхронная обработка архивов, обезличивание работ | FR-19, FR-21 |
| Redis | Container: Queue | Redis | Очереди фоновых задач, отложенные задания и координация Worker-а | FR-19, FR-21, A-05 |
| Main Database | Container: Database | PostgreSQL | Хранение пользователей, учебных сущностей, критериев, оценок, статусов и флагов подозрения на списывание/ИИ | FR-01–FR-22 |
| File Storage | Container: Object Storage | MinIO | Хранение загруженных архивов работ, рецензий и эталонных работ | FR-19–FR-22 |

### Выбор архитектурного стиля — сравнение

Для системы выбран архитектурный подход модульного монолита с выделением специализированных сервисов. Основная бизнес-логика сосредоточена в Backend API, что упрощает разработку, сопровождение и обеспечение целостности данных по сравнению с полноценной микросервисной архитектурой. При этом Realtime Service выделен отдельно для независимой обработки WebSocket-соединений и выполнения требования NFR-01 по синхронизации рабочих таблиц. Полностью монолитная архитектура была отклонена из-за необходимости разделения интерактивной нагрузки и фоновой обработки, а микросервисная из-за избыточной сложности для текущего масштаба проекта.

---

## 3. Диаграмма компонентов (контейнер `Backend API`)

Для детализации выбран контейнер Backend API, поскольку в нём сосредоточена основная бизнес-логика системы: управление учебными данными, настройка критериев, проверка работ, выставление оценок и запуск взаимного рецензирования. Внутри контейнера показано 14 компонентов.

### Диаграмма

![Components API](./03-components-api.png)

### Описание компонентов

| Компонент | Роль | Технология | Покрываемые FR |
|---|---|---|---|
| Auth Form | Controller / API Layer | NestJS Controller | FR-01 |
| Academic Controller | Controller / API Layer | NestJS Controller | FR-02–FR-09 |
| Assessment Controller | Controller / API Layer | NestJS Controller | FR-10–FR-18 |
| Peer Review Controller | Controller / API Layer | NestJS Controller | FR-19–FR-22 |
| Auth Service | Application Service | TypeScript service | FR-01 |
| Academic Service | Application Service | TypeScript application service | FR-02–FR-09 |
| Criteria Workflow Service | Domain / Application Service | TypeScript domain/application service | FR-11–FR-14 |
| Grading Service | Domain / Application Service | TypeScript domain/application service | FR-10, FR-15–FR-18 |
| Peer Review Service | Application Service | TypeScript application service | FR-19–FR-22 |
| Repository Layer | Repository | TypeORM repositories | Хранение данных для FR-01–FR-22 |
| Job Publisher | Events / Message Publisher | BullMQ producer | FR-19–FR-22 |
| File Storage Adapter | Integration | S3 client | FR-19–FR-22 |
| Notification Adapter | Integration | SMTP Client | Нет FR, покрывает A-06 |
| Forms Adapter | Integration | HTTP API Client | Нет FR, покрывает A-07 |

---

## 4. Компоненты второго контейнера (контейнер `Background Worker`)

Для дополнительной детализации выбран контейнер Background Worker, поскольку он отвечает за асинхронные операции, которые составляют значительную часть процесса проверки работ. В контейнере выделено 8 компонентов.

### Диаграмма

![Components API](./03-components-worker.png)

### Описание компонентов

| Компонент | Роль | Технология | Покрываемые FR |
|---|---|---|---|
| Job Consumer | Message Consumer | Python / Redis Client | FR-19–FR-22 |
| Archive Processing Service | Application Service | Python | FR-19, FR-20, FR-22 |
| Anonymization Service | Domain Service | Python | FR-19 |
| Assignment Service | Domain Service | Python | FR-19 |
| Peer Review Import Service | Application Service | Python | FR-21, FR-22 |
| Object Storage Adapter | Integration | S3 client | FR-19-FR-22 |
| Forms Adapter | Integration | HTTP client | Нет FR, покрывает A-07 |
| Worker Repository | Repository | SQLAlchemy | FR-19–FR-22 |
