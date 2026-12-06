# pytestgen

**English:** [Use the GitHub Action in your repository](docs/action/README.md) · [Example PR report](https://github.com/ark2016/pytestgen-action-demo/pull/1#issuecomment-6915585513).

LLM-assisted генератор pytest-тестов для Python-модулей. Гибридный подход: статический анализ
(`ast`), concolic-lite поиск входов для каждой ветки (AST path conditions + Z3), запись
фактического поведения в изолированном подпроцессе и маленькая локальная LLM (Qwen2.5-Coder
1.5B/3B на CPU) для того, что символьный анализ не берёт: входы для нерешённых веток, ревью
ожидаемых значений по docstring и свободные тесты для методов классов. Падающие тесты чинятся по
traceback, а результат оформляется отчётом о приросте покрытия.

- [Что делает](#что-делает)
- [Метрики качества](#метрики-качества)
- [Быстрый старт](#быстрый-старт)
- [Демо одной командой (Docker Compose)](#демо-одной-командой-docker-compose)
- [Пошаговая проверка](#пошаговая-проверка)
- [CLI](#cli)
- [Архитектура](#архитектура)
- [Ключевые решения](#ключевые-решения)
- [Тестирование и качество](#тестирование-и-качество)
- [GitHub Action для pull request](#github-action-для-pull-request)
- [Известные ограничения](#известные-ограничения)
- [Структура проекта](#структура-проекта)

## Что делает

Постановка задачи: CLI, который по Python-модулю

1. разбирает модуль (`ast`, плюс `inspect` в изолированном процессе для проверки импорта и
   сигнатур): функции, методы, аннотации, docstring, ветвления;
2. строит тесты pytest: входы для каждой ветки ищет Z3, ожидаемые значения записывает из реального
   выполнения, LLM заполняет слоты и пишет свободные тесты;
3. запускает сгенерированные тесты в изолированном подпроцессе pytest с таймаутом и измерением
   покрытия;
4. чинит падающие тесты по traceback (repair loop), а то, что починить не удалось, выносит в отчёт;
5. выдаёт отчёт о приросте покрытия (строки и ветки, по функциям и по источникам тестов) в консоль,
   markdown и JSON и записывает файл с тестами;
6. умеет работать как GitHub Action: на pull request с меткой `gen-tests` генерирует тесты для
   изменённых файлов и оставляет один комментарий с отчётом
   (см. [ниже](#github-action-для-pull-request)).

LLM подключается только по OpenAI-совместимому HTTP API (llama.cpp server, Ollama, vLLM, облачные
провайдеры). Адрес и модель берутся из переменных окружения и в коде не зашиты. Реальная модель
используется только в тестах с маркером `slow`; обычный CI всегда работает с моком.

Пример на демо-проекте [`examples/`](examples/README.md): модуль `shop/pricing.py` с тремя
существующими тестами покрыт на 37.5% строк. Только Z3 и граничные значения, без модели, поднимают
покрытие строк до 95.8%, ветвей - с 26.5% до 94.1%. С моделью Qwen2.5-Coder-1.5B демо одной
командой (`docker compose run --rm --build pytestgen`) на GitHub runner дало 100% строк и ветвей:
44 теста, 6 запросов к модели, около 2 минут вместе со сборкой образа. В `free_shipping`
специально спрятан баг (`> 100` вместо `>= 100` из docstring). Оракул-ревью может его подсветить,
но обнаружение не гарантировано.

## Метрики качества

Все замеры - на Qwen2.5-Coder-1.5B-Instruct (Q4_K_M) через llama.cpp на CPU GitHub runner, кэш
ответов выключен. Подробности, исходные JSON и ограничения каждого замера:
[docs/evaluation](docs/evaluation/README.md).

| Набор данных | Метрика | Результат |
| --- | --- | --- |
| [python-slugify 8.0.4](docs/evaluation/README.md#3-настоящая-библиотека-python-slugify), 82 upstream-теста | Покрытие upstream + сгенерированные | строки 92,39% → 93,48%, ветви 92% → 94% (+13 тестов, все проходят) |
| python-slugify, без upstream-тестов | Покрытие только сгенерированными | 18 тестов: 78,26% строк, 68% ветвей |
| [MBPP](docs/evaluation/README.md#4-ранее-выполненная-оценка-на-100-задачах-mbpp), 100 задач | Mutation score | 104 из 174 мутантов убито (59,8%) |
| MBPP | Сохранённые тесты проходят эталон | 352 из 353 (99,7%) |
| MBPP | Задачи хотя бы с одним проходящим тестом | 56 из 100 |
| [Демо-модули](docs/evaluation/README.md#5-гибрид-против-чистой-llm-на-демо-модулях) `pricing` / `cart` / `textkit`, гибрид | Покрытие строк | 37,5 → 100% / 0 → 91,2% / 0 → 76,3% |
| Те же модули, `--strategy llm` (модель пишет тесты целиком) | Покрытие строк | 37,5 → 79,2% / 0 → 76,5% / 0 → 81,6% |
| Те же модули, гибрид против `llm` | Токены и время на три модуля | 43,6 тыс. против 101,3 тыс.; 11 мин против 23 мин |
| [Предупреждение repair](docs/evaluation/README.md#1-предупреждение-после-исправления-теста), 32 сценария | TP / FP / TN / FN среди 11 успешных исправлений | 0 / 5 / 5 / 1 |

Что это значит:

- **Прирост покрытия честный.** Тесты в итоговом файле проходят и отдельно, и вместе с
  существующими; у python-slugify upstream уже покрывает 92%, поэтому прирост невелик, но без
  потерянных строк.
- **Тесты ловят ошибки, а не только исполняют код.** Около 60% допущенных мутаций обнаружено, хотя
  ожидаемые значения записаны из выполнения (характеризационные тесты).
- **Гибрид дешевле и обычно полнее, чем «LLM пишет всё».** На трёх демо-модулях гибрид потратил
  в 2,3 раза меньше токенов и в 2,1 раза меньше времени; на `pricing.py` разница в 12 и 10 раз
  при 100% покрытия против 79%. На `textkit.py` режим `llm` покрыл на две строки больше, ветви
  равны. Оракул в гибриде нашёл спрятанный баг `free_shipping(100.0)`, но из семи его пометок
  шесть ложные.
- **Предупреждение после repair ненадёжно.** Все пять срабатываний ложные, а единственная
  подгонка теста под баг пропущена; 21 сценарий не доведён до прохода и в TN не засчитан.
  Предупреждение - повод для ручного разбора, а не доказательство бага.

### Как измерялось и как воспроизвести

- **MBPP.** [`scripts/bench_mbpp.py`](scripts/bench_mbpp.py) отбирает 100 задач из тестовой части
  [MBPP](https://github.com/google-research/google-research/tree/master/mbpp) с seed 42; источник
  зафиксирован по Git SHA и проверяется по SHA-256. Оригинальные тесты MBPP генератору не
  передаются: на них проверяется эталон и отбираются мутации (до трёх на задачу; в знаменатель
  входят только мутации, которые ловят оригинальные тесты). Мутация убита, если сгенерированный
  тест, прошедший на эталоне, на ней падает. Доля проходящих считается среди **сохранённых**
  тестов: генератор уже отфильтровал часть кандидатов, это не точность сырых ответов модели.
  Полный прогон - workflow [`bench-mbpp.yml`](.github/workflows/bench-mbpp.yml) (десять частей),
  небольшой локальный:

  ```bash
  uv run --frozen python scripts/bench_mbpp.py --limit 3 --output out/mbpp-smoke.json
  ```

- **python-slugify и предупреждение repair.** Workflow
  [`bench-evidence.yml`](.github/workflows/bench-evidence.yml) закрепляет образ llama.cpp,
  ревизию GGUF и архив библиотеки; протокол - [docs/evaluation/protocol.md](docs/evaluation/protocol.md).
- **Гибрид против `--strategy llm`.** Workflow
  [`bench-strategies.yml`](.github/workflows/bench-strategies.yml) запускает `pytestgen generate`
  с обеими стратегиями на трёх модулях `examples/` для Qwen 0.5B и 1.5B (вручную или push в ветку
  `bench/strategies`). Один такой прогон локально:

  ```bash
  uv run pytestgen generate examples/shop/pricing.py --project-root examples --strategy llm \
      --no-cache --output out/test_pricing_llm.py --report-json out/pricing-llm.json
  ```

Все скрипты используют тот же OpenAI-совместимый endpoint, что и CLI (`PYTESTGEN_LLM_BASE_URL`,
`PYTESTGEN_LLM_MODEL`).

## Быстрый старт

Нужны Python >= 3.11 и [uv](https://docs.astral.sh/uv/).

```bash
uv sync                          # окружение + dev-зависимости
uv run pytestgen --help
```

Статический анализ и решатель работают без модели и сети:

```bash
uv run pytestgen analyze examples/shop/pricing.py --project-root examples
```

Генерация тестов нуждается в OpenAI-совместимом endpoint. Если его нет, пайплайн всё равно
отработает на Z3 и граничных значениях (с предупреждениями в логе), но методы классов останутся без
тестов. Варианты endpoint:

```bash
# 1) llama.cpp + Qwen2.5-Coder из этого репозитория (нужен Docker, ~1.1 GB загрузки)
docker compose up -d --wait llm            # или: make llm
export PYTESTGEN_LLM_BASE_URL=http://localhost:8080/v1
export PYTESTGEN_LLM_MODEL=qwen2.5-coder-1.5b-instruct

# 2) Ollama
export PYTESTGEN_LLM_BASE_URL=http://localhost:11434/v1
export PYTESTGEN_LLM_MODEL=qwen2.5-coder:1.5b

# 3) облачный провайдер
export PYTESTGEN_LLM_BASE_URL=https://openrouter.ai/api/v1
export PYTESTGEN_LLM_MODEL=<model-id>
export PYTESTGEN_LLM_API_KEY=<key>
export PYTESTGEN_LLM_JSON_MODE=json_object   # если провайдер не принимает json_schema
```

Затем:

```bash
uv run pytestgen generate examples/shop/pricing.py --project-root examples \
    --output out/test_pricing_generated.py --report-md out/report.md --report-json out/report.json
```

Файл `.env` в текущей директории читается автоматически (шаблон: [`.env.example`](.env.example)).
Результат можно запустить отдельно:

```bash
PYTHONPATH=examples uv run pytest out/test_pricing_generated.py
```

### Переменные окружения

Все настройки лежат в `src/pytestgen/config.py`; команда `pytestgen config` печатает действующие
значения (ключ API маскируется).

| Переменная | По умолчанию | Назначение |
| --- | --- | --- |
| `PYTESTGEN_LLM_BASE_URL` | `http://localhost:8080/v1` | Базовый URL OpenAI-совместимого API. |
| `PYTESTGEN_LLM_MODEL` | `qwen2.5-coder-1.5b-instruct` | Имя модели в запросе. |
| `PYTESTGEN_LLM_API_KEY` | не задан | Bearer-токен (для локального сервера не нужен). |
| `PYTESTGEN_LLM_JSON_MODE` | `json_schema` | `json_schema`, `json_object` или `none`: как просить структурированный ответ. При отказе сервера режим автоматически понижается. |
| `PYTESTGEN_LLM_TIMEOUT_S` | `180` | Таймаут одного HTTP-запроса. |
| `PYTESTGEN_LLM_MAX_RETRIES` | `3` | Повторы при 429, 5xx и сетевых ошибках. |
| `PYTESTGEN_LLM_TEMPERATURE` | `0.2` | Зарезервирована: сейчас не используется, у каждого промпта своя температура (0.0-0.3). |
| `PYTESTGEN_LLM_MAX_TOKENS` | `1024` | Зарезервирована: сейчас не используется, у каждого промпта свой лимит. |
| `PYTESTGEN_LLM_SEED` | `42` | Зарезервирована: сейчас запросы всегда идут с `seed=42`. |
| `PYTESTGEN_CACHE_ENABLED` | `true` | Дисковый кэш ответов LLM. |
| `PYTESTGEN_CACHE_DIR` | `.pytestgen/cache` | Каталог кэша (в образе Docker: `/home/app/.pytestgen/cache`, каталог доступен пользователю `app`). |
| `PYTESTGEN_RUN_TIMEOUT_S` | `120` | Предел одного прогона pytest в sandbox. |
| `PYTESTGEN_TEST_TIMEOUT_S` | `10` | Предел одного теста. |
| `PYTESTGEN_RECORD_TIMEOUT_S` | `10` | Предел записи поведения функции. |
| `PYTESTGEN_REPAIR_ATTEMPTS` | `2` | Попыток исправить упавший свободный тест. |
| `PYTESTGEN_GAP_ITERATIONS` | `2` | Раундов "добить непокрытый код". |
| `PYTESTGEN_MAX_CASES_PER_FUNCTION` | `12` | Предел кейсов на функцию. |
| `PYTESTGEN_MAX_MINIMIZE_RUNS` | `12` | Бюджет пробных прогонов для `--minimize`. |
| `PYTESTGEN_Z3_TIMEOUT_MS` | `2000` | Бюджет Z3 на одну ветку. |
| `PYTESTGEN_LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`. |
| `PYTESTGEN_LOG_FORMAT` | `json` | `json` (stderr, по строке на событие) или `console`. |

## Демо одной командой (Docker Compose)

Требования: Docker с Compose v2, около 8 GB свободной RAM (контейнер модели ограничен `6g`;
вся система укладывается в предел 24 GB), GPU не нужен, интернет нужен для первого запуска
(скачивание образов и модели).

```bash
docker compose run --rm --build pytestgen
```

Что произойдёт:

1. соберётся образ `pytestgen:local` (multi-stage, непривилегированный пользователь);
2. поднимется сервис `llm` - llama.cpp server на CPU с Qwen2.5-Coder-1.5B-Instruct (Q4_K_M).
   При первом запуске модель (~1.1 GB) скачивается в named volume `llm-models`, затем
   запуски берут файл из этого кэша. Healthcheck допускает до 15 минут на загрузку;
3. сервис `pytestgen` дожидается готовности модели и запускает генерацию тестов для
   `examples/shop/pricing.py` (проект монтируется только на чтение).

Результаты появятся в `./out/`:

| Файл | Содержимое |
| --- | --- |
| `out/test_pricing_generated.py` | Сгенерированные тесты. |
| `out/report.md` | Отчёт: прирост покрытия, вклад источников, отброшенные тесты, подозрительные места. |
| `out/report.json` | Тот же отчёт в JSON. |
| `out/.cache/` | Кэш ответов модели: повторный запуск не вызывает LLM. |

Остановить сервер модели: `docker compose down` (с флагом `-v` удалится и скачанная модель).

Готовый образ публикуется в Docker Hub: [`ark2016/pytestgen`](https://hub.docker.com/r/ark2016/pytestgen)
(теги `latest` для `main`, `0.1.0` и `sha-<коммит>`). Демо без локальной сборки:

```bash
docker pull ark2016/pytestgen:latest
PYTESTGEN_IMAGE=ark2016/pytestgen:latest docker compose run --rm pytestgen
```

Образ можно запускать и отдельно: `docker run --rm ark2016/pytestgen:latest --help`.

Полезно знать:

- Тесты импортируют `shop.pricing`, поэтому отдельно они запускаются так:
  `PYTHONPATH=examples pytest out/test_pricing_generated.py`.
- Повторный запуск отдаётся из кэша. Чтобы заставить модель отвечать заново, замените команду:
  `docker compose run --rm pytestgen generate project/shop/pricing.py --project-root project
  --output out/test_pricing_generated.py --report-md out/report.md --report-json out/report.json
  --no-cache`.
- Модель 3B (лучше качество, ~2.1 GB, лимит памяти 8 GB):
  `docker compose --env-file scripts/llm-3b.env run --rm --build pytestgen`.
- Все параметры compose (`LLM_HF_REPO`, `LLM_HF_QUANT`, `LLM_MODEL_NAME`, `LLM_CTX_SIZE`,
  `LLM_THREADS`, `LLM_MEM_LIMIT`, `LLM_HOST_PORT`, `PYTESTGEN_IMAGE`) переопределяются через `.env`.
- Алиасы `make demo`, `make demo-3b`, `make llm`, `make down`, `make clean-models` - тонкие обёртки
  над командами выше.
- Образ llama.cpp зафиксирован тегом `server-b11459`. Время генерации на CPU зависит от машины:
  на GitHub runner вся команда выше с моделью 1.5B заняла около 2 минут, из них генерация
  для `pricing.py` без кэша - около минуты; время для других модулей - в
  [метриках](#метрики-качества).

## Пошаговая проверка

Последовательность команд, которая за несколько минут показывает работу генератора на
демо-модуле `examples/shop/pricing.py` и проверяет результат. Нужны uv и Docker; команды
выполняются из корня репозитория (на Windows - в Git Bash).

1. **Исходное покрытие.** Три ручных теста демо-проекта:

   ```bash
   (cd examples && uv run pytest -q --cov=shop.pricing --cov-report=term-missing)
   ```

   Ожидаемо: `3 passed`, покрыто 38% строк `pricing.py` (18 из 48), справа номера
   непокрытых строк.

2. **Входы от Z3 без модели.** Ветки функции `discount`, условия путей и найденные входы:

   ```bash
   uv run pytestgen analyze examples/shop/pricing.py --project-root examples -f discount
   ```

   Ожидаемо: таблица за пару секунд; для каждой стороны каждого `if` (`discount:18:T`,
   `discount:18:F`, ...) - условие пути и `sat` с конкретными значениями, например
   `customer_type='vip', years=3`. Сеть и LLM не нужны.

3. **Генерация тестов** (сервер модели поднимается автоматически, подробности - в
   [предыдущем разделе](#демо-одной-командой-docker-compose)):

   ```bash
   docker compose run --rm --build pytestgen
   ```

   Ожидаемо: таблица покрытия до и после, вклад источников (`z3`, `llm_slot`, ...), файлы
   `out/test_pricing_generated.py`, `out/report.md`, `out/report.json`.

4. **Проверка результата.** Ручные и сгенерированные тесты вместе, с покрытием строк и ветвей:

   ```bash
   (cd examples && uv run pytest -c pytest.ini --rootdir=. tests ../out/test_pricing_generated.py \
       -q --cov=shop.pricing --cov-branch --cov-report=term)
   ```

   Ожидаемо: все тесты проходят. С Qwen2.5-Coder-1.5B на GitHub runner покрытие `pricing.py`
   составило 100% строк и ветвей; без модели (только Z3 и граничные значения) - около 96% строк.

5. **Отчёт.** В `out/report.md` - покрытие по функциям, отброшенные тесты с причинами и раздел
   `Suspected bugs`. В `free_shipping` намеренно оставлено расхождение с docstring
   (`order_total > 100` вместо `>= 100`); если модель его заметила, кейс `free_shipping(100.0)`
   попадает в этот раздел, а не в файл тестов.

6. **Тесты самого pytestgen** (LLM замокан, сеть не нужна):

   ```bash
   uv run pytest -m "not slow" --cov=pytestgen --cov-branch
   uv run ruff check . && uv run ruff format --check . && uv run mypy
   ```

   Ожидаемо: 1868 тестов проходят (несколько минут), покрытие около 98-99%, линтер и mypy
   без замечаний. Тесты с
   настоящей моделью и CI описаны в разделе [Тестирование и качество](#тестирование-и-качество).

Остановить сервер модели: `docker compose down`.

## CLI

Глобальные опции указываются перед командой: `pytestgen --log-level DEBUG --log-format console generate ...`.

| Команда | Назначение |
| --- | --- |
| `pytestgen analyze TARGET` | Функции, цели по веткам, path conditions и (с `--solve`) входы от Z3. Без LLM и sandbox. |
| `pytestgen generate TARGET` | Генерация теста для модуля и отчёт о приросте покрытия. |
| `pytestgen config` | Печать действующей конфигурации (JSON, ключ API маскируется). |
| `pytestgen version` | Версия. |

Глобальные опции: `--log-level` (переопределяет `PYTESTGEN_LOG_LEVEL`), `--log-format json|console`.

### `pytestgen analyze TARGET`

| Опция | Описание |
| --- | --- |
| `--project-root DIR` | Корень проекта (по умолчанию ближайший родитель с `pyproject.toml`, `setup.cfg`, `pytest.ini` или `.git`). |
| `-f`, `--function NAME` | Функция, `Class.method` или имя класса; можно повторять. |
| `--solve` / `--no-solve` | Просить Z3 входы для каждой ветки (по умолчанию включено). |
| `--json` | JSON вместо таблиц. |

### `pytestgen generate TARGET`

| Опция | Описание |
| --- | --- |
| `--project-root DIR` | Корень проекта, как выше. |
| `-o`, `--output PATH` | Файл с тестами (по умолчанию `tests/test_<module>_pytestgen.py` в корне проекта). |
| `-f`, `--function NAME` | Ограничить функциями или классами; повторяемая. |
| `--strategy hybrid\|llm` | `hybrid`: AST + Z3 + LLM-слоты (по умолчанию); `llm`: тесты пишет только модель (для сравнения). |
| `--minimize` | Убрать тесты, не добавляющие покрытия. |
| `--no-cache` | Не читать и не писать кэш ответов LLM. |
| `--existing-tests FILE` | Существующий файл тестов для baseline; повторяемая. |
| `--no-existing-tests` | Baseline без существующих тестов (несовместима с `--existing-tests`). |
| `--dry-run` | Выполнить всё, но не записывать файл с тестами. |
| `--overwrite` | Перезаписать существующий файл, созданный не pytestgen. |
| `--report-md PATH` | Записать markdown-отчёт. |
| `--report-json PATH` | Записать JSON-отчёт. |
| `--fail-under-gain PP` | Код выхода 1, если прирост покрытия строк (в процентных пунктах) ниже порога. |

Коды выхода: `0` - успех, `1` - прирост ниже `--fail-under-gain`, `2` - ошибка использования или
конфигурации, либо невозможность получить проверенный результат (например, модуль не
импортируется или прогон не уложился в таймаут).

## Архитектура

Пайплайн `generate` (подробно: [docs/architecture.md](docs/architecture.md)):

```mermaid
flowchart LR
    SRC["Python-модуль"] --> AST["ast-анализ<br/>функции, ветки,<br/>path conditions"]
    AST --> BASE["baseline<br/>существующие тесты"]
    AST --> Z3["Z3<br/>входы для веток"]
    Z3 --> REC["sandbox<br/>запись поведения"]
    REC --> LLM["LLM-слоты<br/>входы, ревью оракулов,<br/>свободные тесты"]
    LLM --> RUN["sandbox<br/>pytest + coverage"]
    RUN -->|"падают свободные тесты"| FIX["repair loop<br/>по traceback"]
    FIX --> RUN
    RUN -->|"есть непокрытое"| GAP["gap loop"]
    GAP --> RUN
    RUN --> OUT["файл с тестами<br/>+ отчёт md / json"]
    BASE --> OUT
```

Слои (ports & adapters, зависимости направлены внутрь):

```mermaid
flowchart TB
    CLI["cli.py<br/>Typer + rich"] --> CONT["container.py<br/>composition root"]
    CONT --> APP["application/<br/>сценарии и политика"]
    APP --> PORTS["ports.py + domain/<br/>интерфейсы и данные"]
    CONT --> AD["Адаптеры<br/>analysis, concolic, llm,<br/>sandbox, codegen, report, testfiles"]
    AD -. реализуют .-> PORTS
```

Окружение демо:

```mermaid
flowchart LR
    subgraph Compose["docker compose"]
        INIT["init-out<br/>права на ./out"] --> PG
        LLM["llm<br/>llama.cpp server<br/>Qwen2.5-Coder, CPU"] -->|"healthy"| PG["pytestgen<br/>CLI"]
        PG -->|"OpenAI-совместимый HTTP API"| LLM
    end
    EX["./examples (ro)"] --> PG
    PG --> OUT["./out<br/>тесты, отчёты, кэш"]
    HF["Hugging Face<br/>GGUF, первый запуск"] --> LLM
```

## Ключевые решения

Подробности - в [docs/adr](docs/adr/README.md).

| Решение | Зачем | ADR |
| --- | --- | --- |
| Ports & adapters | Изолировать LLM, sandbox и Z3; тестировать пайплайн на fakes без сети | [0001](docs/adr/0001-ports-and-adapters.md) |
| Генерация по одной функции | Короткие промпты для малой модели, изоляция сбоев | [0002](docs/adr/0002-per-function-generation.md) |
| Concolic-lite: AST + Z3, LLM как запасной решатель | Точные входы для арифметики и строк без LLM и без инструментации интерпретатора | [0003](docs/adr/0003-concolic-lite.md) |
| Subprocess sandbox: таймауты, чистое окружение, rlimits | Защита от зависаний и утечки секретов (не граница безопасности) | [0004](docs/adr/0004-subprocess-sandbox.md) |
| Результаты через `junit.xml` и coverage JSON | Изоляция процесса и стабильные форматы вместо `pytest.main()` | [0005](docs/adr/0005-junit-and-coverage-json.md) |
| Свой клиент на httpx + tenacity, моки через respx | Работа с любым OpenAI-совместимым API, понижение `response_format`, circuit breaker | [0006](docs/adr/0006-own-http-client.md) |
| Неисправимые тесты - в отчёт, не в файл | Файл всегда зелёный, потери видны | [0007](docs/adr/0007-unfixable-tests-to-report.md) |
| `--minimize` опционален | Не платить прогонами за компактность по умолчанию | [0008](docs/adr/0008-optional-minimize.md) |
| Дисковый кэш ответов, низкая temperature (0-0.3), seed 42 | Воспроизводимость и быстрые повторные прогоны | [0009](docs/adr/0009-disk-llm-cache.md) |
| structlog JSON в stderr, rich в stdout | Машинные события и читаемый вывод не смешиваются | [0010](docs/adr/0010-logging-and-cli-output.md) |
| uv, Python 3.12 в Docker и CI, >= 3.11 | Воспроизводимые окружения | [0011](docs/adr/0011-uv-and-python-versions.md) |
| Гибрид "шаблон + LLM-слоты", `--strategy llm` для сравнения | Малая модель надёжна в коротких задачах с JSON-схемой, не в целых тестах | [0012](docs/adr/0012-hybrid-template-plus-llm-slots.md) |

Выбор модели: Qwen2.5-Coder-1.5B-Instruct (по умолчанию) и 3B в квантизации Q4_K_M, GGUF через
llama.cpp на CPU. Это укладывается в предел 24 GB RAM без GPU (~6 GB для 1.5B, ~8 GB для 3B с
контекстом 8192), а сервер даёт OpenAI-совместимый API, так что замена модели - вопрос переменных
окружения.

## Тестирование и качество

```bash
uv run pytest -m "not slow" --cov=pytestgen --cov-branch   # быстрые тесты, LLM замокан
uv run ruff check . && uv run ruff format --check .
uv run mypy                                                # strict, пакет src/pytestgen
uv run pre-commit install                                  # ruff, ruff-format, mypy, uv lock --check
```

- **Тесты.** 1868 тестов без маркера `slow` и 2 с ним: `tests/unit/` (по пакетам, с fakes на
  границах портов), `tests/integration/` (CLI и `generate` end-to-end со скриптованной LLM),
  записанные ответы в `tests/fixtures/llm/`. Фикстуры pytest, `parametrize`, HTTP-вызовы мокаются
  через `respx`. Покрытие строк и ветвей вместе - 98,6% на Python 3.12 и 98,5% на 3.11 (CI на
  `main`); порог в `pyproject.toml` - `fail_under = 70`.
- **Маркер `slow`.** `tests/slow/test_real_llm.py` вызывает настоящую модель; такие тесты
  пропускаются без `PYTESTGEN_LLM_BASE_URL`, а с `PYTESTGEN_SLOW_REQUIRE_LLM=1` падают при
  недоступном сервере. Локально: `docker compose up -d --wait llm`, затем
  `PYTESTGEN_LLM_BASE_URL=http://localhost:8080/v1 uv run pytest -m slow -v` (или `make slow`).
  Маркеры строгие (`--strict-markers`).
- **Линтеры.** `ruff` (наборы E, W, F, I, B, UP, SIM, C4, PTH, RUF, T20, S, N, PL), `mypy --strict`,
  `pre-commit`; хуки вызывают инструменты через `uv run`, версии берутся из `uv.lock`.
- **CI (GitHub Actions).**
  - `ci.yml`: lint и типы; тесты на Python 3.11 и 3.12 с покрытием (сводка в Job Summary,
    артефакты `coverage.xml` и `junit.xml`); сборка Docker-образа и smoke-тест; при push в
    `main` и тегах `v*` образ публикуется в Docker Hub (`ark2016/pytestgen`). LLM в нём всегда
    мокается.
  - `slow.yml`: маркер `slow` и демо CLI на реальной модели (llama.cpp в контейнере), вручную,
    по ночам и при push в ветки `slow/**`.
  - `pr-tests.yml`: GitHub Action на pull request (см. ниже).
  - `bench-evidence.yml`, `bench-mbpp.yml`, `bench-strategies.yml`: замеры на реальной модели для
    раздела [Метрики качества](#метрики-качества), запускаются вручную.

## GitHub Action для pull request

Workflow [`pr-tests.yml`](.github/workflows/pr-tests.yml) запускает composite action
([`action.yml`](action.yml)) только на pull request с меткой `gen-tests`. Поставьте метку,
чтобы запустить генерацию; новые коммиты в таком PR повторяют запуск. Обычный CI работает
на всех PR. Action выбирает изменённые Python-файлы
(`git diff base...HEAD`, без тестов и `__init__.py`), генерирует для каждого тесты, публикует один
sticky-комментарий с отчётом (маркер `<!-- pytestgen-report -->`, повторный запуск обновляет
комментарий) и загружает сгенерированные тесты артефактом. В ветку PR ничего не коммитится.

Для подключения к своему репозиторию скопируйте [готовый workflow](docs/action/pytestgen.yml). [Инструкция на английском](docs/action/README.md) включает вариант без API-ключа и пример отчёта на настоящем PR.

Основные входы: `llm-base-url`, `llm-model`, `llm-api-key`, `llm-json-mode` (по умолчанию
`json_schema`), `paths` (по умолчанию `src/**/*.py`), `max-files` (5), `strategy`
(`hybrid` или `llm`), `python-version` (3.12), `extra-packages` (зависимости тестируемого кода),
`comment` (`true`), `file-timeout` (1200 с), `fail-on-error` (`false`). Выходы: `report-path`
(summary.json) и `comment-body-path`.

Сервер LLM action не запускает: укажите любой OpenAI-совместимый endpoint. В самом репозитории
[`pr-tests.yml`](.github/workflows/pr-tests.yml) использует `uses: ./` и выбирает backend сам:
если заданы секрет `PYTESTGEN_LLM_API_KEY` и переменная `PYTESTGEN_LLM_BASE_URL`, то облако,
иначе на раннере поднимается llama.cpp с Qwen2.5-Coder-0.5B (так работают и PR из форков, у которых
нет секретов; комментарий для них пропускается, отчёт остаётся в Job Summary и в артефакте).
Только Linux-раннеры.

## Известные ограничения

- **Качество малой модели.** Qwen2.5-Coder 1.5B/3B ошибается: часть свободных тестов приходится
  чинить или выбрасывать (они попадают в раздел отброшенных в отчёте). Замеры качества - в
  разделе [Метрики качества](#метрики-качества); они сделаны на одной библиотеке, 100 задачах MBPP
  и демо-модулях, обобщение на другие проекты не оценивалось.
- **Concolic-lite неполон.** Решатель понимает условия над `int`, `float`, `str`, `bool`,
  `Optional` и `len()` списков, кортежей и bytes. Циклы, `try`, повторно присваиваемые переменные,
  вызовы других функций, атрибуты объектов и коллекции по значению не моделируются: такая
  ветка уходит модели (она может не справиться).
- **Малые входы.** Z3 предпочитает самые простые значения, часто нули: ветка покрыта, но
  арифметика проверяется слабо (например, во всех кейсах `discount`, которые возвращают значение,
  `price=0.0`, и ожидаемая цена тоже `0.0`: размер скидки такие тесты не проверяют).
- **Методы экземпляра только через LLM.** Z3 работает для функций верхнего уровня и
  `staticmethod`; состояние объекта придумывает модель.
- **Не security sandbox.** Подпроцесс с таймаутами, rlimits (только POSIX), чистым окружением и
  статическим guard защищает от зависаний и случайных последствий, но не от злонамеренного кода:
  сети и файловой системы он не изолирует. Недоверенный код запускайте в контейнере.
- **Окружение тестируемого кода.** Sandbox использует интерпретатор самого pytestgen, поэтому
  зависимости проекта должны быть установлены в нём (в Docker-образе только стандартная библиотека;
  в Action для этого есть `extra-packages`).
- **Тесты фиксируют поведение, а не спецификацию.** Ожидаемые значения записываются из выполнения.
  Баг, не замеченный оракулом, окажется "закреплённым" в тесте (пример: граничный кейс
  `free_shipping(100.0) == False` без LLM-ревью). Ревью опирается на docstring (нет docstring - нет
  ревью), а малая модель даёт и ложные `suspected bug`. Тест, переписанный под поведение кода, тоже
  помечается как возможный баг.
- **Недетерминированный код отбрасывается.** Функции, результат которых меняется между двумя
  запусками (время, `random`, адреса объектов), и значения без литерального вида в таблицы не
  попадают.
- **Windows.** pytest-timeout там работает методом `thread` и убивает весь процесс pytest: упавший по
  таймауту тест исключается, остальные перезапускаются (до 3 раз), покрытие может быть неполным.
  `RLIMIT_*` недоступны.
- **Z3 и длинные строки.** Строки предпочитаются короче 32 символов, потолок 256, бюджет 2 с на
  ветку; условия, требующие длинных строк, решаются медленно или не решаются.
- **Незадействованные настройки.** `PYTESTGEN_LLM_TEMPERATURE`, `_MAX_TOKENS` и `_SEED` пока не влияют
  на запросы (см. таблицу переменных).
- **Один модуль за запуск.** Нет тестов на взаимодействие модулей и на состояние между вызовами.
- **Демо.** Первый запуск скачивает ~1.1 GB модели и образы llama.cpp и Python, поэтому нужен
  интернет; дальше модель берётся из volume `llm-models`. Генерация на CPU занимает минуты, а не
  секунды.

## Структура проекта

```text
.
├── src/pytestgen/
│   ├── cli.py, cli_views.py      # Typer-команды, rich-вывод
│   ├── container.py              # composition root
│   ├── config.py                 # Settings: все PYTESTGEN_*
│   ├── ports.py                  # интерфейсы (Protocol)
│   ├── domain/                   # модель данных без I/O
│   ├── application/              # сценарии, промпты, guard, repair, gap loop, бюджеты
│   ├── analysis/                 # ast-анализ, цели по веткам
│   ├── concolic/                 # Z3: перевод условий и поиск входов
│   ├── sandbox/                  # подпроцессы: introspect, record, pytest + coverage
│   ├── llm/                      # HTTP-клиент, дисковый кэш
│   ├── codegen/                  # печать тестового модуля
│   ├── report/                   # markdown, JSON, консоль
│   ├── testfiles/                # поиск и запись файлов с тестами
│   └── log.py, errors.py
├── tests/                        # unit, integration, slow, fixtures
├── examples/                     # демо-проект (shop/pricing.py, shop/cart.py, textkit.py)
├── docs/                         # architecture.md, adr/, evaluation/, action/
├── scripts/                      # pr_comment.py (для Action), bench_*.py (замеры), llm-3b.env
├── action.yml                    # composite GitHub Action
├── .github/workflows/            # ci.yml, slow.yml, pr-tests.yml, bench-*.yml
├── Dockerfile, docker-compose.yml, Makefile
└── pyproject.toml, uv.lock
```
