# Terminal Guide for Absolute Beginners

## Table of Contents
1. [What is a Terminal?](#what-is-a-terminal)
2. [Opening the Terminal](#opening-the-terminal)
3. [Understanding the Terminal Interface](#understanding-the-terminal-interface)
4. [Basic Commands](#basic-commands)
5. [Navigation Basics](#navigation-basics)
6. [Working with Files and Folders](#working-with-files-and-folders)
7. [React Development Commands](#react-development-commands)
8. [Git Commands for Version Control](#git-commands-for-version-control)
9. [Troubleshooting Common Issues](#troubleshooting-common-issues)
10. [Tips and Best Practices](#tips-and-best-practices)

---

## What is a Terminal?

### Simple Explanation
Think of your computer like a house. Normally, you interact with it using a graphical interface (clicking icons, dragging files) - this is like using doors and light switches. The terminal is like having a conversation with your house using text commands - you type what you want, and the computer does it.

### Technical Definition
A **terminal** (also called command line, console, or shell) is a text-based interface where you type commands to interact with your computer's operating system. Instead of clicking buttons and icons, you write instructions in plain text.

### Why Use the Terminal?

1. **Speed**: Once you know the commands, it's often faster than clicking through menus
2. **Power**: You can do things that aren't available in graphical interfaces
3. **Automation**: You can write scripts to do repetitive tasks automatically
4. **Development Tools**: Most programming tools (like React, Git, npm) work through the terminal
5. **Remote Access**: You can control computers remotely through terminal access

### Common Names
- **Windows**: Command Prompt (cmd), PowerShell, Windows Terminal
- **Mac**: Terminal, iTerm
- **Linux**: Terminal, Console, Shell
- **General**: Command Line Interface (CLI)

---

## Opening the Terminal

### Windows

#### Option 1: Windows Terminal (Recommended for Windows 10/11)
1. Press `Windows Key` (the key with the Windows logo)
2. Type "terminal" or "windows terminal"
3. Press `Enter`

#### Option 2: Command Prompt
1. Press `Windows Key + R`
2. Type "cmd"
3. Press `Enter`

#### Option 3: PowerShell
1. Right-click the Start button
2. Select "Windows PowerShell" or "PowerShell"

#### Quick Shortcut
- Press `Windows Key + X`, then press `I` for PowerShell

### Mac

#### Option 1: Spotlight Search
1. Press `Command + Space`
2. Type "terminal"
3. Press `Enter`

#### Option 2: Finder
1. Open Finder
2. Go to Applications → Utilities → Terminal
3. Double-click Terminal

#### Quick Tip
- Drag Terminal to your Dock for quick access

### Linux

#### Option 1: Keyboard Shortcut
- Press `Ctrl + Alt + T` (works on most Linux distributions)

#### Option 2: Application Menu
1. Click the Application Menu
2. Search for "terminal" or look in System Tools/Utilities
3. Click Terminal

---

## Understanding the Terminal Interface

### What You'll See

When you open a terminal, you'll see something like this:

**Windows (PowerShell):**
```
PS C:\Users\YourName>
```

**Mac/Linux:**
```
username@computername:~$
```

### Breaking It Down

```
PS C:\Users\Kanishk>
│  │              │
│  │              └─ This is your current location (directory/folder)
│  └─ PS means PowerShell
└─ The prompt (where you type)
```

**The Cursor**: That blinking line or rectangle is where your text will appear when you type.

**The Prompt**: The text before the cursor shows:
- Your current location (which folder you're in)
- Your username
- Your computer name (on Mac/Linux)

### Important Symbols

- `>` or `$` - The prompt symbol (means the terminal is ready for a command)
- `~` - Shortcut for your home directory (C:\Users\YourName on Windows, /home/username on Linux)
- `/` or `\` - Directory separator (depends on operating system)
- `.` - Current directory
- `..` - Parent directory (one level up)

---

## Basic Commands

### Your First Command: Seeing Where You Are

#### Windows (PowerShell/Command Prompt)
```powershell
pwd
```

#### Mac/Linux
```bash
pwd
```

**What it does**: "Print Working Directory" - shows your current location

**Example Output**:
```
C:\Users\Kanishk
```

### Listing Files and Folders

#### Windows (Command Prompt)
```cmd
dir
```

#### Windows (PowerShell) / Mac / Linux
```bash
ls
```

**What it does**: Lists all files and folders in your current directory

**Example Output**:
```
Desktop
Documents
Downloads
Pictures
project-folder
```

**With Details** (Mac/Linux):
```bash
ls -l
```

**With Hidden Files** (Mac/Linux):
```bash
ls -a
```

**Windows PowerShell with Details**:
```powershell
ls -Force
```

### Creating a New Folder

#### All Systems
```bash
mkdir my-new-folder
```

**What it does**: "Make Directory" - creates a new folder

**Example**:
```bash
mkdir my-react-project
```

This creates a folder called "my-react-project" in your current location.

### Changing Directories (Moving Between Folders)

#### All Systems
```bash
cd folder-name
```

**What it does**: "Change Directory" - moves you into a different folder

**Examples**:
```bash
# Move into Desktop folder
cd Desktop

# Move into a project folder
cd my-react-project

# Move up one level (to parent folder)
cd ..

# Move up two levels
cd ../..

# Move to your home directory
cd ~

# Windows: Move to a specific drive
cd D:
```

### Clearing the Screen

#### Windows (Command Prompt)
```cmd
cls
```

#### Mac/Linux/PowerShell
```bash
clear
```

**What it does**: Clears all the text from your terminal (gives you a clean screen)

**Quick Tip**: You can also press `Ctrl + L` on Mac/Linux

### Creating a File

#### Windows (PowerShell/Command Prompt)
```cmd
type nul > filename.txt
```

or in PowerShell:
```powershell
New-Item filename.txt
```

#### Mac/Linux
```bash
touch filename.txt
```

**What it does**: Creates an empty file

### Viewing File Contents

#### Windows (Command Prompt)
```cmd
type filename.txt
```

#### Mac/Linux/PowerShell
```bash
cat filename.txt
```

**What it does**: Displays the contents of a file in the terminal

### Copying Files

#### Windows
```cmd
copy source.txt destination.txt
```

#### Mac/Linux
```bash
cp source.txt destination.txt
```

### Moving/Renaming Files

#### Windows
```cmd
move oldname.txt newname.txt
```

#### Mac/Linux
```bash
mv oldname.txt newname.txt
```

### Deleting Files

#### Windows
```cmd
del filename.txt
```

#### Mac/Linux
```bash
rm filename.txt
```

**⚠️ Warning**: Deleting files through terminal usually bypasses the Recycle Bin/Trash!

### Deleting Folders

#### Windows
```cmd
rmdir /s foldername
```

#### Mac/Linux
```bash
rm -r foldername
```

**⚠️ Warning**: This permanently deletes the folder and everything inside it!

---

## Navigation Basics

### Understanding Paths

A **path** is like an address for a file or folder on your computer.

#### Absolute Path
The complete address from the root of your computer:

**Windows**:
```
C:\Users\Kanishk\Desktop\my-project
```

**Mac/Linux**:
```
/Users/kanishk/Desktop/my-project
```

#### Relative Path
The address relative to where you are now:

```bash
# If you're in C:\Users\Kanishk and want to go to Desktop
cd Desktop

# If you're in Desktop and want to go to a project folder
cd my-project

# If you're in my-project and want to go back to Desktop
cd ..
```

### Navigation Practice

Let's practice moving around:

```bash
# 1. See where you are
pwd

# 2. List what's in this location
ls         # or 'dir' on Windows Command Prompt

# 3. Go to Desktop
cd Desktop

# 4. Check you're in Desktop
pwd

# 5. Create a practice folder
mkdir practice-folder

# 6. Go into the practice folder
cd practice-folder

# 7. Check you're in the right place
pwd

# 8. Go back up one level
cd ..

# 9. Remove the practice folder
rmdir practice-folder    # Windows
rm -r practice-folder    # Mac/Linux
```

### Pro Tips for Navigation

1. **Tab Completion**: Start typing a folder name and press `Tab` - the terminal will autocomplete it!
   ```bash
   cd Desk[Tab]  → cd Desktop
   ```

2. **Up Arrow**: Press the up arrow to see your previous commands

3. **Home Directory Shortcuts**:
   ```bash
   cd ~      # Go to home directory
   cd        # Also goes to home directory (Mac/Linux)
   ```

4. **Previous Directory**:
   ```bash
   cd -      # Go back to the previous directory (Mac/Linux)
   ```

---

## Working with Files and Folders

### Creating a Project Structure

Let's create a typical project structure:

```bash
# Create a main project folder
mkdir my-website

# Go into it
cd my-website

# Create multiple folders at once
mkdir css js images

# Create files
touch index.html         # Mac/Linux
type nul > index.html    # Windows

# Verify what you created
ls
```

Result:
```
css/
js/
images/
index.html
```

### Viewing Folder Structure

#### Windows (PowerShell)
```powershell
tree /F
```

#### Windows (Command Prompt)
```cmd
tree
```

#### Mac/Linux
```bash
tree
```

If tree isn't installed on Mac/Linux:
```bash
# Mac
brew install tree

# Linux
sudo apt-get install tree  # Ubuntu/Debian
```

### Finding Files

#### Windows
```cmd
where filename
```

#### Mac/Linux
```bash
find . -name "filename"
```

Example:
```bash
# Find all .txt files in current directory and subdirectories
find . -name "*.txt"
```

### Searching File Contents

#### Windows (PowerShell)
```powershell
Select-String -Path "*.txt" -Pattern "search-term"
```

#### Mac/Linux
```bash
grep "search-term" filename.txt
```

---

## React Development Commands

### NPM (Node Package Manager)

NPM is the package manager for JavaScript. Think of it like an app store for code libraries.

#### Checking if NPM is Installed
```bash
npm --version
```

or
```bash
npm -v
```

**Expected Output**: Something like `9.5.1` (version number)

#### Creating a New React App

**Using Create React App** (traditional method):
```bash
npx create-react-app my-app
```

**Using Vite** (modern, faster method):
```bash
npm create vite@latest my-app -- --template react
```

**What it does**: Creates a complete React project with all necessary files

#### Installing Dependencies

When you download a project, install its dependencies:

```bash
# Make sure you're in the project folder first!
cd my-app

# Install all dependencies listed in package.json
npm install
```

or the shorthand:
```bash
npm i
```

#### Starting the Development Server

```bash
npm start
```

or with Vite:
```bash
npm run dev
```

**What it does**: Starts a local web server and opens your app in a browser

**To stop**: Press `Ctrl + C` in the terminal

#### Installing a New Package

```bash
npm install package-name
```

Examples:
```bash
# Install React Router
npm install react-router-dom

# Install Axios for API calls
npm install axios

# Install multiple packages at once
npm install axios react-router-dom
```

#### Installing Developer Dependencies

```bash
npm install --save-dev package-name
```

or shorthand:
```bash
npm install -D package-name
```

Example:
```bash
npm install -D tailwindcss
```

#### Uninstalling a Package

```bash
npm uninstall package-name
```

#### Building for Production

```bash
npm run build
```

**What it does**: Creates an optimized version of your app for deployment

#### Running Tests

```bash
npm test
```

#### Common NPM Commands Quick Reference

```bash
npm init                    # Create a new package.json
npm install                 # Install all dependencies
npm install package-name    # Install a specific package
npm uninstall package-name  # Remove a package
npm update                  # Update all packages
npm outdated                # Check which packages are outdated
npm start                   # Start the development server
npm run build               # Build for production
npm test                    # Run tests
npm run [script-name]       # Run a custom script from package.json
```

### Understanding package.json

When you see a `package.json` file, it's like a recipe book for your project. It lists:
- Project name and version
- Dependencies (packages your project needs)
- Scripts (commands you can run)

Example:
```json
{
  "name": "my-app",
  "version": "1.0.0",
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  }
}
```

---

## Git Commands for Version Control

Git is a version control system - think of it like "Track Changes" in Microsoft Word, but for code.

### Checking if Git is Installed

```bash
git --version
```

### Initial Git Setup (Do This Once)

```bash
# Set your name
git config --global user.name "Your Name"

# Set your email
git config --global user.email "your.email@example.com"

# Check your settings
git config --list
```

### Creating a Git Repository

```bash
# Go to your project folder
cd my-project

# Initialize git
git init
```

**What it does**: Turns your folder into a Git repository (enables version control)

### Basic Git Workflow

#### 1. Check Status
```bash
git status
```

**What it shows**:
- Files that have changed
- Files that are ready to be committed
- Files that aren't tracked yet

#### 2. Add Files to Staging
```bash
# Add a specific file
git add filename.txt

# Add all changed files
git add .

# Add all files in current directory
git add -A
```

**What it does**: Prepares files to be saved in a commit

#### 3. Commit Changes
```bash
git commit -m "Description of what you changed"
```

Example:
```bash
git commit -m "Add login page"
```

**What it does**: Saves a snapshot of your code with a description

### Viewing History

```bash
# See all commits
git log

# See commits in a compact format
git log --oneline

# See the last 5 commits
git log -5
```

### Working with Branches

Branches let you work on different features without affecting the main code.

```bash
# See all branches
git branch

# Create a new branch
git branch feature-login

# Switch to a branch
git checkout feature-login

# Create and switch in one command
git checkout -b feature-signup

# Switch back to main branch
git checkout main

# Delete a branch
git branch -d feature-login
```

### Working with GitHub (Remote Repository)

#### Connecting to GitHub
```bash
# Add a remote repository
git remote add origin https://github.com/username/repo-name.git

# Verify the remote
git remote -v
```

#### Pushing Changes
```bash
# Push to GitHub (first time)
git push -u origin main

# Push after first time
git push
```

#### Pulling Changes
```bash
# Get latest changes from GitHub
git pull
```

#### Cloning a Repository
```bash
# Download a project from GitHub
git clone https://github.com/username/repo-name.git
```

### Common Git Workflow Example

```bash
# 1. Check current status
git status

# 2. Add your changes
git add .

# 3. Commit with a message
git commit -m "Add navigation bar component"

# 4. Push to GitHub
git push

# 5. Pull latest changes from team
git pull
```

### Git Quick Reference

```bash
git init                          # Initialize a repository
git status                        # Check what's changed
git add .                         # Stage all changes
git add filename                  # Stage specific file
git commit -m "message"           # Commit changes
git push                          # Upload to GitHub
git pull                          # Download from GitHub
git clone [url]                   # Copy a repository
git branch                        # List branches
git checkout -b [branch-name]     # Create and switch to branch
git merge [branch-name]           # Merge branch into current branch
git log                           # View commit history
```

---

## Troubleshooting Common Issues

### Issue 1: "Command not found" or "not recognized"

**Problem**: You type a command and get an error like:
```
'npm' is not recognized as an internal or external command
```

**Solutions**:
1. The program isn't installed - install Node.js/Git/etc.
2. The program isn't in your PATH - you may need to restart terminal
3. Typo in the command - check spelling

**How to fix**:
```bash
# Check if Node.js is installed
node --version

# If not installed, download from https://nodejs.org
```

### Issue 2: Permission Denied

**Problem**:
```
Permission denied
```

**Solution (Mac/Linux)**:
Add `sudo` before the command (be careful with this!):
```bash
sudo npm install -g package-name
```

**Solution (Windows)**:
Run terminal as Administrator:
1. Right-click PowerShell/Terminal
2. Select "Run as Administrator"

### Issue 3: Can't Change Directory

**Problem**:
```bash
cd my-folder
# Error: The system cannot find the path specified
```

**Solutions**:
1. Check if folder exists: `ls` (or `dir` on Windows)
2. Check spelling and capitalization
3. Use quotes if folder name has spaces: `cd "My Folder"`

### Issue 4: Port Already in Use

**Problem**:
```
Port 3000 is already in use
```

**Solution**:
1. Stop the other process using the port
2. Or change the port:

```bash
# Windows
set PORT=3001 && npm start

# Mac/Linux
PORT=3001 npm start
```

### Issue 5: npm ERR! Missing Dependencies

**Problem**:
```
npm ERR! missing dependencies
```

**Solution**:
```bash
# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall
npm install
```

### Issue 6: Git Merge Conflicts

**Problem**:
```
CONFLICT (content): Merge conflict in filename.js
```

**Solution**:
1. Open the conflicted file in your code editor
2. Look for conflict markers:
   ```
   <<<<<<< HEAD
   Your changes
   =======
   Other changes
   >>>>>>> branch-name
   ```
3. Choose which changes to keep
4. Remove the conflict markers
5. Add and commit:
   ```bash
   git add .
   git commit -m "Resolve merge conflict"
   ```

### Issue 7: Stuck in Vim Editor

**Problem**: You run a git command and get stuck in a weird editor with `~` symbols.

**Solution**:
1. Press `Esc`
2. Type `:q!`
3. Press `Enter`

**To avoid this**: Set your default editor:
```bash
git config --global core.editor "code --wait"  # For VS Code
```

### Issue 8: Terminal Frozen/Stuck

**Problem**: Terminal isn't responding

**Solution**:
- Press `Ctrl + C` to cancel the current command
- Press `Ctrl + Z` to suspend the current process
- Close and reopen terminal if necessary

### Issue 9: npm install Taking Forever

**Solutions**:
1. Check your internet connection
2. Clear npm cache:
   ```bash
   npm cache clean --force
   ```
3. Delete `node_modules` and try again
4. Use a faster package manager:
   ```bash
   # Install pnpm
   npm install -g pnpm

   # Use pnpm instead of npm
   pnpm install
   ```

### Issue 10: Wrong Node/npm Version

**Problem**: Project requires a different Node.js version

**Solution**: Use nvm (Node Version Manager)

**Windows**:
1. Install nvm-windows from GitHub
2. Use:
   ```bash
   nvm install 18.0.0
   nvm use 18.0.0
   ```

**Mac/Linux**:
1. Install nvm
2. Use:
   ```bash
   nvm install 18
   nvm use 18
   ```

---

## Tips and Best Practices

### 1. Use Tab Completion

Don't type full file/folder names - start typing and press `Tab`:

```bash
cd Des[Tab]  →  cd Desktop
cd my-p[Tab]  →  cd my-project
```

### 2. Use Up/Down Arrows

Press `↑` to cycle through previous commands. Saves tons of time!

```bash
# You typed this earlier
npm install react-router-dom

# Later, press ↑ to get it back instead of retyping
```

### 3. Run Multiple Commands in Sequence

**Windows**:
```bash
npm install && npm start
```

**Mac/Linux**:
```bash
npm install && npm start
```

**What it does**: Runs the second command only if the first succeeds

### 4. Run Multiple Commands Regardless

```bash
npm install ; npm start
```

**What it does**: Runs both commands regardless of success/failure

### 5. Clear Terminal Regularly

Keep your terminal clean:
```bash
clear    # Mac/Linux/PowerShell
cls      # Command Prompt
```

Or use `Ctrl + L` (Mac/Linux)

### 6. Use Meaningful Commit Messages

**Bad**:
```bash
git commit -m "fixed stuff"
git commit -m "changes"
git commit -m "idk"
```

**Good**:
```bash
git commit -m "Fix login button alignment on mobile"
git commit -m "Add user authentication with JWT"
git commit -m "Update React to version 18.2"
```

### 7. Check Before You Delete

Always run `ls` or `dir` to make sure you're in the right place before deleting:

```bash
# Check where you are
pwd

# Check what's here
ls

# Now delete
rm -rf folder-name
```

### 8. Use .gitignore

Create a `.gitignore` file to exclude files from Git:

```
node_modules/
.env
.DS_Store
build/
dist/
```

### 9. Learn Keyboard Shortcuts

**Essential Shortcuts**:
- `Ctrl + C` - Stop current command
- `Ctrl + L` or `Ctrl + K` - Clear screen
- `Ctrl + A` - Go to beginning of line
- `Ctrl + E` - Go to end of line
- `Ctrl + U` - Clear line
- `Ctrl + W` - Delete word
- `Tab` - Autocomplete

### 10. Create Aliases for Common Commands

**Mac/Linux** (add to `.bashrc` or `.zshrc`):
```bash
alias gs="git status"
alias ga="git add ."
alias gc="git commit -m"
alias gp="git push"
alias nrs="npm run start"
```

**Windows PowerShell** (add to profile):
```powershell
New-Alias gs git status
```

### 11. Keep Your Terminal Organized

Create a dedicated folder for your projects:

```bash
# Create a projects folder
cd ~
mkdir projects
cd projects

# Now all your projects go here
mkdir project1
mkdir project2
```

### 12. Read Error Messages

Error messages are helpful! They usually tell you:
- What went wrong
- Where it went wrong
- How to fix it

Don't panic - read carefully and search for the error message if needed.

### 13. Use Version Control from Day 1

Even for small projects, use Git:

```bash
mkdir my-project
cd my-project
git init
```

It's like insurance for your code!

### 14. Keep npm Packages Updated

Check for outdated packages periodically:

```bash
npm outdated
npm update
```

### 15. Practice Regularly

The more you use the terminal, the more comfortable you'll become. Try to use it for daily tasks:

- Creating folders
- Moving files
- Starting your React projects
- Committing code changes

---

## Quick Reference Cheat Sheet

### Navigation
```bash
pwd                 # Show current location
ls                  # List files (Mac/Linux/PowerShell)
dir                 # List files (Windows CMD)
cd folder-name      # Change directory
cd ..               # Go up one level
cd ~                # Go to home directory
clear               # Clear screen (Mac/Linux/PowerShell)
cls                 # Clear screen (Windows CMD)
```

### File Operations
```bash
mkdir folder-name           # Create folder
touch file.txt              # Create file (Mac/Linux)
type nul > file.txt         # Create file (Windows)
cat file.txt                # View file (Mac/Linux)
type file.txt               # View file (Windows)
rm file.txt                 # Delete file (Mac/Linux)
del file.txt                # Delete file (Windows)
cp file1 file2              # Copy file (Mac/Linux)
copy file1 file2            # Copy file (Windows)
mv old new                  # Move/rename (Mac/Linux)
move old new                # Move/rename (Windows)
```

### NPM Commands
```bash
npm init                    # Create package.json
npm install                 # Install all dependencies
npm install package-name    # Install a package
npm uninstall package-name  # Remove a package
npm start                   # Start development server
npm run build               # Build for production
npm test                    # Run tests
npm run dev                 # Start Vite dev server
```

### Git Commands
```bash
git init                    # Initialize repository
git status                  # Check status
git add .                   # Stage all changes
git commit -m "message"     # Commit changes
git push                    # Push to remote
git pull                    # Pull from remote
git clone url               # Clone repository
git branch                  # List branches
git checkout -b name        # Create and switch to branch
git log                     # View history
```

### React Project Setup
```bash
# Create React App (traditional)
npx create-react-app my-app
cd my-app
npm start

# Vite (modern)
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
```

---

## Final Words

### You Don't Need to Memorize Everything!

The terminal might seem overwhelming at first, but you don't need to remember every command. Focus on:

1. **Navigation**: `cd`, `ls/dir`, `pwd`
2. **Creating things**: `mkdir`, `touch/New-Item`
3. **NPM basics**: `npm install`, `npm start`
4. **Git basics**: `git add`, `git commit`, `git push`

Everything else you can look up when needed!

### Learning Resources

- **Terminal games**: Play games to practice commands
  - [Terminus](http://www.mprat.org/Terminus/) - Learn by playing
  - [CLI Mystery](https://github.com/veltman/clmystery) - Solve a mystery using terminal

- **Practice sites**:
  - [Codecademy: Learn the Command Line](https://www.codecademy.com/learn/learn-the-command-line)
  - [The Odin Project: Command Line Basics](https://www.theodinproject.com/paths/foundations/courses/foundations#the-command-line)

### Remember

1. **Everyone starts as a beginner** - Even experienced developers had to learn this
2. **Making mistakes is okay** - That's how you learn (just be careful with delete commands!)
3. **Google is your friend** - Don't hesitate to search for commands
4. **Practice makes perfect** - The more you use it, the easier it becomes

### Common Beginner Fears (Debunked)

**"What if I break my computer?"**
- Basic commands won't break your computer
- Avoid commands with `sudo` or `rm -rf` until you understand them
- Your operating system has protections against most accidents

**"I'm typing wrong and everything looks messy"**
- Press `Ctrl + C` to cancel
- Type `clear` to start fresh
- Close and reopen terminal if needed

**"This is too hard"**
- It gets easier with practice
- You only need a few commands to start
- Focus on one thing at a time

---

## Practice Exercises

Try these exercises to build confidence:

### Exercise 1: Basic Navigation
```bash
# 1. Check where you are
pwd

# 2. List what's in this folder
ls

# 3. Go to Desktop
cd Desktop

# 4. Create a new folder called "practice"
mkdir practice

# 5. Go into the practice folder
cd practice

# 6. Check you're in the right place
pwd
```

### Exercise 2: Creating a Project Structure
```bash
# 1. Create a project folder
mkdir my-first-project
cd my-first-project

# 2. Create folders for a web project
mkdir css js images

# 3. Create files
touch index.html css/style.css js/script.js

# 4. List everything
ls
ls css
ls js
```

### Exercise 3: Git Basics
```bash
# 1. Initialize git
git init

# 2. Check status
git status

# 3. Add all files
git add .

# 4. Commit
git commit -m "Initial commit"

# 5. View log
git log
```

### Exercise 4: NPM Basics
```bash
# 1. Create a new React app
npx create-react-app test-app

# 2. Go into the app
cd test-app

# 3. Start the development server
npm start

# 4. Stop the server (Ctrl + C)

# 5. Install a new package
npm install axios
```

---

## Congratulations!

You now have a solid foundation in using the terminal! Don't worry if not everything makes sense immediately - it will become clearer as you practice.

**Next Steps**:
1. Practice the basic commands daily
2. Start a React project using the terminal
3. Use Git for version control from the beginning
4. Don't be afraid to experiment (in a practice folder)

**Remember**: Every expert developer started exactly where you are now. Keep practicing, and soon the terminal will feel like a natural extension of your coding workflow!

Happy coding!

---

**Need help?** Save this guide and refer back to it whenever you need. The terminal is a powerful tool that will become your best friend as a developer!
