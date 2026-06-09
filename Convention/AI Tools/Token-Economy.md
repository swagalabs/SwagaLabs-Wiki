# Экономия токенов: Как не слить бюджет на AI

> Токены — это деньги. В буквальном смысле. Один неоптимизированный pipeline может жрать $500/мес вместо $50. Этот гайд — про то, как платить за AI в 5-10 раз меньше при том же качестве.

---

## Как считаются токены

### Что такое токен

Токен — это кусок текста, обычно 3-4 символа на английском, 1-2 символа на кириллице.

Грубые оценки:
- Английский текст: ~4 символа = 1 токен, ~750 слов = 1000 токенов
- Русский/украинский текст: ~2 символа = 1 токен (кириллица дороже!)
- Код: ~3 символа = 1 токен

**Кириллица в среднем в 1.5-2x дороже английского текста** по количеству токенов. Это важно для русскоязычных продуктов.

### Цены (mid-2026, основные модели)

| Модель | Input (за 1M токенов) | Output (за 1M токенов) | Кэш input |
|--------|----------------------|------------------------|-----------|
| Claude Opus 4.6 | $15 | $75 | $1.50 |
| Claude Sonnet 4.6 | $3 | $15 | $0.30 |
| Claude Haiku 4.5 | $0.80 | $4 | $0.08 |
| GPT-4.1 | $2 | $8 | — |
| GPT-4.1-mini | $0.40 | $1.60 | — |
| Gemini 2.5 Pro | $1.25-2.50 | $10-15 | — |
| Gemini 2.5 Flash | $0.15 | $0.60 | — |

**Ключевое:** output токены стоят в 3-5x дороже input. Если модель генерирует многословный ответ — ты платишь больше всего именно за "воду" в ответе.

---

## 10 техник экономии

### 1. Используй правильную модель для задачи

Это самый простой и самый эффективный способ сэкономить.

```
Задача: классификация текста → Haiku 4.5 ($0.80/1M in)
  НЕ Opus 4.6 ($15/1M in) — разница 18x

Задача: извлечение данных из JSON → GPT-4.1-mini ($0.40/1M in)
  НЕ GPT-4.1 ($2/1M in) — разница 5x

Задача: сложный code review → Claude Opus 4.6 или Sonnet 4.6
  Здесь экономить не стоит — ошибка дороже
```

**Правило:** начинай с дешёвой модели. Если качество недостаточное — переходи на дороже. Не наоборот.

### 2. Prompt Caching (Anthropic)

Claude поддерживает кэширование system prompt. Если ты отправляешь один и тот же system prompt тысячи раз — кэш снижает стоимость input в 10x.

```python
# Anthropic SDK с кэшированием
response = client.messages.create(
    model="claude-sonnet-4-6",
    system=[
        {
            "type": "text",
            "text": "Твой длинный system prompt...",
            "cache_control": {"type": "ephemeral"}  # кэшировать на 5 мин
        }
    ],
    messages=[{"role": "user", "content": user_query}]
)
```

**Экономия:** system prompt на 2000 токенов, 1000 запросов/день:
- Без кэша: 2M input tokens × $3/1M = $6/день
- С кэшем: первый запрос $3/1M + 999 запросов × $0.30/1M = $0.60/день
- **Экономия: 10x**

### 3. Сокращай output

Output дороже input. Каждое лишнее слово в ответе — это деньги.

```
# Добавь в промпт:
"Отвечай максимально кратко. Без вступлений, объяснений и заключений.
Только результат."

# Или конкретнее:
"Ответь одним словом: yes или no."
"Верни только JSON, без markdown-блоков и комментариев."
```

**Пример экономии:**
- Вопрос: "Этот отзыв положительный или отрицательный?"
- Без ограничения: модель пишет 200 токенов объяснения → $0.003
- С ограничением "Ответь: positive или negative": 1 токен → $0.00001
- На 10,000 запросов: $30 vs $0.10

### 4. Structured output (JSON mode)

Заставь модель возвращать JSON вместо текста. Это:
- Сокращает output (нет "воды")
- Упрощает парсинг
- Снижает вероятность ошибок

```python
# Anthropic с tool use для structured output
tools = [{
    "name": "classify_review",
    "description": "Classify a customer review",
    "input_schema": {
        "type": "object",
        "properties": {
            "sentiment": {"type": "string", "enum": ["positive", "negative", "neutral"]},
            "score": {"type": "integer", "minimum": 1, "maximum": 5}
        },
        "required": ["sentiment", "score"]
    }
}]
```

### 5. Batch API

Anthropic и OpenAI предлагают Batch API со скидкой 50%.

```python
# Anthropic Batch API
batch = client.messages.batches.create(
    requests=[
        {"custom_id": "req_1", "params": {"model": "claude-sonnet-4-6", ...}},
        {"custom_id": "req_2", "params": {"model": "claude-sonnet-4-6", ...}},
        # ... сотни запросов
    ]
)
# Результат готов через минуты-часы, но на 50% дешевле
```

**Когда использовать:** массовая обработка, где не нужен real-time ответ. Обработка каталога товаров, batch-классификация, генерация описаний.

### 6. Обрезай контекст

Не отправляй всю историю чата. Отправляй последние N сообщений + summary предыдущих.

```python
# Вместо полной истории (может быть 50k+ токенов)
messages = full_conversation_history  # дорого!

# Делай:
summary = summarize(full_conversation_history[:-10])  # Haiku суммаризирует старое
messages = [
    {"role": "user", "content": f"Краткое содержание: {summary}"},
    *full_conversation_history[-10:]  # Последние 10 сообщений полностью
]
```

