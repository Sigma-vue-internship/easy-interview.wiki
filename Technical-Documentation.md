## Installation and Configuration

To start developing project you have to provide these commands:

Install all necessary modules
`npm i`

To start provide
`npm run dev`

To run tests
`npm run test:unit` || `npm run test:unit file_name`

If you want to check test coverage
`npm run test:coverage`

## Tech Stack

Our project is a reactive single-page application written in **JavaScript**.
For development we used frontend framework **Vue.js 3** with Composition API,
state manager **Pinia** and mockAPI for backend. **TypeScript** was used for types.

Stack of technologies

 The following technology stack was used to develop this project:
  1. **Vue.js 3** Reactive web framework for building user interfaces https://vuejs.org

  2. **Pinia** abstract state manager for Vue.js, like React Redux or NgRx https://pinia.vuejs.org

  3. **MockAPI** is a simple tool that lets you easily mock up APIs, generate
     custom data, and perform operations on it using RESTful interface https://mockapi.io

  4. **Auth0** for user login and registration process https://auth0.com

  5. **TypeScript** for better typisation https://www.typescriptlang.org

  6. **Bootstrap** for fast, responsive layout styling https://getbootstrap.com

  7. **Vite** fast bundler and dev server https://vitejs.dev

  8. **Vitest** a vite-native unit test framework https://vitest.dev

## Auth0 Integration, Login Registration process

If you want to **change integrations settings**, you should go to `main.js` component, inside method createAuth0.

Login and registration were fully provided by **Auth0**. Inside our app we used these Auth0 API methods
for controling user actions:

`auth0.loginWithRedirect();`

`auth0.logout({ returnTo: window.location.origin });`

If you want to change auth0 settings, you have to ask me for credentials and then you can modify Callback URLs, Auth0 Database,
Allowed WebOrigins, Logout URLs ets.

![image](https://user-images.githubusercontent.com/60715161/209638008-c0ed87a1-4d09-46ab-afdf-4744746bc873.png)


Also we used **Auth0 Guards** on navigation, so if content guarder and user is not logged,
user will be redirected to the login form, provided by Auth0 as well:

`{
    path: "/",
    name: "dashboard",
    component: DashboardView,
    beforeEnter: authGuard,
}`

We did not separate our guarded content for every user personally, so every user
has access to EasyInterview data inside mockApi database tables. Also there is no restriction
with registration credentials, so everyone can login and register on their own. 