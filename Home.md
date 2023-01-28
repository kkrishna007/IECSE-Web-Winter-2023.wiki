# Git and Github

* Git is an open-source system, that is used for version control while developing software. It is used for tracking changes, and is meant for easy collaborations.
* Github is where you can host your git repositories, and collaborate using git on the internet. Github can be used from the browser or from the git command line.


# Visual Studio Code

We Highly recommend using VS Code with its live compiler extension for web development.

Install it from their official [website](https://code.visualstudio.com/)

Set up Live Server by going through this [article](https://www.freecodecamp.org/news/vscode-live-server-auto-refresh-browser/)


# Setting up this repository on your device
* Open the Terminal in your project's location if you're using Mac or Linux. Windows users can open Git Bash which is a terminal installed along with Git(Right-click and click   on Git Bash here).

### Configure user information for all local repositories:

* Sets the name you want attached to your commit transactions ``` git config --global user.name "<name>"``` 

* Sets the email you want attached to your commit transactions ``` git config --global user.email "<email address>"``` 

### Cloning and pull codes:

* Clone the repository using  `https://github.com/kkrishna007/IECSE-Web-Winter-2023.git`
* Move to this directory using `cd IECSE-Web-winter-2023`

* Create a new branch with your name using the command `git checkout -b <branch-name>`, with branch name in format <first-name>"-"<last-name>. eg.- `git checkout -b <your-name-here>`

* All commits should be made to your own branch, **Never commit to master**. To prevent this always check what branch you're on before committing any changes, the command to check current branch `git branch`, the command to checkout(change to) a branch, `git checkout <branch-name>`

* To pull solutions after they are uploaded to main, change branch to master and do a git pull.<br/>
`git checkout main`
`git pull origin main`

* Make Sure to switch back to your own branch after viewing the solutions

# Task Submission 

* Open Git Bash in your project folder and run the following commands to make a folder for each week<br/>
Example:
```
mkdir week1
cd week1
code .
```

* After your task is done you need to push it to GitHub
* Make sure you are in the root of your project and not in your week folder before running these commands. You can come out of your week folder with the command `cd ..`
* Add files to be committed using the command `git add .` (the "." after add means all files in the current directory will be added)
* Add a descriptive commit message for the same. Command- `git commit -m "<message>"`. Mention any errors or issues in the code in the commit message, if any.
* Finally, push your code. command - `git push origin <branch-name>`

```
git checkout -b <branch-name> // Use your full name in the format first-last for your branch name
git checkout <branch-name>	// to make sure you are in your own branch
git add .	// adds all files and subfolders to be committed in the current directory
git commit -m "message"
git push origin <branch-name>
```
* All tasks and resources will be posted [here](https://github.com/kkrishna007/IECSE-Web-Winter-2023/wiki)
* Approach your mentors in case on any queries
Footer
