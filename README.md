# Smart Energy Monitoring System
## Overview
This project monitors electrical energy consumption and helps users track power usage in real time.

## Technologies Used
- ESP32
- IoT
- Sensors
- Arduino IDE

## Files
- Smart_Energy_Monitor.pdf (Project Report)
- Source Code


1st Exp
cd ~/Desktop
mkdir Git Project
cd Git Project
git init
git status
echo "Hello,Git!">example.txt
git add example.txt
git status
git commit -m"Add example.txt with greeting message"
git log --oneline


2nd Exp
git branch feature-branch
git checkout feature-branch
git checkout -b feature-branch
echo "This is a feature-branch feature">feature.txt
git add feature.txt
git commit -m"Add feature.txt file in feature-branch"
git checkout master
git merge feature-branch
git log --oneline
ls
git branch -d feature-branch

3rd Exp
echo "Temporary data">exp3.txt
git add exp3.txt
git stash -m"added search file to search"
git echo "Temporary code for another feature">exp2.txt
git add exp2.txt
git stash -m"added exp2 file to stash"
git stash list
git checkout feature-branch
git stash apply stash @{0}
git stash drop stash@{0}
git stash pop stash@{1}
git stash clear

4th Exp
$mkdir newgit
$cd newgit
$git clonehttps://GitHub.com/Partha/project.git
$ls
$cd project
$ls
$cat README.md


Experiment 7: Git Tags and Releases
git config --global user.name "your_username"
git config --global user.email "your_email@gmail.com"
git init
git tag
git remote set-url origin <repository_URL>
git tag -a v1.1 -m "New tag of experiment07"
git tag
git show v1.1
ssh-keygen -t rsa -b 4096 -C "your_email@gmail.com"
cat ~/.ssh/id_rsa.pub
ssh -T git@github.com
git push origin v1.1
git tag -d v1.1
git push origin -d v1.1


Experiment 8: Advanced Git Operations (Cherry-Picking)
mkdir cherrypick
cd cherrypick
git config --global user.name "Rohan"
git config --global user.email "rohan.cse25@cmrit.ac.in"
git init
echo "file 1 created" > file1.txt
git add file1.txt
git commit -m "first commit on main"
git checkout -b source-branch
echo "file 1 created" > file11.txt
git add file11.txt
git commit -m "Source commit 1"
echo "file 2 created" > file2.txt
git add file2.txt
git commit -m "Source commit 2"
echo "file 3 created" > file3.txt
git add file3.txt
git commit -m "Source commit 3"
git checkout main
git log source-branch --oneline -3
git cherry-pick source-branch~2..source-branch
git log --oneline -5


Experiment 9: Viewing Specific Commit Details
echo "Hello Git" > example.txt
git add example.txt
git commit -m "Add example.txt file"
git show <commit-ID>
git show --no-patch <commit-ID>
git show --stat <commit-ID>


Experiment 10: Filtering Commit History by Author and Date
git config --global user.name "JohnDoe"
git config --global user.email "johndoe123@gmail.com"
gedit f10f1
git add f10f1
git commit -m "JohnDoe commit 1"
GIT_COMMITTER_DATE="2025-12-31T10:30:01" git commit --amend --no-edit --
date="2025-12-31T10:30:01"
git log --author="JohnDoe" --since="2024-12-31" --until="2025-12-31"


Experiment 11: Displaying Recent Commits (git log)
echo "commit 1 content" > f1.txt
git add f1.txt
git commit -m "commit 1"
echo "commit 2 content" > f2.txt
git add f2.txt
git commit -m "commit 2"
echo "commit 3 content" > f3.txt
git add f3.txt
git commit -m "commit 3"
echo "commit 4 content" > f4.txt
git add f4.txt
git commit -m "commit 4"
echo "commit 5 content" > f5.txt
git add f5.txt
git commit -m "commit 5"
git status
git log --oneline
git log -5
git log --oneline -5


Experiment 12: Undoing Commits (git revert)
git commit -m "<message>"
git log --oneline -5
git revert <commit-ID>
git log --oneline