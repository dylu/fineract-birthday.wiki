
## Requirements

We're to use commit `477b2fd091eefa07265925fde9120e18054bada7` from `2022-08-04` as a point in time to start this project.


## Repository Setup

1. Cloned the repo locally using `git clone https://github.com/apache/fineract.git`
2. Using the specific commit: `git reset --hard 477b2fd091eefa07265925fde9120e18054bada7`
3. Create this new repository on github, `fineract-birthday`
4. Set this new repository as the new upstream repository: `git remote set-url origin git@github.com:dylu/fineract-birthday.git`
5. Push the current state to the new repository: `git push`

> Note: Optional step, but seeing as most of the existing workflows from this point in time auto-fail (and in turn, spam any connected emails with Run Failure Notices), I've gone into the settings tab and disabled all actions for the project, for the time being.  (Settings > Actions > General > Disable actions)

## Fineract Local Installation

Following the README instructions, section '[How to run using Docker and docker-compose](https://github.com/apache/fineract/tree/477b2fd091eefa07265925fde9120e18054bada7#instructions-how-to-run-using-docker-and-docker-compose)'

Troubleshooting / Additional Comments:

- Resolve Build Issues
  - Mainly: `org.gradle.internal.resolve.ModuleVersionNotFoundException: Could not find com.burgstaller:okhttp-digest:1.10.`
  - Builds were failing due to changes in library dependencies; commented out the offending libraries, as with how this issue was [addressed in live](https://github.com/apache/fineract/commit/602ad4e95363865b9ac63a3f5f0f77d631185997)
- Docker has since updated their calls from `docker-compose up` to `docker compose up`
- Web frontend is packaged within the same repo, supposedly could be accessed as so: `docker compose -f docker-compose-community-app.yml up`
  - Issues with Apple Silicon compatibility, and haven't been updated in years:
    - `community-app The requested image's platform (linux/amd64) does not match the detected host platform (linux/arm64/v8)`
    - Dockerhub [link to image target](https://hub.docker.com/layers/openmf/community-app/latest/images/sha256-496b60a51f28e7a88fe00dbc2a8837af5e1fabcb71c7257fba9ce87878403897?context=explore)

