
## Requirements

We're to use commit `477b2fd091eefa07265925fde9120e18054bada7` from `2022-08-04` as a point in time to start this project.


## Repository Setup

1. Cloned the repo locally using `git clone https://github.com/apache/fineract.git`
2. Using the specific commit: `git reset --hard 477b2fd091eefa07265925fde9120e18054bada7`
3. Create this new repository on github, `fineract-birthday`
4. Set this new repository as the new upstream repository: `git remote set-url origin git@github.com:dylu/fineract-birthday.git`
5. Push the current state to the new repository: `git push`

> Note: Optional step, but seeing as most of the existing workflows from this point in time auto-fail (and in turn, spam any connected emails with Run Failure Notices), I've gone into the settings tab and disabled all actions for the project, for the time being.  (Settings > Actions > General > Disable actions)

## Fineract Backend Server Setup

