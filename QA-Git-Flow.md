Summary
While developing automation scripts, QA team is facing merge conflicts which are hard to resolve. To reduce the conflict, the first step is to introduce branch, merge request (gitlab) into practice.

Using master branch for integration and testing.
Create branches base on JIRA story for developing scripts.
Use Merge Request / Pull Request to review and merge code.
Branch Naming Convension
The advantages of consistent branch names is obvious.

Category branches by prefix automation
Include JIRA story key and a short description to quickly locate the story and get the purpose of the branch.
Furthermore, after moving from Gitlab to Github Enterprise, the branches can be automatically tracked in confluence, as well as commits if they contains the story key.
automation/[jira story key]-[short description]
 
i.e.
automation/ee-1193-verify-grecaptcha
Working on Branch
 Make sure you are on master branch
**git checkout master**
 
 Make sure you local repository have the latest code
**git pull**
 
 Create and checkout a new branch
**git checkout -b <branch_name>**
 
Commit changes
**git add <file_list>**
**git commit -m "[jira story key] [concise comment]"**
 
 Push code for the first time
**git push -u origin <branch_name>**
 
 Push code
**git push**
Submit Merge Request / Pull Request
Submit Merge Request, and let manager or peer to review the code.

Rebase Branch
Sometimes, we will still face conflicts that the merge could not happen. One way to resolve it is by rebasing.


 Make sure you local repository have the latest code
 NOTE!!! This is the only PULL command in the whole process
**git checkout master**
**git pull**

 Checkout your branch for rebase
**git checkout -b <branch_name>**

Rebase current branch to the latest
**git rebase origin/master**
 
Resolve conflicts and execute following commands to complete a rebase with conflicts.
If there is no conflict, omit following 2 commands.
**git add <file_list> # Do NOT commit!**
**git rebase --continue**

 NOTE!!! DO NOT PULL EVEN IF GIT ASK YOU TO DO SO!!!
 Push the rebased branch
 Rebase will rewrite the history, to push the changes, a '-f' parameter is required
**git push origin <branch_name> -f**
 
 If there are teammates who is using the same branch, let them fix their branch.
**git checkout <branch_name>**
**git fetch**
**git reset --hard origin/<branch_name>**
