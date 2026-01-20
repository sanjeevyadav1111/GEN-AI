#Git useful commands
1. git init
2. git add filename
3. git rm --cached filename
git commit -m "commit message"
git restore --staged filename
git commit --amend -m "new commit message"
git commit --amend --no-edit

# change branch name
git branch -m main

# to connect local repository(gen ai folder) to remote repository
git remote add origin https://github.com/sanjeevyadav1111/GEN-AI.git

# to upload our changes to github
git push -u origin main