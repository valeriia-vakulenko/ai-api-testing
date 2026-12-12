# Petstore API Regression

Регресійний API-набір для [Swagger Petstore](https://petstore.swagger.io/) на основі Postman-колекції та Newman.

## Що перевіряється

Колекція `collections/petstore-collection.json` проходить повний CRUD-сценарій:

Create Pet → Get Pet → Update Pet → Get Updated Pet → Delete pet → Verify deletion

Перед створенням генерується унікальний `petId`, а наприкінці сценарію створений запис видаляється.

## Запуск локально

Потрібні Node.js і npm.

```bash
npm install
npx newman run collections/petstore-collection.json \
  --env-var "baseURL=https://petstore.swagger.io/v2" \
  -r cli,json,htmlextra \
  --reporter-json-export results/newman-results.json \
  --reporter-htmlextra-export reports/newman-report.html
```

Для HTML-звіту локально потрібен репортер: `npm install --save-dev newman-reporter-htmlextra`.

Після запуску:

- `results/newman-results.json`: JSON-результат;
- `reports/newman-report.html`: HTML-звіт, відкривається у браузері.

Обидві папки виключені з Git через `.gitignore`.

## Запуск у GitHub Actions

Workflow `.github/workflows/newman.yml` («API regression (Newman)») має три тригери:

| Тригер | Коли | Jira Gate | Newman |
|---|---|---|---|
| `schedule` | щопонеділка о 07:00 UTC (`0 7 * * 1`) | обов'язково | лише якщо Gate успішний і знайдено хоча б одну задачу |
| `workflow_dispatch` з `jira_gate: true` | вручну | так | лише якщо Gate успішний і знайдено хоча б одну задачу |
| `workflow_dispatch` з `jira_gate: false` (за замовчуванням) | вручну | ні | завжди |
| `push` у `main` | змінилися колекція або workflow | ні | завжди |

Ручний запуск: вкладка **Actions** → **API regression (Newman)** → **Run workflow**, за потреби увімкнути `jira_gate`. Або командою:

```bash
gh workflow run newman.yml -f jira_gate=false
gh workflow run newman.yml -f jira_gate=true
```

## Jira Gate

Job `jira-gate` вирішує, чи потрібна регресія цього тижня:

1. Перевіряє, що задано секрети `JIRA_EMAIL`, `JIRA_API_TOKEN` і змінну `JIRA_BASE_URL`. Якщо чогось бракує, job падає з помилкою (без тихого пропуску).
2. Перевіряє автентифікацію через `GET /rest/api/3/myself`. Якщо відповідь не 200, job падає з помилкою, і пошук не виконується.
3. Лише після успішної автентифікації шукає задачі через `GET /rest/api/3/search/jql`:

   ```
   project = KAN AND labels = "api-testing" AND status = "Ready for QA"
   ```

   Помилка пошуку теж завершує job з помилкою і не вважається ситуацією «задач не знайдено».
4. Знайдені задачі (ключ, назва, посилання) виводяться в summary запуску.
5. Якщо задач 0, Gate завершується успішно, а Newman і публікація звіту пропускаються.

### Налаштування для Jira Gate

| Назва | Тип | Значення |
|---|---|---|
| `JIRA_EMAIL` | Secret | email облікового запису Atlassian, з яким створено API-токен |
| `JIRA_API_TOKEN` | Secret | Jira API token цього облікового запису |
| `JIRA_BASE_URL` | Variable | адреса Jira, наприклад `https://your-site.atlassian.net` |

Додаються в **Settings → Secrets and variables → Actions** (вкладки **Secrets** і **Variables**).

## Результати запуску

- артефакт `newman-html-report`: HTML-звіт;
- артефакт `newman-results`: JSON-результат;
- HTML-звіт на GitHub Pages.

## HTML-звіт на GitHub Pages

Останній звіт: https://valeriia-vakulenko.github.io/ai-api-testing/

Звіт публікує job `publish-report`, навіть якщо частина assertions впала. Якщо Newman не запускався або HTML-звіт не створено, публікація пропускається, і на Pages залишається попередній звіт.

Для роботи публікації в налаштуваннях репозиторію обрано **Settings → Pages → Build and deployment → Source: GitHub Actions**.
