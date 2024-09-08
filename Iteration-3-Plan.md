# Iteration 3 Plan

## Goal
Only authenticated users can vote and visitors who want to vote will be redirect to login page

## Milestone
|   Milestones   | Evaluation criteria |
|:---------:|-------------------------|
|     1     | There're navigation for login, logout|
|     2    | Links for login and logout are accessible from all pages.|
|     3     | Visitor will be redirect to login page if they want to vote|
|     4     | Authenticated user can only vote one choice per question|

## Features
1. A visitor must authenticate (login) in order to submit a vote or change his vote(s).
2. An authenticated user gets only 1 vote per poll.
3. A user can change his vote on a poll during the voting period and his new vote replaces his old vote.
4. If a user selects a poll he already voted on, the list of choices shows which choice he/she previously selected. For example, a radio button is selected for his previous choice.
When a user submits a vote there is visual confirmation of his vote, such as a message on the results page “Your vote for xxxx has been recorded”.
5. A visitor can login and logout.
6. A link for “Login” or “Logout” is shown on all web pages


## Acceptance Criteria
1. If user hasn't log in, when he/she try to submit a vote you should be directed to the login page.
2. The radio button remembered user's old vote.
3. There's message when user changed their vote.


## Tasks
[Iteration 3 Project Board](https://github.com/users/yxzuz/projects/1/views/12?layout=board&filterQuery=iteration%3A%22Iteration+3%22)
