# Лабораторная работа №6  
## Тема: Использование шаблонов проектирования  
## Цель работы: Получить опыт применения шаблонов проектирования при написании кода программной системы.

---

## 1. Контекст проекта

Проект: система коммуникации между учебным офисом и студентами, включающая web-портал и Telegram-бот, которые работают через единый backend API и базу данных. Основные сценарии: поиск по базе знаний (FAQ), создание обращений, отслеживание статусов, обработка обращений сотрудниками, публикация ответов в виде статей FAQ, а также уведомления по каналу взаимодействия.

---

## 2. Ожидаемые результаты

В рамках работы применены типовые шаблоны проектирования GoF (Gang of Four) к проекту и продемонстрированы результаты в виде:
- конечного кода (фрагменты/модули проекта);
- UML-диаграмм (вставляются отдельно).

Требуемое покрытие:
- порождающие шаблоны — 3;
- структурные шаблоны — 4;
- поведенческие шаблоны — 5.

---

# 3. Порождающие шаблоны (3)

## 3.1. Singleton (Одиночка)

**Назначение:** обеспечить наличие единственного экземпляра объекта и глобальную точку доступа к нему.

**Применение в проекте:**  
В проекте целесообразно использовать одиночку для компонентов, которые должны быть едиными в рамках процесса приложения и при этом часто используются:
- клиент поискового сервиса (например, Meilisearch), чтобы не создавать подключение на каждый запрос;
- объект конфигурации/настроек приложения (чтение переменных окружения, параметры подключения к БД/поиску);
- логгер, если используется единая настройка форматирования и уровней логирования.

**Эффект:** сокращение накладных расходов на повторное создание клиентов и унификация доступа к инфраструктурным компонентам.

![GitHub Image](img/single.png)
```python
class MeiliClientSingleton:
    _instance = None

    def __new__(cls, host: str, api_key: str):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
            cls._instance.host = host
            cls._instance.api_key = api_key
            # cls._instance.client = meilisearch.Client(host, api_key)
        return cls._instance
```

---

## 3.2. Factory Method (Фабричный метод)

**Назначение:** определить интерфейс создания объектов, позволяя подклассам/фабрике выбирать конкретные реализации.

**Применение в проекте:**  
В системе присутствуют разные каналы взаимодействия и разные варианты выполнения одной операции. Фабричный метод применяется для выбора конкретной реализации без размножения условных операторов по проекту:
- создание уведомителя в зависимости от канала (`telegram`/`web`);
- создание “поставщика поиска” (поисковый сервис vs fallback-поиск по БД);
- создание обработчиков действий (например, обработка создания обращения vs обработка публикации FAQ).

**Эффект:** упрощение расширения системы (например, добавление нового канала уведомлений) и снижение связанности кода.

![GitHub Image](img/fact.png)
```python
from abc import ABC, abstractmethod

class Notifier(ABC):
    @abstractmethod
    def notify(self, user_id: str, message: str) -> None: ...

class TelegramNotifier(Notifier):
    def __init__(self, bot_client):
        self.bot_client = bot_client

    def notify(self, user_id: str, message: str) -> None:
        # await self.bot_client.send_message(chat_id=user_id, text=message)
        pass

class WebNotifier(Notifier):
    def notify(self, user_id: str, message: str) -> None:
        # web-notify: websocket/email later
        pass

class NotifierFactory:
    @staticmethod
    def create(channel: str, bot_client=None) -> Notifier:
        if channel == "telegram":
            return TelegramNotifier(bot_client)
        if channel in ("web", "site"):
            return WebNotifier()
        raise ValueError(f"Unsupported channel: {channel}")
```
---

## 3.3. Builder (Строитель)

**Назначение:** пошагово собирать сложный объект, отделяя процесс построения от представления.

**Применение в проекте:**  
Объекты “пользовательского представления” формируются из разных источников и часто имеют необязательные части. Builder удобен для сборки:
- карточки FAQ (заголовок/содержание/категория/теги/метаданные публикации);
- ответа по обращению (answer + comment + итоговый статус + время ответа) перед сохранением и возможной публикацией в FAQ;
- “ответа для клиента” в API, где требуется единый формат, но набор полей зависит от сценария.

**Эффект:** упрощение кода формирования сущностей, снижение риска ошибок при работе с большим числом параметров.

