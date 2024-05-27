# Branching Guidelines

* Create separate branches for features, bug fixes, spikes, etc.
* Label branches with corresponding webapp + type (feature, bugfix, etc.) + name of feature

* * Ex. shopper-app/feature/signup, vendor-app/bugfix/submitbutton



* Create pull request

* * Check the box to 'Delete source branch'
* * Make sure not to Squash commits


Have at least 1 other member review code before merging with main


# Commit Guidelines

* Link issue to merge request in commit message

* * Ex. $ git commit -m "Ref #xxx commit message"


xxx being the issue number
https://docs.gitlab.com/ee/user/project/issues/crosslinking_issues.html




# Naming Conventions

* camelCase for variables
* PascalCase for components