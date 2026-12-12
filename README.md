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

Workflow `.github/workflows/newman.yml` («API regression (Newman)») запускається:

- автоматично при push у `main`, якщо змінилися колекція або workflow;
- вручну: вкладка **Actions** → **API regression (Newman)** → **Run workflow** або командою `gh workflow run newman.yml`.

Результати кожного запуску:

- артефакт `newman-html-report`: HTML-звіт;
- артефакт `newman-results`: JSON-результат;
- HTML-звіт, опублікований на GitHub Pages.

## HTML-звіт на GitHub Pages

Останній звіт: https://valeriia-vakulenko.github.io/ai-api-testing/

Звіт публікується окремим job і тоді, коли частина assertions впала. Якщо Newman не запускався або HTML-звіт не створено, публікація пропускається, і на Pages залишається попередній звіт.

Для роботи публікації в налаштуваннях репозиторію потрібно один раз обрати **Settings → Pages → Build and deployment → Source: GitHub Actions**.
