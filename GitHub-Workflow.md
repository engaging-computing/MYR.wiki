# THIS PAGE IS A WORK IN PROGRESS  
If something seems wrong or doesn't make sense, I'm sorry. --Jason

***

MYR has two main GitHub branches. These are master and dev. Both are restricted to only allow commits via approved pull requests.
* Master is the current source code for MYR. It has gone through testing and is fully functional. It is deployed to [learnmyr.org](https://learnmyr.org)
* Dev is the source code that is currently undergoing final tests. It is deployed to [dev.learnmyr.org](https://dev.learnmyr.org).

# Getting Started  
1. Visit [github.com/isenseDev/MYR](https://github.com/isenseDev/MYR). In the top right corner, click "Fork" and follow the directions.
1. On your computer, run the following commands. (This requires git to be installed.)
```
git clone https://github.com/[your-username]/MYR.git  
cd MYR  
git remote add upstream https://github.com/isenseDev/MYR.git
```

# Submitting Code
1. Ensure that your code is committed and pushed to your repo.
1. Create a pull request at [github.com/isenseDev/MYR/pulls](https://github.com/isenseDev/MYR/pulls).
1. If there is a yellow prompt to create a pull request from your fork, click that button. Otherwise, click the button that says "New pull request".
1. Ensure that you are pulling from the correct branch on your fork into the dev branch of the isenseDev/MYR base repository. 
1. Create a title that is informative to your changes. If you need to explain more than you can in the title, make comments in the description.
1. Request a review from members of the MYR team.
1. Add the pull request to the MYR project on the sidebar.
1. Add any appropriate labels.
1. Add the pull request to the MYR project.
1. Resolve any merge conflicts.
1. Click the button at the bottom to create a pull request.

# Approving a Pull Request into Dev
1. Look at the files changed to see if there are any obvious issues.
1. Pull the changes to your local repository to check for errors.
```
git remote add [username] https://github.com/[username]/MYR.git
git fetch [username]
git checkout [username]/[branch-name]
```
1. Run the code and test it.
1. Click the review changes in the top right corner.
1. If you had issues, click request changes. If it worked, click approve.
1. Create a comment explaining what you found and what system you tested it on.
1. If the changes are ready to be merged into dev, click "merge changes" at the bottom of the screen.
1. The lead developer or his/her designee will deploy the changes to [dev.learnmyr.org](https://dev.learnmyr.org).

# Approving a Pull Request into Master
Pulls into master will be approved by either the lead MYR developer or his/her designee.
1. The MYR team will all test the code at [dev.learnmyr.org](https://dev.learnmyr.org).
1. After the team has tested the new code, they will each add a comment to the pull request stating so.
this needs work
1. Look at the files changed to see if there are any obvious issues.
1. Pull the changes to your local repository to check for errors.
1. Run the code and test it.
1. Click the review changes in the top right corner.
1. If you had issues, click request changes. If it worked, click approve.
1. Create a comment explaining what you found and what system you tested it on.
1. If the changes are ready to be merged into dev, click "merge changes" at the bottom of the screen.
