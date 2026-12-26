# Create a repo ( folder or directory ) :

```
 git init
 ``` 
# Check Status :

```
 git status
 ``` 

 # Add files on stage :

```
 git add file1.txt file2.txt
 ``` 

### or ( Want to add all files )

```
 git add .
 ```

  # Unstage Files :

```
 git rm --cached <file>
 ```

  # Commit :

```
git commit -m "commit message"
 ```

 # Log All Commits :

```
git log
 ``` 
 ### want to quite :

```
Press -> Q
 ``` 

 # Change Editor VIM to VS Code :

```
git config --global core.editor "code --wait"
 ``` 
 ### when you type only `git commit` it opens command file to save commit :
 ### `1.` first give a commit message at top of the file  
  ### `2.` now save the file ctrl + s
   ### `3.` close the file ( done ) 
   <br>

   # Untrack Files

   ## `1.`  create  `.gitignore`  file
  ## `2.` Add all file name inside `.gitignore` like :

  ```
.env
file1.txt
file2.txt
  ```

## `3.` Add and commit `.gitignore` ( Done )
<br>

# Empty folders not treak in git ( solve ) :

## `1.` create `.gitkeep` inside Empty folders to treak 

<br>

# You are inside which area ( Head Point ) :
``` 
git branch
``` 
### create a new branch :
``` 
git branch bug-fix
```
### How to switch branch :
``` 
git switch bug-fix
```
### short-cut ( create new branch and switch immediately ) :
``` 
git switch -c dark-mode
```
### checkout ( if exists switch branch ) :
``` 
git checkout orange-mode
```

#### All this branches work saperately ex :
1. we create a new branch and add file => `file1.txt`
2. now when switch to `main` branch `file1.txt` disappear
3. question is how to Add this saperate work to main branch ?

### merge ( Fast Forward ) :
```
git checkout main
git merge bug-fix
```

### How to remove conflicts ? :

#### `1.` Press buttons visible at Top 
- Accept Current Change 
- Accept Incoming Change
- Accept Both Changes
- Compare Changes

#### `2.` manual Edit :

```
<<<<<<< HEAD
Hello from main branch
=======
Hello from bug-fix branch
>>>>>>> bug-fix
```
- remove <<<<<<< , ======= , >>>>>>> All this symbols
- Keep contant you want in your currunt branch .

## Rename a branch :
```
git branch -m <old-branch-name> <new-branch-name>
```
## Delete a branch :
```
git branch -d <branch-name>
```
<br>

# Diff (Dont worry Just learn ) :
```
git diff
```
### `git diff` is used for check difference between commits using commit id like : `7b34ce` , `dn65wd`
### to get more information check docs `docs.chaicode.com` 
<br>

# Stash
### create stash :
```
git stash
```
### stash is useful to store temperory changes , it stores as a stash we can easily change branch without `add` and `commit`

### Add name of stash :
```
git stash save "work in progress on X feature"
```
### view the stash list :
```
git stash list
```
### apply stash contant :
```
git stash apply
```
### apply perticular stash :
```
git stash apply stash@{0}
```
### apply and drop stash :
```
git stash pop
```
### drop stash :
```
git stash drop
```
### apply stash to perticular branch :
```
git stash apply stash@{0} <branch-name>
```
<br>

# Rebase :

```
git rebase <branch-name>
```
or usually ,
```
git rebase main
```

- #### it changes a `commit checkpoint` on main branch to latest commit 
<br>

# Reflog :
```
git reflog
```

- #### use to check history  
<hr>

### Reflog specific commit :
```
git reflog <commit-hash>
```

# clone from Github :
```
git clone <repo-link>
```
# To push in Github :
```
git push origin main
```


