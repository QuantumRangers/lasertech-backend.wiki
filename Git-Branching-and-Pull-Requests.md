# Git Branching
[`dev`](https://github.com/QuantumRangers-SE-Team-10/lasertech-backend/tree/dev) is the default branch for the project and the one you start in when you clone the project.

For contributing, [`main`](https://github.com/QuantumRangers-SE-Team-10/lasertech-backend/tree/main) is not too important, but it is the version of the project that will be deployed on heroku. All changes on dev will be merged into main when we want to update the deployment.

### Feature Branches
To keep things clean so you won't have conflicts with other people working on the project, you can make your own branch to do work on.

`git checkout -b my_feature` creates your new branch and moves you to it.

`git push -u origin my_feature` creates the branch on GitHub.

# Pull Requests
A request to merge your feature branch into the dev branch. You can add a pull request ([/pulls](https://github.com/QuantumRangers-SE-Team-10/lasertech-backend/pulls)) and select your branch to merge into dev.

<img width="481" alt="Screenshot 2024-02-01 at 14 47 22" src="https://github.com/QuantumRangers-SE-Team-10/lasertech-backend/assets/55371720/be7cbe36-0548-48f0-b4d6-90958870f451">

After adding a PR and a title/description, You can request one person to 'Review' your Pull Request and add them as an assignee.

<img width="315" alt="Screenshot 2024-02-01 at 14 49 27" src="https://github.com/QuantumRangers-SE-Team-10/lasertech-backend/assets/55371720/b65b5120-d291-4235-9f83-b4658c17cd91">

### Code Review

The code reviewer will look through the code and offer any suggestions. After any discussion the author can make changes and send it back to the reviewer for approval.

For our project, any person can be a code reviewer. It's mostly just up to who is familiar with that area (don't need to be an expert, that's the author) and available.

Once the PR is approved, the reviewer will merge it into dev through the GitHub UI. As long as there is no warning for a merge conflict, it's pretty much just 1 click.