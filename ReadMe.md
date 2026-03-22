git commit -m "Modified signup functionality'
git commit --amend -m " Modified login and signup"
instead of git log use git log --oneline

feat:Added cart functionality
fix:Fixed the issue related to cart functionality
docs:Added technical design document
refactor: making changed in existing code
test:writing test class
perf:improving pperformance

### branches
main/master branch(default branch)- contains production ready code

git branch -list all branches present in your repo

## traditional way of creating branches
create new branch
    stage 1- create a branch- git branch <branchname>, git branch <branchname> <source-branch>
    stage 2- switch to the branch - git checkout <branchname>
    stage1+stage2- git checkout -b <branchname>, git checkout -b <branchname> <source-branch>

    ### modern way of creating branches
    git switch <branchname> 
    git switch  -c <branchname>, git switch -c <branchname> <source-branch>
    git switch -c <branchname>


