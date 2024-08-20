# Final Product
* a working polls application that work according to the requirements and runnable on Windows, Linux, and MacOS.

# Software Process
* Develop using Iterative & Incremental.
* Estimate 1 week per iteration.
* Manage project with git and Github flow.
* Unit testing on each iteration.

# Timeline and Schedule
|   Week    | Major Work and Features |
|:---------:|-------------------------|
|     1     | Learn fundamentals of creating a web application using Django. |
|           | App displays a list of recent poll questions. |
|           | Detail page for each poll question displays the question and a list of choices.|
|           | Visitor can choose a poll question and submit a "vote" on it. His/her selection is counted toward the total.|
|           | The poll questions, responses, and vote count are saved in a database.|
|           | A UML class diagram of the domain model is added to project wiki. |
|     2     | Apply page styling using CSS. |
|           | Separate sensitive configuration data from source code.|
|           | Each poll may have an end date that is the final date for submitting a choice. |
|           | Improved Navigation. Can navigate between pages without voting and without using the browser "back" button. |
|           | Unit tests and code coverage are run automatically when new code is pushed to Github. |
|     3     | Add authentication in order to vote. A visitor must authenticate ("log in") to submit a choice. |
|           | An authenticated user can view and change his/her previous "vote". |
|           | Unauthenticated visitors can view polls and results, but cannot vote. |
|     4     | Create data fixtures to initialize users and polls data.|
|           | Ensure application is runnable on different operating systems. |
|           | Create and test installation instructions. |
|           | Review, document, and cleanup all code. |

# Milestone for each iteration'

| Iteration | Milestone |
|:---------:|-----------|
|     1     | Application displays a list of active poll questions and detail pages with the choices available for each question. |
|           | A visitor can select and submit a choice ("vote") for a poll question. |
|           | Application correctly shows total "votes" for each choice in each poll. The results are persistent across app restarts. |
|           | Domain model established and recorded in wiki as a UML diagram. |
|     2     | Navigation links allow access to any page without using browser "back" button. |
|           | A visitor can view poll results without voting. |
|           | Sensitive configuration parameters and secret can be modified without changing the source code. |
|     3     | Revised domain class model that includes User and Votes owned by a User is recorded on the wiki. |
|           | Username-password authentication works. |
|           | Users are required to authenticate in order to vote. |
|     4     | Application runs on platforms meeting the software requrements. |
|           | Installation includes data to easily create initial user credentials and poll questions. |


# Tools
* Language : Python
* Framework : Django
* IDE : VS Code