# ENSE 281 · Lab 1 — VS Code, Git, GitHub and Node.js

**Software Engineering Management | University of Regina**

You will run a JavaScript program, publish it to GitHub and deliberately create two incompatible versions of a file. Your final task is to decide which version survives and prove that Git preserved both histories.

**Working on a lab machine?** VS Code, Git and Node.js are already installed. Start at [Step 1](#1-check-your-tools). You need no administrator access, extensions, Docker or additional packages.

**Working on your own computer?** Complete [Personal computer setup](#personal-computer-setup) first, then return to Step 1.

**Assessment** — Demonstrate your running program, repository and merge history to your instructor. Use the [demo checklist](#7-demonstrate-your-work) before you leave.

## 1. Check your tools

Open **Visual Studio Code**. Choose **File → Open Folder** and create a new, empty folder named `ense281-lab1` in a location where you can save files. Open that folder. On a lab machine, use your own university workspace.

Choose **Terminal → New Terminal**. Run each line separately, pressing Enter after each command.

```sh
git --version
node --version
npm --version
```

Each command should print a version number. Git tracks changes, Node.js runs JavaScript outside the browser, and npm manages project dependencies. Later you will use Node.js to run a supplied backend. Today you only need Node.js itself to run your program.

If PowerShell blocks `npm.ps1` on Windows, try `npm.cmd --version` or open **Command Prompt** from the terminal profile menu. If a tool is missing on a lab machine, show the error to your instructor.

### Find your way around VS Code

| Tool | Try it during the lab |
| --- | --- |
| Explorer | Create files in the open folder. Watch the file list when you switch branches. |
| Editor | Save with Ctrl+S or Cmd+S on macOS before running a command. |
| Source Control | Select a changed file to compare it with its previous version. |
| Command Palette | Press Ctrl+Shift+P or Cmd+Shift+P on macOS and search for a command by name. |
| Status bar | Check the current Git branch before editing. |

## 2. Create a local repository

A **repository** stores a project's history. A **commit** records a snapshot with a message explaining the change. Git stores local history in a hidden `.git` directory inside your project.

Sign in to [GitHub](https://github.com/) or [create an account](https://github.com/signup) and verify your email. Choose a username you would be comfortable using professionally.

In the VS Code terminal, initialize the repository. Replace the example name and email with your own. Use a verified GitHub email or the private noreply address listed in [GitHub email settings](https://github.com/settings/emails).

```sh
git init -b main
git config --local user.name "Your Name"
git config --local user.email "you@example.com"
git status
```

You should see the branch `main` with no commits yet. The two settings identify your commits in this repository only. They do not sign you in to GitHub.

### How a change reaches GitHub

```text
Saved files  ── git add ──►  Staging area  ── git commit ──►  Local history
                                                                  │
                                                              git push
                                                                  ▼
                                                           GitHub repository
```

Staging selects the content for your next commit. If you edit a file after staging it, save and stage it again to include the latest changes. Use `git status` whenever you are unsure what Git will commit.

## 3. Run and publish your first program

In Explorer, create `hello.js` directly inside `ense281-lab1`. Enter this line and save.

```js
console.log("Hello World");
```

Run the program from the terminal.

```sh
node hello.js
```

You should see `Hello World`. Now watch how the file moves from untracked to staged to committed.

```sh
git status
git add hello.js
git status
git commit -m "Print Hello World with Node.js"
git status
```

The last status should report a clean working tree. So far, the commit exists only on this computer.

### Connect to GitHub

1. Open [New repository](https://github.com/new) and select your own account as owner.
2. Name the repository `ense281-lab1`. Choose **Private** unless your instructor specifies otherwise.
3. Leave the README, .gitignore and licence options empty. You already have a local commit.
4. Create the repository and copy its **HTTPS** URL. Replace the example URL below with yours.

```sh
git remote add origin https://github.com/YOUR-USERNAME/ense281-lab1.git
git remote -v
git push -u origin main
```

Check the URL printed by the second command before running the third. The name `origin` refers to your GitHub repository. The `-u` option connects your local branch to its remote counterpart so future pushes can use `git push`.

Follow the browser sign-in prompt if one appears. If the terminal asks for a GitHub password, cancel with Ctrl+C. On a lab machine, ask your instructor for the supported sign-in method. On a personal computer, see [GitHub authentication options](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git). Keep credentials out of files and repository URLs.

**Checkpoint** — Refresh GitHub. Open `hello.js` on `main` and compare it with your local file.

## 4. Document your project

Create `README.md`. GitHub displays this file on your repository home page. Write in your own words and include at least three Markdown element types, such as a heading, a list and inline code. Explain the purpose, requirements, run command and expected output.

```markdown
# My first Node.js program

This program checks that I can run JavaScript from the terminal.

## Running the program

- Install Node.js.
- Open a terminal in the project folder.
- Run `node hello.js` and look for `Hello World`.
```

Save the file. Open the Command Palette and run **Markdown: Open Preview to the Side**. Check that the headings, list and code are formatted correctly.

```sh
git add README.md
git commit -m "Document how to run the program"
git push
```

Create and save `music.txt` with the name of a song, artist or album you like. Give this change its own commit.

```sh
git add music.txt
git commit -m "Record a music recommendation"
git push
git log --oneline
```

**Checkpoint** — You should have three commits and three files. Press `q` if Git opens a scrolling history view. Refresh GitHub to check the rendered README.

## 5. Create two timelines

A **branch** lets you develop a different version of the project starting at a particular commit. Create a branch at the music commit, but stay on `main`.

```sh
git branch alternate
git branch
```

The asterisk should be beside `main`. The next two commits belong on that branch.

### On main

Create `timeline.txt` containing only `good timeline`. Save it.

```sh
git add timeline.txt
git commit -m "Add the good timeline"
git push
```

Create `only-in-main.txt` with a short message of your choice. Save it.

```sh
git add only-in-main.txt
git commit -m "Add a note unique to main"
git push
git status
```

### On alternate

With a clean working tree, switch branches.

```sh
git switch alternate
git branch
```

Look in Explorer. Both `timeline.txt` and `only-in-main.txt` should disappear. The branch started before you created either file. If they are still visible, check the current branch and commit history before continuing.

Create a new `timeline.txt` containing only `evil timeline`. Save it.

```sh
git add timeline.txt
git commit -m "Add the evil timeline"
git push -u origin alternate
git log --all --decorate --oneline --graph
```

**Predict the result** — When you merge, which file will Git need help with? What should happen to `only-in-main.txt`?

## 6. Resolve the merge conflict

```sh
git switch main
git merge alternate
git status
```

**A conflict is expected.** Each branch created a file with the same path and different contents. Git needs you to choose the final text. The other file exists only on `main` and can stay there.

Open `timeline.txt` in VS Code. In the text view you may see these markers.

```text
<<<<<<< HEAD
good timeline
=======
evil timeline
>>>>>>> alternate
```

Here, the current version comes from `main` and the incoming version comes from `alternate`. Choose **Accept Incoming Change** if available, or edit the file manually. Save it with exactly one line and no conflict markers.

```text
evil timeline
```

Finish the merge. Review the staged change before committing.

```sh
git add timeline.txt
git diff --staged
git status
git commit -m "Resolve timeline conflict in favour of the evil timeline"
git push
git fetch origin
git status
git log --all --decorate --oneline --graph
```

Your graph should have this shape. Commit IDs, labels and the order of the two paths may differ.

```text
*   Resolve timeline conflict (main, origin/main)
|\
| * Add the evil timeline (alternate, origin/alternate)
* | Add a note unique to main
* | Add the good timeline
|/
* Record a music recommendation
* Document how to run the program
* Print Hello World with Node.js
```

On GitHub, select each branch from the branch menu. Check that `main` has five files and `alternate` has four. Both should now show `evil timeline`. Check the merge commit on `main` and its two parents. If **Insights → Network** is available, compare it with your terminal graph. Keep both branches for the demo.

## 7. Demonstrate your work

Show your instructor the following during this lab or the next lab session.

- [ ] Run `node hello.js` and show the output.
- [ ] Show the rendered README with at least three Markdown element types.
- [ ] Show the separate program, README and music commits on GitHub.
- [ ] Show both branches and explain why the note appears only on `main`.
- [ ] Open the final `timeline.txt` and explain how you resolved the conflict.
- [ ] Show the seven commits in the graph, including the merge, and a clean `git status` on `main`.

Be ready to explain the difference between saving, staging, committing and pushing. Which of these makes your work available on another computer?

Before leaving a lab machine, verify your work on GitHub, sign out of GitHub in the browser and VS Code if connected, and log out of your university account.

## Working on another computer

The first time you use a second machine, open a terminal in the **parent folder** where you want the project. Substitute your own HTTPS URL.

```sh
git clone https://github.com/YOUR-USERNAME/ense281-lab1.git
```

Open the cloned folder in VS Code and repeat the two local identity settings from Step 2. Cloning already sets up the repository and remote. To work on the existing alternate branch, use `git switch alternate`.

When returning to an existing copy, check `git status`. With a clean working tree, switch to the branch you need and run `git pull --ff-only` to bring in changes you pushed elsewhere. If Git reports diverging histories, ask for help before overwriting work.

## Git and repository reference

| Goal | Command or practice |
| --- | --- |
| Review edits before staging | `git diff` shows unstaged changes to tracked files. |
| Unstage an edit after the first commit | `git restore --staged README.md` keeps the saved file. |
| Inspect a past snapshot | `git show HEAD:timeline.txt` reads the committed version on the current branch. Replace `HEAD` with an earlier commit ID to look further back. |
| Undo a regular commit | `git revert COMMIT_ID` creates a new commit that reverses the selected change. This is reference material only for this lab. |
| Keep generated files out of later projects | Put patterns such as `node_modules/` and `.env` in `.gitignore` before staging. Keep passwords and tokens out of Git. |
| Help another developer use your work | Use descriptive names, small commits and a README tested from a fresh clone. Remove abandoned code and document how to run tests. |

For longer documentation, explore [GitHub wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis). [GitHub Pages](https://pages.github.com/) hosts static sites. Check course sharing rules before including coursework in a public portfolio.

## Personal computer setup

Install only the tools you are missing. Use the **LTS** (long-term support) release of Node.js. Choose the version matching your lab machine if your instructor specifies one.

### Windows

1. Download the [VS Code Windows User Installer](https://code.visualstudio.com/download) for your processor and run it.
2. Install [Git for Windows](https://git-scm.com/install/windows). Keep command-line access and Git Credential Manager enabled.
3. Choose **LTS** and the Windows installer (`.msi`) on the [Node.js download page](https://nodejs.org/en/download). Run the installer with npm included. Skip optional native build tools for this lab.

### macOS

1. Download [VS Code for macOS](https://code.visualstudio.com/download). Open the download and drag Visual Studio Code to Applications.
2. Open Terminal and run `git --version`. If macOS prompts you to install Command Line Tools, complete the installation. You can also run `xcode-select --install`.
3. Download the [Node.js LTS macOS installer](https://nodejs.org/en/download) (`.pkg`) and follow the prompts to install Node.js and npm.

### Linux

1. Install the [VS Code package](https://code.visualstudio.com/docs/setup/linux) for your distribution. Use the Debian package for Ubuntu or Debian and the RPM package for Fedora.
2. Install [Git](https://git-scm.com/install/linux) with your package manager. On Ubuntu or Debian, run `sudo apt update` followed by `sudo apt install git`. On Fedora, run `sudo dnf install git`.
3. On the [Node.js download page](https://nodejs.org/en/download), choose **Linux**, **LTS**, **nvm** and **npm**. Follow the displayed commands in your terminal. If you already use nvm, run `nvm install --lts` and `nvm use --lts`.

After installation, close and reopen VS Code so its terminal can find the tools. Return to [Step 1](#1-check-your-tools) and check all three versions.

---

Adapted from [ENSE 281 Lab 1 by Adam Tilson](https://adamtilson.github.io/labs/ense-281/lab-1/), University of Regina, © 2026 Adam Tilson. The original and this adaptation are licensed under [CC BY-NC-SA 2.0](https://creativecommons.org/licenses/by-nc-sa/2.0/). This version separates personal installation from lab setup, uses Node.js for the program and provides a text-based merge walkthrough and demo checklist.
