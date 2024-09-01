# Iteration 2 Plan

## Goal
The navigations are easier and visitor can only vote one time, page redirects when necessary (cannot vote, polls haven't been published yet).

## Milestone
|   Milestones   | Evaluation criteria |
|:---------:|-------------------------|
|     1     | Base URL redirects to /polls.|
|     2    | Visitor cannot vote on closed poll.|
|     3    | Visitor can navigate through pages by "Back to index", "Voting Results", and "Results".|
|     4    | Visitors can access Voting Results through index without voting.|

## Features
1. Visitor cannot access closed poll (passed end date).
2. Visitor can only vote once.
3. The page will redirect if visitor tries to access closed polls or polls that haven't been published yet.
4. Visitor can leave pub_date blank, end_date.

## Acceptance Criteria
1. Visitors can see voting results on index.
2. User can vote polls that don't exceed end_date and is already published.

## Tasks
[Iteration 2 Project Board](https://github.com/users/yxzuz/projects/1/views/3?groupedBy%5BcolumnId%5D=)
