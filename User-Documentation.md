# Intro
[Easy interview](https://easy-interview.netlify.app) is an application created by developers for developers. Main idea of our application is to make the interview process easier and faster.  You no longer need to improvise with questions during interviews. Now you can prepare and structure a list of the necessary questions and answers in advance.  
Also, at any time, you can refresh the candidate's memory or his interview results.  Since all the information is well structured, it will take only a few minutes to find the right one
# Registration
For using this app [registration](https://dev-epuimnxm.us.auth0.com/u/login?state=hKFo2SB1VXA1XzFYa2RRMFNIMUlFYkFmVEppRU5GNjQ0ZFJNNqFur3VuaXZlcnNhbC1sb2dpbqN0aWTZIExaR1k3TDJ1UHN4YTAxRGdpUUwwZjZmekkyamVIZDY2o2NpZNkgMHpKYTVhS0QxT244SW9GOUVjMEVtVGlIMXJlaURnQ0Q) is required. Click the Log In button in the upper right corner of the screen.

![login jpeg](https://user-images.githubusercontent.com/115620222/209942391-c45e98b5-9ce4-4693-b995-c02101cdaff3.jpg)

Next, In the form that appears, select Sign Up(1), or continue with Google (2).

![auth0](https://user-images.githubusercontent.com/115620222/209943093-bbd38e6e-8d81-49d9-bfdc-1bc337dcc2ea.jpg)

There are 2 options. First - enter the login, come up with a password and click button continue. Second - continue via Google with redirection to accounts google. Then log in with your google account is needed.

> **Pay attention**, your password must contain:
> 1.  At least 8 characters
> 2.  At least 3 of the following:
> >  * Lower case letters (a-z)
> >  * Upper case letters (A-Z)
> >  * Numbers (0-9)
> >  * Special characters (e.g. !@#$%^&*)


Next step, the application will ask for access to your profile and email address. This is necessary to be able to identify you in the future. Continue by press button accept.

![image](https://user-images.githubusercontent.com/115620222/209969113-6ce49cb8-dce0-4dd2-b478-647242c09ef9.png)

Registration finished. Now it is possible to login with chosen email and password.

# Functionality
Sketched an application, it looks like this:

![appStructure](https://user-images.githubusercontent.com/115620222/209948167-664cdfb4-dd8c-4365-a453-acbb0b075dd8.png)

For quickly move through the application, there are added main links to the navigation. Navigation button located here:

![nav](https://user-images.githubusercontent.com/115620222/209949289-1686ab67-29d1-489f-96ab-a794b5039588.jpg)

Click by navigation button and drop-down menu with active links will appeared on the right side of the screen.

![image](https://user-images.githubusercontent.com/115620222/209949390-787bbbb1-ee64-4725-9b5c-4de6e501cde2.png)

## Candidates
In [candidates section](https://easy-interview.netlify.app/candidates?page=1) is displayed the list of all candidates that exist in the application. Also here is possible to add new candidates. In case of problems, read how [add candidate](https://github.com/Sigma-vue-internship/easy-interview/wiki/User-Documentation#how-to-add-candidate).

![image](https://user-images.githubusercontent.com/115620222/209949659-3163b1e7-3d18-4534-95f2-3c46dc6a86d9.png)

Click on the card with the needed candidate, app will be redirect to his page. It is possible to go to the candidate's LinkedIn page. The link in the profile is active. Only here there is a possibility to edit the information about candidate or delete the candidate's profile. In case of problems, read how [edit](https://github.com/Sigma-vue-internship/easy-interview/wiki/User-Documentation#how-to-edit-candidate) or [delete](https://github.com/Sigma-vue-internship/easy-interview/wiki/User-Documentation#how-to-delete-candidate) candidate.

![image](https://user-images.githubusercontent.com/115620222/209949740-4137a3bb-1fc6-44bd-94c6-b025289fd128.png)

It is also possible to go to the full quiz result or delete it. In case of problems, read how to do it [here](https://github.com/Sigma-vue-internship/easy-interview/wiki/_new#how-to-create-and-pass-quiz).

## Questions
In [questions section](https://easy-interview.netlify.app/questions), all questions are group by category. In the right corner of each category, is displayed questions quantity that belong to category.

![image](https://user-images.githubusercontent.com/115620222/209949838-90c0915d-a377-44c3-b424-512875e3d6cd.png)

For displaying list of questions, click on chosen category. After redirect it will be possible to add new questions and edit or delete existing ones. In case of problems, read how to [add](https://github.com/Sigma-vue-internship/easy-interview/wiki/User-Documentation#how-to-add-questions) , [edit](https://github.com/Sigma-vue-internship/easy-interview/wiki/User-Documentation#how-to-edit-question), [delete](https://github.com/Sigma-vue-internship/easy-interview/wiki/User-Documentation#how-to-delete-questions) questions.

![image](https://user-images.githubusercontent.com/115620222/209950183-7697a277-0aa0-454f-9c4b-caf779a2b643.png)

> Note: if there is no category you need in the list of categories, please contact [developer](https://t.me/IraShumak).

## Create quiz/ Pass quiz
If candidate and questions are already created in the app, it is possible start quiz creating. This is exactly what this application was created for. All questions are grouped by category, which makes the quiz process more convenient. All marked (correct or not) answers will be displayed in real time in the progress bar. The overall progress of the quiz will also be displayed there.  After saving the quiz, all this information will be available for viewing. In case of problems, read how to create quizzes [here](https://github.com/Sigma-vue-internship/easy-interview/wiki/User-Documentation#how-to-create-and-pass-quiz).

![image](https://user-images.githubusercontent.com/115620222/209950897-4761452c-1ee8-4c17-9368-5d3b0dc420e4.png)

## Results
On the [results](https://easy-interview.netlify.app/results) page, are located all the results that are available in the application.
> Important. The results are group by candidate. So, to view the results, first is needed to select a candidate from the drop-down list.

![image](https://user-images.githubusercontent.com/115620222/209950996-974c5f62-0648-4fb1-9b54-c380bd2c41d7.png)

Further from this page is available redirect the single quiz result page. Where full quiz information will be displayed. Also, will be included feedback from the creator of quiz. By clicking on the candidate's avatar, app will be redirected to his profile. 

For checking the detailed result with all answers, it is needed click Detailed Result button (1). There, the questions are grouped by category. In order to open all categories at once, just click Show All (2). It is also possible to print the result by clicking Print (3).

![singleResult](https://user-images.githubusercontent.com/115620222/209951830-d5399d43-5786-4b72-8042-2d4c82cf0faa.jpg)

## Last result
On [this page](https://easy-interview.netlify.app/lastresult), always displayed the result of the last quiz that was passed in the application. 

![image](https://user-images.githubusercontent.com/115620222/209952077-74195fc5-7351-49b2-8774-5e3f8ea36bcc.png)

## Statistic
In the [statistic](https://easy-interview.netlify.app/statistics) are available 2 sections. The first is called results. These are the top 10 best results of all that have been passed in the app. The percentage of correct answers is also attached. 

![image](https://user-images.githubusercontent.com/115620222/209952162-3994e8f3-edb6-4544-868b-2934d2aff258.png)

In the questions tab, displayed statistic of questions created in the application. Questions are segregated by category and displayed their ratio in all questions quantity. 

![image](https://user-images.githubusercontent.com/115620222/209952257-a7314eb1-f23b-478b-9dbe-6810930ac150.png)

# Use Cases
## How to add Questions?
In [questions section](https://easy-interview.netlify.app/questions), after redirecting to a single category, is possible to add new questions. Click on the button add a question in the upper right corner. 

![addQuestion](https://user-images.githubusercontent.com/115620222/209952509-55c65b88-20b1-4962-94de-e00fea635857.jpg)

Next, will be displayed form. For adding new question all fields must be filled.

![image](https://user-images.githubusercontent.com/115620222/209952559-a2243117-0203-420f-9779-7973e4524b52.png)

* Title - the question itself, the least required number of characters is 5, the largest is 50.
* Max Point - the number of points for which is evaluated the question. 1 point - when needed answer is yes or no, 5 points - when needed answer is detailed). Answer options in quiz will be formed according to the question points.
For questions in which the max point is set to 1, the answer options in the quiz will look like this:

![image](https://user-images.githubusercontent.com/115620222/209952681-6a6b8d3e-c96a-4782-b637-ef200263f855.png)

Answers to questions with 5 points will look like this:

![image](https://user-images.githubusercontent.com/115620222/209952714-4f1da6fa-bed4-40be-81ac-e7400c288339.png)

* Category - it is needed to select a category for the question from the drop-down list.
* Answer - the answer to the question. This is a kind of hint for the one who conducts the quiz. The least required number of characters is 5, the largest is 250.
After filling in all the fields, press the Submit button. Now the question will be displayed in the category that was chosen when created it.
> If you suddenly change your mind about creating a question, you can click on the gray cross in the upper right corner of this window at any time.

## How to edit Question?
In order to edit a question, it is needed to go to the category to which it belongs. Then find the question there and click on the green pencil in the lower right corner.

![editQuestion](https://user-images.githubusercontent.com/115620222/209953439-bd37a7db-6481-4de7-9e82-eec6a2425fe2.jpg)

Next, will be displayed form that will contain all the information about the selected question. 

![image](https://user-images.githubusercontent.com/115620222/209953740-0de39f27-1805-4cfa-9c3d-c68f44dc4e64.png)

It is possible to change any field. The following restrictions must be observed when editing questions:
* Title - the question itself, the least required number of characters is 5, the largest is 50.
* Max Point - the number of points for which is evaluated the question. 1 point - when needed answer is yes or no, 5 points - when needed answer is detailed). Answer options in quiz will be formed according to the question points.
For questions in which the max point is set to 1, the answer options in the quiz will look like this: 

![image](https://user-images.githubusercontent.com/115620222/209952681-6a6b8d3e-c96a-4782-b637-ef200263f855.png)

Answers to questions with 5 points will look like this:

![image](https://user-images.githubusercontent.com/115620222/209952714-4f1da6fa-bed4-40be-81ac-e7400c288339.png) 

* Category - it is needed to select a category for the question from the drop-down list.
* Answer - the answer to the question. This is a kind of hint for the one who conducts the quiz. The least required number of characters is 5, the largest is 250.

After making changes, if everything is ready, click the Submit button. The edited version will now appear in the list of questions.
> If you suddenly change your mind about creating a question, you can click on the gray cross in the upper right corner of this window at any time.

## How to delete Questions?
In order to edit a question, it is needed to go to the category to which it belongs. Then find the question there and click on the red basket in the lower right corner.

![deleteQuestion](https://user-images.githubusercontent.com/115620222/209954148-f9efab29-bf15-4d74-933f-a88190c49211.jpg)

Next, will be displayed form in which is needed to accept or cancel the deletion of the question.

![image](https://user-images.githubusercontent.com/115620222/209954242-5d392e90-a995-452f-adb0-f2fecbac66a5.png)

In order to delete, press the Delete button, to cancel the action - the cross in the upper right corner.

## How to add Candidate?
In order to add a new candidate, it is needed to go to the [candidate's section](https://easy-interview.netlify.app/candidates?page=1). Next, click on the icon in the upper right corner. 

![addcandidate](https://user-images.githubusercontent.com/115620222/209954496-3c7113c3-cd7d-46b0-baa4-e38fc2f86dea.png)

Next, will be displayed form in which is needed to fill in the position, username and feedback fields. Otherwise, it will not be able to add a candidate.

![image](https://user-images.githubusercontent.com/115620222/209954573-6ac5e685-226c-4fdc-b513-2deb5a7bdc75.png)

* Position – the position for which the candidate applies.  The least required number of characters is 5, the largest is 50.
* Username – name and surname of the candidate. The least required number of characters is 5, the largest is 50.
* LinkedIn – link to the candidate's LinkedIn profile.
* Avatar – link to the photo.
* Feedback – a small feedback or note about the candidate. The least required number of characters is 5, the largest is 250.
After filling in all the fields, press the Add button. Done. Now this person can be found in the list of candidates.
> If you suddenly change your mind about creating a question, you can click on the gray cross in the upper right corner of this window at any time.

## How to edit Candidate?
Edit candidate's data is available only on his page. In the [candidate's section](https://easy-interview.netlify.app/candidates?page=1), select the one whose information need changes. Click on the card and app will redirected to his profile. Next, click on a green pencil next to candidate's name.

![editcandidate](https://user-images.githubusercontent.com/115620222/209955105-8ef57039-9d70-4f9c-87be-9d7e74bda1bd.jpg)

Next, will be displayed form that will contain all the information about selected candidate. 

![image](https://user-images.githubusercontent.com/115620222/209955189-3171c3eb-ee8b-4a8c-b132-038c9651dbe6.png)

It is possible to change any field. The following restrictions must be observed when editing information:
* Position – the position for which the candidate applies. The least required number of characters is 5, the largest is 50.
* Username – name and surname of the candidate. The least required number of characters is 5, the largest is 50.
* LinkedIn – link to the candidate's LinkedIn profile.
* Avatar – link to the photo.
* Feedback – a small feedback or note about the candidate. The least required number of characters is 5, the largest is 250.

After filling in all the fields, press the Add button. Done. Now in profile you will see edited information.
> If you suddenly change your mind about creating a question, you can click on the gray cross in the upper right corner of this window at any time.

## How to delete Candidate?
Deletion candidate's data is available only on his page. In the [candidate's section](https://easy-interview.netlify.app/candidates?page=1), select the one whose information need to be deleted. Click on the card and app will redirected to his profile. Next, click on a red basket next to candidate's name.

> Before deleting candidate, make sure that you delete his quiz results. Otherwise you won't be able to delete candidate.

![deletecandidate](https://user-images.githubusercontent.com/115620222/209955303-2dc5b9f8-96b4-4355-bf2c-333a99990e72.jpg)

Next, will be displayed form in which is needed to accept or cancel the deletion of the candidate.

![image](https://user-images.githubusercontent.com/115620222/209955351-dc20f7d8-513f-46bf-87d3-fc8238f60e8f.png)

In order to delete, press the Delete button, to cancel the action - the cross in the upper right corner.

## How to create and pass Quiz?
In order to [create a quiz](https://easy-interview.netlify.app/constructor), click on the Create Quiz icon in the main menu. Which looks like this:

![image 11](https://user-images.githubusercontent.com/115620222/209962799-ffe77778-248e-4edc-b3d7-2827249a51ce.png)

Next, app will be redirected to the creating quiz page. The first thing that will displayed is the candidate selection screen.

![image](https://user-images.githubusercontent.com/115620222/209962860-d5b4d4f1-f186-4990-84b9-dc8d28de2c52.png)

Start typing a name in the input field and a drop-down menu will appear with a list of candidates that match input text.

![image](https://user-images.githubusercontent.com/115620222/209962901-b3749f4e-1b4e-4e36-8f3a-cd269066733e.png)

Click on the selected candidate from the drop-down list. And then the selected candidate will appear below the input field.
> **Pay attention.** There is a limit of 3 results for each candidate. That is, if the candidate has already taken 3 quizzes, you will not be able to create a new one for him until you delete one of the previous ones.

![image](https://user-images.githubusercontent.com/115620222/209962987-6d37fdc8-577f-4c22-9829-2c6a6e7aed20.png)

Now press the Next step button. Next, will displayed quiz creation screen. Here it is needed to choose the questions that will use in interview with the candidate.

![image](https://user-images.githubusercontent.com/115620222/209963058-76cf7923-93a9-4542-8563-f647c776728b.png)

All questions are grouped by category. After clicking on the input field, a drop-down list will appear in which select the category you are interested in.

![image](https://user-images.githubusercontent.com/115620222/209963099-c7229a5f-aaa7-4610-be90-19d19237cfcf.png)

After selecting a category, will displayed the entire list of questions that belong to it. By clicking on the green plus question will add to the quiz.

![Group 4](https://user-images.githubusercontent.com/115620222/209963253-96c5afb4-e357-4cc3-acbc-1dbc72d88cce.png)

Now on screen are displayed 2 lists: 
* Choose Question - which contains all the questions in the selected category 
* Question List - a list of the questions that already chosen for the quiz.

![image](https://user-images.githubusercontent.com/115620222/209963461-719b89fa-f316-4ca1-af09-d0a4775729d1.png)

In order to select all questions from a category at once, just click the Add all button.

![Group 5](https://user-images.githubusercontent.com/115620222/209963577-2c500f81-9dc9-4852-a83b-e2c45e18932f.png)

If an extra question was added to the questions list, it can be deleted by clicking on the red minus next to the question.

![Group 6](https://user-images.githubusercontent.com/115620222/209963698-c9ef52f5-38d2-43bf-b864-d038b2c1a972.png)

There is no limit on the number of questions for the quiz. The only limitation is the number of created questions in the application. So, having chosen a sufficient number of questions, quiz will look something like this:

![image](https://user-images.githubusercontent.com/115620222/209964111-70f427e6-1ae7-484c-92af-5821c39a4f5e.png)

At the top, is able real-time statistics. The following are questions sorted by category. By click on a category, list of questions will open.
In the questions, the text of the question, the answer, as well as the fields in which should mark the candidate's answers are displayed. There are two options for the field (depends on the points entered when question was created).
First, if short answer required, like yes/no or true/false.

![image](https://user-images.githubusercontent.com/115620222/209952681-6a6b8d3e-c96a-4782-b637-ef200263f855.png)

And second if the required answer is expanded.

![image](https://user-images.githubusercontent.com/115620222/209952714-4f1da6fa-bed4-40be-81ac-e7400c288339.png) 

After marking the answer, the selected variant will be highlighted and the question will be included in the statistics.

![image](https://user-images.githubusercontent.com/115620222/209964332-41adb478-4386-4ac8-8628-846fa9d7d87b.png)

When all the questions are marked and progress reaches 100%, button save the quiz is available.

![image](https://user-images.githubusercontent.com/115620222/209964548-5beb16d8-add1-4460-b309-8922dd7775e4.png)

> **Important.** You will not be able to save the quiz if you do not mark all the questions from list.

After clicking the save quiz button, app will be redirected to the page with the result.

## How to delete Quiz?
Deletion of candidate's results Is able on his page. In the candidates section, select the one from which quiz deletion is needed. Click on the card and go to its page.

![Group 7](https://user-images.githubusercontent.com/115620222/209966088-4fb0599f-1e8e-4603-8f54-d96ce943dcd7.png)

Next, in the quiz results section, select the quiz for delete. Quizzes can be viewed clicking on the green arrow. And deleted by clicking on the red basket. No confirmation is required here, deletion occurs immediately after clicking.

## How can I add new Category?
In order to add a new category for questions, please write to the [developer](https://t.me/IraShumak).

## How can I find candidate/category?
In order to make the information more accessible, is added the ability to search by application. The search field is located in the header and will be displayed on every page of the application. 

![Group 8](https://user-images.githubusercontent.com/115620222/209967619-6d2a9d4f-015c-4318-8fb6-502b8af2bf3c.png)

As you type, matching results will appear. The more precise the query, the more specific the type of result will got. Next, select a result from the drop-down list and click on it. And you will be redirected to the selected application page.

![image](https://user-images.githubusercontent.com/115620222/209967691-1af697a2-9b17-470a-aad5-c7451a803d19.png)

By default, search is available by candidates and categories.
However, filters are also available. By click on the green filter, a menu will appear to the right of the search field. Here search settings can be switched for search only by candidates or questions. Just click on the selected switch.

![image](https://user-images.githubusercontent.com/115620222/209967779-9f020150-b921-4f9a-a474-38e9a8fce89d.png)

In this form, only candidates will be given to us during the search

![image](https://user-images.githubusercontent.com/115620222/209967821-4c349e30-4804-4323-8f55-c6e9f25f3510.png)

And in this form only categories will be available to you when searching

![image](https://user-images.githubusercontent.com/115620222/209967861-0fd6e524-793d-42ab-beed-021fc5077482.png)

## What to do if I still have questions?
If you have any questions or find any bug, feel free to write to the [developer](https://t.me/IraShumak).




