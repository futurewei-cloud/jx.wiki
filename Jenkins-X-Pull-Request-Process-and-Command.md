Refer to: 
https://jenkins-x.io/contribute/development/ 
https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#-git-commit-guidelines

1. Setup gopath and git
2. Set up working copy
  * Fork jx repository to futurewei-cloud git repository it it doesn't exist
  * git clone jx to local
```
        $ mkdir -p $GOPATH/src/github.com/jenkins-x
        $ cd $GOPATH/src/github.com/jenkins-x
        $ git clone git@github.com:<username>/jx.git
        $ cd jx
```

  * Add upstream git remote and checking/lisitng all remotes
```
        $ git remote add upstream https://github.com/jenkins-x/jx.git
        $ git remote -v
```
  * double check if origin and upstream are correct
```
            origin https://github.com/sonyafenge/jx.git (fetch)
            origin https://github.com/sonyafenge/jx.git (push)
            upstream https://github.com/jenkins-x/jx.git (fetch)
            upstream https://github.com/jenkins-x/jx.git (push)
```

3. Contribution workflow
   * Up to date local copy
```
            $ git fetch upstream
            $ git checkout master
            $ git merge upstream/master
```
   * Create a new branch for change:
```
            $ git checkout -b sonyafenge
```
   * Debug and update code using vs code
```
            $ make build
            $ make test
```
   * if your debug take times, please run below:
```
            $ git stash
            $ git fetch upstream
            $ git checkout master
            $ git merge upstream/master
            $ git checkout -b sonyafenge-1
            $ git stash show
            $ git stash apply
```
   * Check git status and commit message
```
            $ git status
            $ git commit -a
```
   * Blank line after fix and before ending is necessary
```
            fix: jx import does not respect --git-username and --git-api-token   
            - updated 'pkg/cmd/importcmd/import.go'
            - updated 'pkg/auth/auth_config.go'
            
```
   * Push
```
            $ git push --set-upstream origin sonyafenge
```
   * Open a pull request in Jenkins X master repository with all required information, for example: 
            https://github.com/jenkins-x/jx/pull/4753
   * Check pull request status and found if any DCO request. Most of time, this is a signoff DCO request. Click Details and run:
```
                $ git commit --amend --signoff
                $ git push --force-with-lease origin sonyafenge
```
   * Monitor pull request