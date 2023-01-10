## Git Flow

If you want to start writing code on this project, please follow these rules of git flow:

1. To start creating new feature, or resolve existing bug ets. firstly 
create new issue inside github Issues section with proper description;

2. Set estimation points to this issue and labels;

3. After issue got created you can create branch with proper prefix: `feature/your-branch,`
`bugfix/your-branch, refactor/your-branch, enchancement/your-branch`;

4. To commit your code, add please number of issue in the form of `-m "#99 my commit"`;

5. Also your code should pass all the tests and lints rules, so that the **CI/CD** gates do not fall down.
We set up a CI/CD gate that requires all code changes to be automatically tested before they can be merged.
This helps ensure that changes do not break existing functionality.

6. The last point, if you have not permission to merge code, your code should be reviewed by another developer
and SonarCloud should not argue.


## Installation and Configurations

To start developing project you have to provide these commands:

Clone repo
`git clone https://github.com/Sigma-vue-internship/easy-interview.git`

Install all necessary modules
`npm i`

To start provide
`npm run dev`

To run tests
`npm run test:unit` || `npm run test:unit file_name`

If you want to check test coverage
`npm run test:coverage`

## Deployment

We deployed our app on Netlify with deploy actions, provided by Netlify. If you want to deploy something
please make changes on `develop` branch, and only then merge from `develop` into master branch. To deploy follow these steps:
1. Create PR with your branch to develop;
2. Check if CI doesn't throw errors and after this merge into develop from your branch;
3. Create PR to merge into master from develop, approve changes and merge;

After these 3 steps, changes will be automatically applied. 

## Tech Stack

Our project is a reactive single-page application written in **JavaScript**.
For development we used frontend framework **Vue.js 3** with Composition API,
state manager **Pinia** and mockAPI for backend. **TypeScript** was used for types.

