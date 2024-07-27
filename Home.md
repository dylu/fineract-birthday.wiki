### _Note: This is a personal project, please do not use/clone/etc._

***

# Background

This is a personal project, trying to add a new API to the Fineract library, to simulate populating a dashboard showing all savings accounts for clients with a given birthday.

The goal here is to be able to add a new API to a medium-sized Java API layer, and document the process along the way.


# Setup

## Requirements

We're to use commit `477b2fd091eefa07265925fde9120e18054bada7` from `2022-08-04` as a point in time to start this project.


## Repository Setup

1. Cloned the repo locally using `git clone https://github.com/apache/fineract.git`
2. Using the specific commit: `git reset --hard 477b2fd091eefa07265925fde9120e18054bada7`
3. Create this new repository on github, `fineract-birthday`
4. Set this new repository as the new upstream repository: `git remote set-url origin git@github.com:dylu/fineract-birthday.git`
5. Push the current state to the new repository: `git push`

## Fineract Backend Server Setup


