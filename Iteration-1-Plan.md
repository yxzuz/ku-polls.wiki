# Iteration 1 Plan

## Goal
Visitors can vote and see the voting results. Admin can add and modify poll questions and choices.

## Milestone
|   Milestones   | Evaluation criteria |
|:---------:|-------------------------|
|     1     | The application displays a list of active poll questions and detail pages with the choices available for each question. |
|     2    | A visitor can select and submit a choice ("vote") for a poll question.|
|     3    | The application correctly shows the total "votes" for each choice in each poll. The results are persistent across app restarts.|


## Features
1. Display a list of poll questions with multiple choices.
2. Visiter can select a poll question and select (“vote”) for a choice. His vote is added to the total for that choice.
3. Visitors can see the total votes for each choice in a poll.
4. Each poll has a publication date (start date) & is visible only on or after this date.
5. The admin interface can add or change Poll questions and choices.

## Acceptance Criteria
1. When visitors vote, the voting results also update.
2. The program will tell the user to vote if they don't select a choice but try to submit a vote.
3. Admin can change question contents and choices or delete them
4. Only the most recent question in the database (excluding future scheduled questions) is available for voting.

## Tasks
[Iteration 1 Project Board](https://github.com/users/yxzuz/projects/1/views/1)
