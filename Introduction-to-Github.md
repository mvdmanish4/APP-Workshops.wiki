***
### Scope
1. Install git and create a Github account
2. Overview of git commands
***
### 1. Install git and create a Github account
   * Create Github accounts: https://github.com
   * Install git (Mac): https://git-scm.com/download/mac
   * Install git (Windows): https://git-scm.com/download/win

### 2. Overview of basic git commands
   * List git properties: <br>
      `git config --list`

   * Setting git properties: <br>
      `git config --global user.name "USER_NAME"`<br>
      `git config --global user.email email@example.com`

   * Create a new local repository: <br>
	  `git init`
   
   * Checkout a new repository from a remote server: <br>
	  `git clone username@host:/path/to/repository`
    
   * Add one or more files: <br>
	  `git add <filename>` <br>
      `git add *`

   * Commit changes: <br>
	  `git commit -m "Commit_Message"`

   * Connect to a remote repository: <br>
	  `git remote add origin <Destination_Server>`

   * Push - Send changes to the master branch of your remote repository: <br>
	  `git push origin master`
   
   * Create a new branch and switch to it: <br>
      `git checkout -b <Branch_Name>`

   * Switch from one branch to another: <br>
      `git checkout <Branch_Name>`

   * List all branches in the repo: <br>
       `git branch`
   
   * Delete a local branch: <br>
       `git branch -d <Branch_Name>`

   * Push a branch to the remote repository: <br>
       `git push origin <Branch_Name>` 
  
   * Delete a remote branch: <br>
       `git push origin --delete <Branch_Name>`
  
   * Fetch and merge changes on the remote server to your working directory: <br>
       `git pull`    
      
     