### Topics

* Git to Github
* Reviewing `map()`
* Arrays of values, using arrays in loops
* Why use arrays?

### Review

#### Git vs. Github:

**Git** is software that you install on your computer to do **version control**, or keep snapshots (aka "commits") of a repository ("repo") of code that you can jump back to at any time. Git in its most direct form is not GUI software that has windows and buttons like Photoshop or Google Chrome, it is software controlled through the command line. 

**Github.com** is a website that you can store git repos and their commits on. These external locations of repos are known as "remotes" and facilitate things like groups of people contributing to a shared codebase that has its master branch online, available for collaboration, ready to be pulled down or pushed to. 

A common mistake I was seeing on Thursday - make sure you have `cd`-ed to the **correct location** for your repo before running the `git init` command in terminal! Many people initialized a git repo in their root directory, which can cause problems - it can make any other folder think that it's supposed to commit every change that's made in the entire computer, rather than just the intended repo of code.

The basic process on the local side is to first create a repository on your local machine. Navigate to the folder you want to use as a git repo in terminal with `cd your-target-folder-here`. Afterwards, type `git init` to create the invisible .git folder and initialize the location as a git repo. Once you've added some files in that directory, you can add and commit changes to the folder with `git add .` (period is everything in the current location) or `git add filename.txt` for specific files, then `git commit -m "your commit message goes here"`.

To push commits to github.com, you'll need to create a repository on github.com, then get the URL so you can run `git remote add origin http://your-repo-url-here`. Finally, any commits you've made in your local repo can now be pushed to your remote with `git push origin master`.

Some other resources for review:

* [https://www.elegantthemes.com/blog/resources/git-and-github-a-beginners-guide-for-complete-newbies](https://www.elegantthemes.com/blog/resources/git-and-github-a-beginners-guide-for-complete-newbies)
* [https://www.codecademy.com/learn/learn-git](https://www.codecademy.com/learn/learn-git)

#### Arrays

Go through the following resources to review:
* [https://processing.org/reference/Array.html](https://processing.org/reference/Array.html) 
* [https://www.youtube.com/watch?v=NptnmWvkbTw](https://www.youtube.com/watch?v=NptnmWvkbTw) 
* [https://www.youtube.com/watch?v=47JBVxCWXJA](https://www.youtube.com/watch?v=47JBVxCWXJA)

### Homework

* Practice with git and github! Make many repos for practice and push them to github.com. You can delete your test repos on github.com in the repo Settings page. 
* No reading this week, we'll catch up on that next week.
* Each sketch in this folder [https://github.com/whoisbma/Code_1_FA18/tree/master/week-05](https://github.com/whoisbma/Code_1_FA18/tree/master/week-05) has some example stuff working as well as a challenge. Go through each one and make your changes to the code as directed in the comment. Push each sketch to a repo for your week's homework and submit a link to the repo location.