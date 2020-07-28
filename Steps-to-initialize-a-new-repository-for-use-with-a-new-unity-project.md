1. Create the repo on Github with your project name (e.g., CwCCowshed)
2. Chose the option to create a new readme.md. This will create a cloneable repository
3. Select the Unity template for the .gitignore file
4. Create a new Unity project

By default, both git and Unity expect a new project to use a new empty folder. Here are two ways to get them both using the same directory.

# robocopy method
Clone the project into a temp directory, and then move these files into the real project directory

     git clone https://github.com/jimu/CwCCowshed.git temp
     robocopy temp CwCCowshed3 /s /move

# git method
Configuring git to use an existing folder requires 4 commands

     cd CwCCowshed
     git init
     git remote add origin your-git-url
     git fetch
     git reset --mixed origin/master