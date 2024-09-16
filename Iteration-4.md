# Goal
Get feedback from peer review, and fix it all. After closing all issues, the code will be in v1.0.0 release.

# Milestone
1. Polls has good navigation
2. All feature from early iteration work properly.
3. Polls improve UI, make it easier to read.
4. All issues from peer review is fixed.
5. Log important event with descriptive message.
6. Clean up code with flake8 and flake8-docstrings

# Features
1. New adjustment in css style give result page a better readability.

2. Log important using python logging

3. Data Fixtures to create 3 data files. For polls questions, votes and one file for user data.
```
cmd> python manage.py dumpdata --indent=2 -o data/polls-v4.json polls.question polls.choice
cmd> python manage.py dumpdata --indent=2 -o data/votes-v4.json polls.vote
cmd> python manage.py dumpdata --indent=2 -o data/users.json auth.user
```

4. Code has been clean with flake8 and flake8-docstrings