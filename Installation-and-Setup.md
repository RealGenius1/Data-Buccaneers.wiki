# Video Tutorial

[Check out this installation video!](https://youtu.be/Lzd8aptrpco)

[<img width="300" height="200" alt="Screenshot 2025-12-17 at 11 32 53 AM" src="https://github.com/user-attachments/assets/26444ddc-0d1a-438c-82b2-be568a03b2b4" />](https://youtu.be/Lzd8aptrpco)

# Installation and Setup
1. [Clone Repository](#1-clone-repository)
2. [Open VsCode](#2-open-vscode)
3. [Open folder of GitHub repository](#3-open-folder-of-github-repository)
4. [Open Terminal](#4-open-terminal)
5. [Pip Install](#5-pip-install)

# Running the Application
1. [Make virtual environment](#1-make-virtual-environment)
2. [PyInstaller](#2-pyinstaller)
3. [Navigate to dist folder](#3-navigate-to-dist-folder)

# Installation 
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
### 1. Make virtual environment

### 2. PyInstaller
1. Windows
<br /> Enter command in terminal:
<br /> `pyinstaller --onefile --name PRBtoExcel --noconsole --add-data ".\src\app\ui;." .\src\app\ui\ui.py`
2. Mac
<br /> Enter command in terminal:
<br /> `pyinstaller --onefile --noupx --name PRBtoExcel --noconsole --add-data "./src/app/ui:." ./src/app/ui/ui.py`

### 3. Navigate to dist folder
Congratulations your executable is here

