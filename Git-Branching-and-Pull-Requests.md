# Git Branching
[`dev`](https://github.com/QuantumRangers-SE-Team-10/lasertech-backend/tree/dev) is the default branch for the project and the one you start in when you clone the project.

For contributing, [`main`](https://github.com/QuantumRangers-SE-Team-10/lasertech-backend/tree/main) is not too important, but it is the version of the project that will be deployed on heroku. All changes on dev will be merged into main when we want to update the deployment.

### Feature Branches
To keep things clean so you won't have conflicts with other people working on the project, you can make your own branch to do work on.

`git checkout -b my_feature` creates your new branch and moves you to it.

`git push -u origin my_feature` creates the branch on GitHub.