# Портфолио Data Analyst — Павел Кисов

Современный сайт-портфолио аналитика данных на **Next.js + Tailwind + shadcn/ui + Recharts**.
Готов к деплою на **GitHub Pages** или **Vercel**.

## Источник данных для сайта

Сайт загружает метрики из JSON-файлов, которые генерируются Python-скриптами в
**отдельных репозиториях-источниках истины**:

| Проект на сайте | Репозиторий-источник | JSON |
|---|---|---|
| Telco Churn | [`pavelkisov/telco-churn`](https://github.com/pavelkisov/telco-churn) | `results/churn-real-results.json` |
| Olist Metrics | [`pavelkisov/olist-analysis`](https://github.com/pavelkisov/olist-analysis) | `results/olist-real-results.json` |
| A/B Test | [`pavelkisov/ab-test-analysis`](https://github.com/pavelkisov/ab-test-analysis) | `results/ab-test-real-results.json` |

> Каталог `scripts/` в этом репозитории содержит копии анализов для удобства
> локального запуска. **Источник истины — отдельные репозитории выше**; при
> изменении анализа обновляйте их, а сюда копируйте только свежий `results/*.json`
> (или перегенерируйте через `scripts/build_projects_json.py`).

## Метрики (согласованы с репозиториями-источниками)

Все числа на сайте берутся из свежих прогонов скриптов и совпадают с README
соответствующих репозиториев:

- **Telco Churn:** ROC-AUC 0.84 (CV mean, 5-fold), 0.83 (test, hold-out 20%). 7 043 сырых → 7 032 после очистки.
- **Olist:** AOV R$ 160.99, LTV (медиана) R$ 108.00, repeat rate 3.12% (реальный датасет Olist с Kaggle, скачивается через kagglehub без API-ключа).
- **A/B Test:** конверсия A 4.20% → B 5.42%, p = 0.0044 (z-test для пропорций, двухсторонний), 95% CI [0.38%, 2.06%], Cohen's h 0.057 (малый эффект).

## Технологии

- Next.js (App Router, статический экспорт)
- TypeScript
- Tailwind CSS + shadcn/ui
- Recharts (интерактивные графики)
- Python (скрипты анализа — см. отдельные репозитории)