### 7. Кэшируй ответы

Одинаковые вопросы → одинаковые ответы. Зачем платить дважды?

```python
import hashlib
import redis

r = redis.Redis()

def cached_llm_call(prompt: str, model: str = "claude-sonnet-4-6") -> str:
    cache_key = f"llm:{model}:{hashlib.sha256(prompt.encode()).hexdigest()}"
    
    cached = r.get(cache_key)
    if cached:
        return cached.decode()
    
    response = client.messages.create(model=model, ...)
    result = response.content[0].text
    
    r.setex(cache_key, 3600, result)  # кэш на 1 час
    return result
```

**Когда работает:** FAQ-боты, генерация шаблонных ответов, классификация (один и тот же текст = один и тот же класс).

### 8. Chunking с умом

При обработке длинных документов:

```
Плохо: отправить весь документ (100k токенов) → модель "забывает" начало

Лучше: разбить на чанки по 1-2k токенов, обработать каждый отдельно дешёвой моделью,
       собрать результаты дорогой моделью

Пример:
  Stage 1 (Haiku): Извлеки ключевые факты из каждого чанка → $0.80/1M
  Stage 2 (Sonnet): Синтезируй финальный ответ из фактов → $3/1M
  
  vs
  
  Одноэтапный (Sonnet на весь документ): $3/1M но на 50x больше токенов
```

### 9. Не используй AI где не нужно

Серьёзно. Regex, string manipulation, SQL-запросы — это всё делается кодом быстрее, дешевле и надёжнее.

```
AI нужен: понять смысл текста, генерировать текст, reasoning
AI НЕ нужен: парсинг JSON, валидация email, форматирование даты, CRUD
```

### 10. Мониторинг расходов

Без мониторинга ты не знаешь, куда уходят деньги.

```python
# Логируй каждый вызов
import logging

logger = logging.getLogger("llm_costs")

def track_usage(response, model: str):
    input_tokens = response.usage.input_tokens
    output_tokens = response.usage.output_tokens
    
    # Цены (обновляй при изменении)
    prices = {
        "claude-sonnet-4-6": {"input": 3.0, "output": 15.0},
        "claude-haiku-4-5": {"input": 0.8, "output": 4.0},
    }
    
    cost = (input_tokens * prices[model]["input"] + 
            output_tokens * prices[model]["output"]) / 1_000_000
    
    logger.info(f"model={model} input={input_tokens} output={output_tokens} cost=${cost:.4f}")
```

Потом агрегируй в Grafana или простом скрипте: по модели, по endpoint, по дню.

---

## Реальные кейсы экономии

### Кейс 1: Классификация отзывов

**До оптимизации:**
- Модель: GPT-4 (старая)
- 10,000 отзывов/день
- Промпт с объяснением + полный ответ
- Стоимость: ~$150/день

**После:**
- Модель: Haiku 4.5
- Structured output (только sentiment + score)
- Prompt caching (одинаковый system prompt)
- Response caching для повторных отзывов (дубликаты)
- Стоимость: ~$8/день
- **Экономия: 18x**

### Кейс 2: Чат-бот для поддержки

**До оптимизации:**
- Модель: Claude Sonnet (всегда)
- Полная история чата каждый раз (20+ сообщений)
- Средний cost per conversation: $0.15

**После:**
- Маршрутизация: простые вопросы → Haiku, сложные → Sonnet
- Суммаризация истории после 10 сообщений
- Кэш FAQ-ответов
- Средний cost per conversation: $0.02
- **Экономия: 7.5x**

---

## Формула расчёта бюджета

```
Monthly cost = (avg_input_tokens × input_price + avg_output_tokens × output_price)
               × requests_per_day × 30
               ÷ 1,000,000
               × (1 - cache_hit_rate)
```

**Пример:**
- 500 input tokens, 200 output tokens в среднем
- Claude Sonnet: $3/1M in, $15/1M out  
- 1000 запросов/день
- Cache hit rate: 30%

```
= (500 × 3 + 200 × 15) × 1000 × 30 ÷ 1,000,000 × 0.7
= (1500 + 3000) × 30,000 ÷ 1,000,000 × 0.7
= 4500 × 0.03 × 0.7
= $94.50/мес
```

---

## Чек-лист оптимизации

- [ ] Использую самую дешёвую модель, которая даёт достаточное качество
- [ ] Prompt caching включён для повторяющихся system prompts
- [ ] Output ограничен: structured output или "ответь кратко"
- [ ] Не отправляю полную историю чата — суммаризирую старые сообщения
- [ ] Кэширую ответы на повторяющиеся запросы
- [ ] Batch API для массовых задач без real-time требования
- [ ] Мониторю расходы по модели, endpoint, дню
- [ ] Есть budget alert на неожиданный рост расходов
- [ ] Не использую AI для задач, которые решаются кодом

---

## Ресурсы

- [Anthropic Pricing](https://www.anthropic.com/pricing) — актуальные цены
- [Anthropic Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) — документация по кэшированию
- [Anthropic Batch API](https://docs.anthropic.com/en/docs/build-with-claude/batch-processing) — пакетная обработка
- [OpenAI Tokenizer](https://platform.openai.com/tokenizer) — визуальный подсчёт токенов
- [LiteLLM](https://github.com/BerriAI/litellm) — прокси для маршрутизации между моделями с мониторингом
