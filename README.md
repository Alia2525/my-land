# Portfolio Landing Page

Односторінкове портфоліо Junior Software Developer (HTML, CSS, JavaScript).

## Локальний запуск

Відкрийте `index.html` у браузері або використайте Live Server у VS Code / Cursor.

## Публікація на GitHub Pages

1. Створіть репозиторій на [GitHub](https://github.com/new) (наприклад, `my-landing`).
2. Завантажте код (див. команди нижче).
3. У репозиторії: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / folder: `/ (root)`**.
4. Сайт буде доступний за адресою: `https://ВАШ_ЛОГІН.github.io/my-landing/`

## Перше підключення до GitHub

Після встановлення [Git for Windows](https://git-scm.com/download/win):

```powershell
cd "c:\Users\alama\Documents\my-landing"

git init
git add .
git commit -m "Initial commit: portfolio landing page"

git branch -M main
git remote add origin https://github.com/ВАШ_ЛОГІН/my-landing.git
git push -u origin main
```

Замініть `ВАШ_ЛОГІН` на свій username GitHub.

## Структура

- `index.html` — розмітка
- `styles.css` — стилі та адаптив
- `script.js` — анімації, меню, форма