![GitHub Image](img/build.png)
```python
from dataclasses import dataclass
from typing import Optional, List

@dataclass
class FAQView:
    title: str
    body: str
    category: Optional[str] = None
    tags: List[str] = None
    source_links: List[str] = None

class FAQViewBuilder:
    def __init__(self):
        self._title = ""
        self._body = ""
        self._category = None
        self._tags: List[str] = []
        self._links: List[str] = []

    def title(self, value: str):
        self._title = value
        return self

    def body(self, value: str):
        self._body = value
        return self

    def category(self, value: str):
        self._category = value
        return self

    def add_tag(self, tag: str):
        self._tags.append(tag)
        return self

    def add_link(self, link: str):
        self._links.append(link)
        return self

    def build(self) -> FAQView:
        return FAQView(
            title=self._title,
            body=self._body,
            category=self._category,
            tags=list(self._tags),
            source_links=list(self._links),
        )
```

---

# 4. Структурные шаблоны (4)

## 4.1. Adapter (Адаптер)

**Назначение:** привести интерфейс одного класса к интерфейсу, который ожидают клиенты.

**Применение в проекте:**  
Поиск по FAQ может выполняться через внешний поисковый сервис либо через SQL-fallback. Чтобы бизнес-логика поиска не зависела от конкретной технологии, применяется Adapter:
- адаптер для клиента поискового сервиса (приведение результата к единому формату);
- адаптер для SQL-поиска (ILIKE/полнотекстовый индекс) в таком же интерфейсе.

**Эффект:** единый контракт `search(query)` для разных источников поиска и возможность безопасной замены поискового механизма без переписывания контроллеров/сервисов.

![GitHub Image](img/adapter.png)
```python
from abc import ABC, abstractmethod
from typing import List, Dict

class SearchProvider(ABC):
    @abstractmethod
    def search(self, q: str) -> List[Dict]: ...

class MeiliSearchAdapter(SearchProvider):
    def __init__(self, meili_client):
        self.meili_client = meili_client

    def search(self, q: str) -> List[Dict]:
        # return self.meili_client.index("faq").search(q)["hits"]
        return []

class PostgresSearchAdapter(SearchProvider):
    def __init__(self, db_session):
        self.db = db_session

    def search(self, q: str) -> List[Dict]:
        # пример fallback: SELECT ... WHERE title ILIKE %q% OR body ILIKE %q%
        return []
```

---

## 4.2. Facade (Фасад)

**Назначение:** предоставить унифицированный интерфейс к группе подсистем.

**Применение в проекте:**  
В backend присутствуют сервисы: поиск, работа с FAQ, обработка обращений, публикация знаний, события. Чтобы роутеры FastAPI не связывались напрямую с множеством компонентов, применяется фасад:
- единая точка входа для операций: `search_faq`, `create_incoming`, `update_status`, `publish_faq`, `list_incoming`.

**Эффект:** упрощение роутеров, снижение связанности, более прозрачная структура бизнес-операций.

![GitHub Image](img/facade.png)
```python
class SupportFacade:
    def __init__(self, search_service, incoming_service, faq_service):
        self.search_service = search_service
        self.incoming_service = incoming_service
        self.faq_service = faq_service

    def search_faq(self, q: str):
        return self.search_service.search(q)

    def create_incoming(self, payload: dict):
        return self.incoming_service.create(payload)

    def publish_faq(self, incoming_id: str):
        return self.faq_service.publish_from_incoming(incoming_id)
```

---

## 4.3. Decorator (Декоратор)

**Назначение:** динамически добавлять объектам новые обязанности без изменения исходного кода.

**Применение в проекте:**  
Декоратор используется для “сквозных” аспектов, которые нежелательно размазывать по бизнес-логике:
- логирование времени поиска и параметров запросов;
- сбор метрик и аудит админ-операций (изменение статусов, публикация FAQ);
- добавление повторных попыток/обработки исключений при вызовах внешнего сервиса поиска.

**Эффект:** бизнес-код остаётся чистым, а функциональность мониторинга и контроля подключается отдельным слоем.

