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