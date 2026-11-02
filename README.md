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