![GitHub Image](img/deco.png)
```python
import time

class SearchService:
    def search(self, q: str):
        return []

class SearchServiceLoggingDecorator(SearchService):
    def __init__(self, wrapped: SearchService, logger):
        self.wrapped = wrapped
        self.logger = logger

    def search(self, q: str):
        t0 = time.time()
        res = self.wrapped.search(q)
        self.logger.info("faq_search q=%s took=%dms", q, int((time.time()-t0)*1000))
        return res
```

---

## 4.4. Proxy (Прокси)

**Назначение:** предоставить заместителя объекта, контролирующего доступ к нему (проверка прав, кэширование, ленивое создание).

**Применение в проекте:**  
Прокси удобно использовать в двух ключевых местах:
- защита админ-операций: проверка токена/прав перед доступом к эндпоинтам `/api/admin/*`;
- кэширование результатов поиска/частых запросов для снижения нагрузки на поиск и БД.

**Эффект:** централизованный контроль доступа и возможность оптимизации производительности без вмешательства в основную логику.

![GitHub Image](img/proxy.png)
```python
class AdminService:
    def list_incoming(self):
        raise NotImplementedError

class AdminServiceImpl(AdminService):
    def __init__(self, repo):
        self.repo = repo

    def list_incoming(self):
        return self.repo.list_incoming()

class AdminServiceAuthProxy(AdminService):
    def __init__(self, wrapped: AdminService, token_provider):
        self.wrapped = wrapped
        self.token_provider = token_provider

    def list_incoming(self):
        if not self.token_provider.is_admin():
            raise PermissionError("Unauthorized")
        return self.wrapped.list_incoming()
```

---

# 5. Поведенческие шаблоны (5)

## 5.1. Strategy (Стратегия)

**Назначение:** определять семейство алгоритмов, инкапсулировать каждый и делать их взаимозаменяемыми.

**Применение в проекте:**  
Для поиска FAQ и работы с обращениями могут существовать разные стратегии, выбираемые конфигурацией:
- поиск “Meili first → fallback в SQL”;
- поиск “только SQL” (если сервис поиска отключён);
- гибридная стратегия по правилам (например, короткие запросы — SQL, длинные — поисковый сервис).

**Эффект:** изменение поведения без переписывания контроллеров и без условий внутри бизнес-логики.

![GitHub Image](img/strategy.png) 
```python
from abc import ABC, abstractmethod

class SearchStrategy(ABC):
    @abstractmethod
    def execute(self, q: str): ...

class MeiliFirstStrategy(SearchStrategy):
    def __init__(self, meili_provider, pg_provider):
        self.meili = meili_provider
        self.pg = pg_provider

    def execute(self, q: str):
        hits = self.meili.search(q)
        return hits or self.pg.search(q)

class DBOnlyStrategy(SearchStrategy):
    def __init__(self, pg_provider):
        self.pg = pg_provider

    def execute(self, q: str):
        return self.pg.search(q)

class SearchContext:
    def __init__(self, strategy: SearchStrategy):
        self.strategy = strategy

    def search(self, q: str):
        return self.strategy.execute(q)
```

---

## 5.2. Observer (Наблюдатель)

**Назначение:** определить зависимость “один-ко-многим” между объектами, чтобы при изменении состояния одного объекта все зависимые автоматически уведомлялись.

**Применение в проекте:**  
Типовой триггер — изменение статуса обращения или публикация ответа:
- событие “status_changed” → уведомление студента в Telegram или отображение в web-канале;
- событие “faq_published” → запись в журнал событий и/или уведомление пользователя.

**Эффект:** обработка обращений не зависит от механизма уведомлений; добавление нового вида уведомлений делается подписчиком, а не переписыванием основной логики.

![GitHub Image](img/obs.png)
```python
from abc import ABC, abstractmethod
from typing import List, Dict

class EventListener(ABC):
    @abstractmethod
    def handle(self, event: Dict) -> None: ...

class StatusChangedListener(EventListener):
    def __init__(self, notifier_factory, bot_client=None):
        self.notifier_factory = notifier_factory
        self.bot_client = bot_client

    def handle(self, event: Dict) -> None:
        notifier = self.notifier_factory.create(event["channel"], self.bot_client)
        notifier.notify(event["user_id"], f"Your request status: {event['status']}")

class EventBus:
    def __init__(self):
        self._listeners: List[EventListener] = []

    def subscribe(self, listener: EventListener):
        self._listeners.append(listener)

    def publish(self, event: Dict):
        for l in self._listeners:
            l.handle(event)
```
---

