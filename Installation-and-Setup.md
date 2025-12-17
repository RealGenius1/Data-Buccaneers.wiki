# Video Tutorial
INSERT VIDEO HERE
# Installation and Setup
1. Manual
> 1. [Clone Repository](#1-clone-repository)
> 2. [Open VsCode](#2-open-vscode)
> 3. [Open folder of GitHub repository](#3-open-folder-of-github-repository)
> 4. [Open Terminal](#4-open-terminal)
> 5. [Pip Install](#5-pip-install)

# Running the Application
1. Manual
> 1. [Navigate to UI Folder](#1-navigate-to-ui-folder)
> 2. [Start Application](#2-start-application)

# Installation 
## Manual
### 1. Clone Repository
Clone repository from GitHub. For more information [click here](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).

### 2. Open VsCode
1. Open the search bar
2. Type VsCode
3. Click open

### 3. Open folder of GitHub repository
1. Click File on the menu bar
2. Click Open Folder in the drop down
3. Navigate to the repository folder on the computer
4. Click Select Folder

### 4. Open terminal
1. Click the terminal button on the top bar
2. Click new terminal

### 5. Pip install
Enter command:
<br /> `pip3 install -r ./TEXTrequirments.txt`

# Running the Application

## Manual
### 1. Make virtual environment

### 2. PyInstaller
Enter command in terminal:
<br /> `pyinstaller --onefile --name PRBtoExcel --noconsole --add-data ".\src\app\ui;." .\src\app\ui\ui.py`

### 3. Navigate to dist folder
Congratulations your executable is here