Stack of technologies

 The following technology stack was used to develop this project:
  1. [Vue.js 3](https://vuejs.org) Reactive web framework for building user interfaces

  2. [Pinia](https://pinia.vuejs.org) abstract state manager for Vue.js, like React Redux or NgRx based on Flux pattern.
>The Flux pattern consists of four main components:
>Actions: These are the events that trigger a change in the application state. They are usually triggered by user interactions or external 
>events.
>Dispatcher: This is the central hub that receives actions and dispatches them to the appropriate store.
>Stores: These are the objects that contain the application state and logic. They receive actions from the dispatcher and update their state 
>accordingly.
>Views: These are the visual components of the application that display the data and allow the user to interact with it. They receive updates 
>from the stores and render the updated data to the user.

  3. [MockAPI](https://mockapi.io) is a simple tool that lets you easily mock up APIs, generate
     custom data, and perform operations on it using RESTful interface 

  4. [Auth0](https://auth0.com) for user login and registration process

  5. [TypeScript](https://www.typescriptlang.org) for better typisation 

  6. [Bootstrap](https://getbootstrap.com) for fast, responsive layout styling 

  7. [Vite](https://vitejs.dev) fast bundler and dev server 

  8. [Vitest](https://vitest.dev) a vite-native unit test framework 

## Auth0 Integration, Login Registration process

If you want to **change integrations settings**, you should go to `main.js` component, inside method createAuth0.

Login and registration were fully provided by [Auth0](https://auth0.com). Third party API Auth0 provide following methods
for controling user actions:

`auth0.loginWithRedirect();`

`auth0.logout({ returnTo: window.location.origin });`

If you want to change auth0 settings, you have to ask [developer](https://t.me/piiiip) for credentials and then you can modify Callback URLs, Auth0 Database,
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

## Architecture 

### Main concept
The main **idea** of platform to help developers make interview proccess easy. Our platform created by developers for
other developers(not only), that can interview other developers O_o.

![image](https://user-images.githubusercontent.com/60715161/209701515-08a86cd8-7dcc-40ca-92eb-9b70d25a6de7.png)

Platform consists of these **features**:
* Create an interviewee candidate
* Create questions for interview by categories
* Posibility to delete/edit candidate, question, result 
* Create and start quiz with your set of questions
* Quiz progress bar
* Generate the final result from the answers to the questions
* Posibility to check result in result section, in candidate section
* Dynamic search for questions and candidates
* Statistics provided by Chart.js
* Login/Logout provided by Auth0
* Last result widget
***
### Folder structure
 
**Folders:**
1. `components` contains every Vue.js components and tests, as well as custom components.
2. `dto` contains TS interfaces.
3. `hooks` contains helpers, analogue of mixins in Vue 2.
4. `router` contains router configuration file.
5. `service` contains helpers, that aren't used inside components, such as axiosInstance.
6. `stores` contains every Pinia stores, that are imported inside components.
7. `utils`  contains all utility functions such as formatters. 
8. `views` contains all components, that are used inside router-view(final view of one route). 

![image](https://user-images.githubusercontent.com/60715161/209666873-f67f10ae-1cce-4683-b42d-dc7fe166a72d.png)

### Custom components
#### EasyModal
EasyModal component responsible for open, close modal. You can provide modal body
with default slot.

![Blank diagram](https://user-images.githubusercontent.com/60715161/209649696-68b161a0-2076-41a1-a16a-45bf709f8e28.png)

#### EasyDropdown
EasyDropdown component responsible for searchs that shows founded data arrays.

![Blank diagram2](https://user-images.githubusercontent.com/60715161/209652961-0c6637f1-962c-40f9-aedd-386a98885c34.png)

#### EasySwitch
EasySwitch component emits inside parent 0 or 1 and questionId. It is used inside quiz, but can be 
imported everywhere.

#### Pagination component

![Blank diagram4](https://user-images.githubusercontent.com/60715161/209674542-69717c24-c403-412f-a087-704b77b726f7.png)

Most of these components global, global imports can be added inside `components/common/index.js` file. 

### Add/Edit/Delete Question, Candidate

For these purposes we used modal windows with forms inside modal body.

**Question components**: QuestionForm, QuestionsListView, EasyModal. For the form validations we used Vuelidate library,
the code of which is located in hooks folder, useFormValidator.ts. useFormValidator imported inside question and candidate form components.
Candidate components work the same, but we used 2 way binding with v-model.

![Blank diagram3](https://user-images.githubusercontent.com/60715161/209665036-ce634e01-f3a3-458a-9e2b-828f751c3c49.png)

### Quiz constructor/Result generation
Quiz constructor consists of 3 components: main parent component `QuizConstructorView` that contains fetching data methods for candidates,
results, questions, user interface for interacting with quiz (add, delete questions, answer question, post quiz) and quiz result generation.
There is also logic responsible for separating questions by categories and add all questions from category. These components separated by views
with v-if directive: first view choose candidate, second choose questions, third quiz process of answering questions, that implemented inside
`QuizList` component. Section with candidate choosing alocates inside `CandidateInfo` component.

![IT services - Page 1](https://user-images.githubusercontent.com/60715161/210368631-e74c44b0-490b-4e37-97f2-fb42324f2be5.png)

![QuizConstructor](https://user-images.githubusercontent.com/60715161/209692071-cefb2942-0a2f-498b-81f3-f11cf86153b6.png)

After quiz complition, result will be generated inside postResult and postPercentageResult functions, and user will be redirected to result page.

### Result page
Components that are responsible for result render: `SingleResult`, `CategoryListItem`, `ListItem`. Below you can see props and emits flow of these
components:

![ResultsDiagram](https://user-images.githubusercontent.com/60715161/209842842-99759259-8889-4236-8e00-f28720f7c633.png)


common architecture of app (data flow, main concept)

## Architecture of backend
Database consists of 4 tables:
* questions
* candidates
* results
* candidateResults

We don't have relations much, all tables are static, there only 1 relation one to many - candidates table and result table. One
candidate has many results. Table results contains records with single candidate results array.  
### Entity Diagram

![UML_DB](https://user-images.githubusercontent.com/60715161/209850776-e841b513-5f88-437f-b06d-54dd33b5ddae.png)

### Add endpoint

If you want to add endpoint, or change database structure, you should sign up on [mockAPI](https://mockapi.io) third party API, and ask for credentials 
[developer](https://t.me/piiiip).

## Test coverage

For testing purposes we used [Vitest](https://vitest.dev/), pinia/testing, vue-test-utils. Our project has coverage more than 75%,
if you want maintain code quality and avoid bugs, keep this value on the same level.

![image](https://user-images.githubusercontent.com/60715161/209853867-9a6c5245-b390-4a8f-af1b-41711e208a25.png)
  