## 5.3. Command (Команда)

**Назначение:** инкапсулировать запрос как объект, параметризуя клиентов и позволяя ставить команды в очередь, логировать и отменять.

**Применение в проекте:**  
Админ-действия удобно оформлять как команды:
- “изменить статус обращения”;
- “добавить комментарий/ответ”;
- “опубликовать ответ как FAQ”.

**Эффект:** унификация админ-операций, удобство тестирования и логирования, подготовка к расширению (например, очередь задач).

![GitHub Image](img/comm.png)
```python
from abc import ABC, abstractmethod

class Command(ABC):
    @abstractmethod
    def execute(self): ...

class UpdateStatusCommand(Command):
    def __init__(self, repo, incoming_id: str, status: str):
        self.repo = repo
        self.incoming_id = incoming_id
        self.status = status

    def execute(self):
        return self.repo.update_status(self.incoming_id, self.status)

class PublishFAQCommand(Command):
    def __init__(self, faq_service, incoming_id: str):
        self.faq_service = faq_service
        self.incoming_id = incoming_id

    def execute(self):
        return self.faq_service.publish_from_incoming(self.incoming_id)
```

---

## 5.4. Chain of Responsibility (Цепочка обязанностей)

**Назначение:** передавать запрос по цепочке обработчиков, пока один из них не обработает запрос.

**Применение в проекте:**  
Для обработки входящих обращений и админ-операций важна последовательная проверка и нормализация:
- проверка обязательных полей (`text`, `channel`);
- проверка допустимых значений канала (`web`, `telegram`);
- проверки ограничений (длина текста, правила статусов, наличие client_id).

**Эффект:** валидация становится расширяемой: можно добавлять/убирать шаги без переписывания одной большой функции.

![GitHub Image](img/chain.png)
```python
from abc import ABC, abstractmethod

class Handler(ABC):
    def __init__(self, next_handler=None):
        self.next = next_handler

    @abstractmethod
    def handle(self, payload: dict) -> dict: ...

class TextNotEmptyHandler(Handler):
    def handle(self, payload: dict) -> dict:
        if not payload.get("text") or not payload["text"].strip():
            raise ValueError("Empty text")
        return self.next.handle(payload) if self.next else payload

class ChannelHandler(Handler):
    def handle(self, payload: dict) -> dict:
        if payload.get("channel") not in ("site", "web", "telegram"):
            raise ValueError("Invalid channel")
        return self.next.handle(payload) if self.next else payload
```

---

## 5.5. Template Method (Шаблонный метод)

**Назначение:** определить “скелет” алгоритма в базовом классе, позволяя подклассам переопределять отдельные шаги без изменения структуры алгоритма.

**Применение в проекте:**  
В API-операциях часто повторяется структура:
- validate → execute → present.  
Шаблонный метод позволяет стандартизировать use-case:
- создание обращения;
- изменение статуса;
- публикация FAQ.

**Эффект:** единообразие обработки запросов и снижение дублирования кода в обработчиках API.

![GitHub Image](img/temp.png)
```python
from abc import ABC, abstractmethod

class ApiUseCase(ABC):
    def run(self, payload: dict):
        self.validate(payload)
        result = self.execute(payload)
        return self.present(result)

    def validate(self, payload: dict):
        return

    @abstractmethod
    def execute(self, payload: dict):
        ...

    def present(self, result):
        return result

class CreateIncomingUseCase(ApiUseCase):
    def __init__(self, incoming_service):
        self.incoming_service = incoming_service

    def validate(self, payload: dict):
        if "text" not in payload:
            raise ValueError("text required")

    def execute(self, payload: dict):
        return self.incoming_service.create(payload)
```

---

## 6. Вывод

В рамках лабораторной работы №6 продемонстрировано применение шаблонов GoF к проекту системы коммуникации учебного офиса и студентов. Выбранные шаблоны привязаны к конкретным сценариям проекта: поиск по FAQ, обработка обращений и статусов, админ-операции и уведомления. Использование шаблонов повышает расширяемость (добавление каналов и стратегий), снижает связанность (фасад, адаптер), упрощает сопровождение (цепочка обязанностей, шаблонный метод), а также обеспечивает контролируемый доступ к админ-функциям (прокси).
