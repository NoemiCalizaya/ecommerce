# eCommerce — React store front

Online store front built with React: product catalogue, product detail modal, shopping cart, user login and registration, and an admin form to create products.

**Stack:** React 18 · Vite · React Router 6 · Context API · Axios · Tailwind CSS · ESLint + Prettier · Playwright (end-to-end)

## Features

- **Catalogue:** product list and product detail in a modal.
- **Cart:** add, remove and clear items. State is shared through `CartContext` (React Context API).
- **Accounts:** login and registration against the REST API. The session token is stored in `localStorage` (`src/helpers/auth.js`).
- **Admin:** form to create products (`/admin/productos/crear`).
- **Routing:** React Router with a custom 404 page.
- **Data fetching:** reusable `useFetch` hook.

## Project structure

Components follow **atomic design**:

```
src/
├── components/
│   ├── molecules/    Logo, MainMenu
│   ├── organisms/    MainHeader
│   ├── templates/    App, LoginTemplate
│   └── pages/        Home, Products, Cart, Login, Register, Error404, admin/, user/
├── context/          CartContext
├── hooks/            useFetch
├── helpers/          auth (token handling)
├── router/           Router
└── tests/            Playwright specs
```

## Run locally

Requirements: Node.js 18+ and npm.

1. Copy `.env.example` to `.env` and set the API URL and the token key name:

```
VITE_API_URL=<your API URL>
VITE_TOKEN_NAME=tokenCommerce
```

2. Install and run:

```bash
npm install
npm run dev        # http://localhost:5173
npm run lint
```

3. End-to-end test (with the dev server running):

```bash
npx playwright test src/tests
```

## Author

Noemi Isabel Calizaya Uño — [GitHub](https://github.com/NoemiCalizaya) · [LinkedIn](https://www.linkedin.com/in/noemi-calizaya-642098406)
