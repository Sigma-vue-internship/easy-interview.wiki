If you want to **change integrations settings**, you should go main.js component, inside method createAuth0.

Login and registration were fully provided by **Auth0**. Inside our app we used these Auth0 API methods
for controling user actions:

`const auth0 = useAuth0();`

`const isUserAuthenticated = auth0.isAuthenticated;`

`function login() {`
  `auth0.loginWithRedirect();`
`}`

`function logoutUser() {`
  `auth0.logout({ returnTo: window.location.origin });`
`}`

Also we used **Auth0 Guards** on navigation, so if content guarder and user is not logged,
user will be redirected to the login form, provided by Auth0 as well:

`{`
      `path: "/",`
      `name: "dashboard",`
      `component: DashboardView,`
      `beforeEnter: authGuard,`
`}`

We did not separate our guarded content for every user personally, so every user
has access to EasyInterview data inside mockApi database tables. Also there is no restriction
with registration credentials, so everyone can login and register on their own. 