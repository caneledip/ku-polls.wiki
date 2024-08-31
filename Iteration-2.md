# Goal
1. Polls have new feature to set the period the polls will be available to vote.
2. Polls have been modified to improve poor encapsulation in view
3. The configuration file is separate from code

# Milestone
1. Polls has working method is_published and can_vote
2. View is modified to use 2 new method
3. Configuration is externalize

# Features
1. Polls have end date attribute that is null by default
2. User can not vote on polls after it end date
3. Redirect user to polls index in case user enter the polls that is not available to be vote.

# Acceptance Criteria
1. end_date is allow to be null value
2. Configuration has been externalize