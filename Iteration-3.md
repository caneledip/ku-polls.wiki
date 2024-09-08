# Goal
Adding authentication to the app. User can not vote unless they are logged in. User can change their previous vote to new choice, if the polls is available for vote.

# Milestone
1. Polls needed authentication for voting.
2. User can change their previous vote.
3. User can not change their previous vote, if it outside of polls' voting period.
4. Visitor can login/logged out from any page.
5. When submitted a vote, a descriptive message is display

# Features
1. New model classes to implement the new Domain Model.

2. Use Django’s built-in authentication “app” for user management and authentication.

3. Use the Django [Messages Middleware](https://cpske.github.io/ISP/django/messages-framework) to display messages on pages.

4. Use messages for Feature #5 above (confirmation message after vote submitted).

5. Log important using python logging

6. Add these 3 demo users to database.

7. Data Fixtures Create 2 data files. One file for polls questions, one file for user data.
```
cmd> python manage.py dumpdata --indent=2 -o data/polls-v3.json polls 
cmd> python manage.py dumpdata --indent=2 -o data/users.json auth.user
```