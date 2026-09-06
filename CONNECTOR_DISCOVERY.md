# Sweep Connector — Connector Discovery

**Category:** C48. Environmental, Social & Governance (ESG) Reporting  
**Vendor:** Sweep  
**Official Website:** https://www.sweep.net

## 1. Официальный API
- **Базовый URL API:** `https://api.sweep.net/v1`
- **Поддерживаемая модель авторизации:** Sweep API Key (Bearer <token>)

## 2. Архитектура сущностей
- Ключевые ресурсы платформы Sweep:
  - углеродные бюджеты (/budgets)
  - эмиссионные факторы (/emission-factors)
  - поставщики (/suppliers)
  - цели климатических инициатив

## 3. Требования к отказоустойчивости и безопасности
- Соблюдение вендорных лимитов запросов (Rate Limiting) с экспоненциальной задержкой.
- Строгая валидация Pydantic-схем на входе и выходе каждого запроса.
- Тестовая точка проверки подключения: `GET /v1/organizations/me`.
