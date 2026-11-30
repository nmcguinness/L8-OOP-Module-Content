---
title: "ICA2 - Setting Up GitHub with IntelliJ or GitHub Desktop"
module-code: COMP C8Z03
module-title: Object-Oriented Programming
programme: "BSc (Hons) in Computing in Games Development; BSc (Hons) in Computing in Software Development"
stage: 2
institution: DkIT
author: OOP Teaching Team
academic-year: 2026/27
last-updated: 2026-11-30
doc-type: assessment-guide
related-brief: 2026-27-l8-s1-oop-ica2.md
---

# ICA2 - Setting Up GitHub with IntelliJ or GitHub Desktop

This guide shows you how to set up your ICA2 project as a private GitHub repository, how to commit and push your work, and how to push the show and tell tags. It goes with the [ICA2 brief](2026-27-l8-s1-oop-ica2.md), and covers steps 3, 4 and 10 of Appendix B in more detail.

You write your code in IntelliJ IDEA either way. To send your work to GitHub, use **one** of these two tools:

| Tool | What it is | Good if |
|:--|:--|:--|
| **IntelliJ with GitHub connected** | IntelliJ's own Git and GitHub features. Everything happens in one program. | You want to do everything in IntelliJ |
| **GitHub Desktop** | A separate program from GitHub. You write code in IntelliJ, then switch to GitHub Desktop to commit, push and tag. | You already use GitHub Desktop, or you find it clearer |

Pick one and stay with it. Each part of this guide gives the steps for both tools. You never need to type commands in a terminal.

Follow the parts in order. The whole setup takes about 30 minutes. Do it in the first week of the project, not the night before show and tell 1.

> [!IMPORTANT]
> Your GitHub repository, your tags and your commit history are **must-haves** (brief, section 10). If any of them is missing, your project is not graded.

## In this guide

- [What you need before you start](#what-you-need-before-you-start)
- [Part 1 - Install and sign in](#part-1---install-and-sign-in)
- [Part 2 - Set your name and email](#part-2---set-your-name-and-email)
- [Part 3 - Create the ICA2 project](#part-3---create-the-ica2-project)
- [Part 4 - Put the project on GitHub](#part-4---put-the-project-on-github)
- [Part 5 - Add the lecturer and submit the link](#part-5---add-the-lecturer-and-submit-the-link)
- [Part 6 - Your everyday routine](#part-6---your-everyday-routine)
- [Part 7 - Push a show and tell tag](#part-7---push-a-show-and-tell-tag)
- [Part 8 - Check your repository from a fresh clone](#part-8---check-your-repository-from-a-fresh-clone)
- [Troubleshooting](#troubleshooting)
- [Setup checklist](#setup-checklist)

## What you need before you start

| You need | Details |
|:--|:--|
| A GitHub account | Sign up at [github.com](https://github.com/) if you do not have one. Your college email is fine. |
| IntelliJ IDEA | The version used in the labs. The free version is enough. |
| A JDK | JDK 25, the same as in the module notes. IntelliJ can download one for you in Part 3. |
| The starter code | The three interfaces in the [ICA2 starter folder](ica2_starter/), or the zip on Moodle |
| GitHub Desktop (only if you choose it) | Download it from [desktop.github.com](https://desktop.github.com/) |

Before you start, turn off the AI features in IntelliJ, as described in section 11 of the brief.

## Part 1 - Install and sign in

### If you use IntelliJ

IntelliJ needs Git, a separate program, to track your changes. Lab machines already have it.

1. Open IntelliJ. Go to **Settings > Version Control > Git**. On macOS, **Settings** is under the **IntelliJ IDEA** menu.
2. Click **Test** next to **Path to Git executable**.
3. If IntelliJ shows a version number, Git is installed. Go to step 5.
4. If IntelliJ says Git is not found, click **Download and Install**, then restart IntelliJ and click **Test** again.
5. Go to **Settings > Version Control > GitHub**.
6. Click **+** (Add Account), then choose **Log In via GitHub**.
7. Your web browser opens a GitHub page. Log in if you need to, then click **Authorize**.
8. Go back to IntelliJ. Your GitHub username now appears in the list. Click **OK**.

If the browser login does not work, choose **Log In with Token** instead. Follow the link IntelliJ shows to create a token on GitHub, keep the scopes it selects for you, and paste the token into IntelliJ.

> [!CAUTION]
> A token works like a password. Never put a token in your code, your README or a commit. If you think someone has seen your token, delete it on GitHub at **Settings > Developer settings > Personal access tokens**.

### If you use GitHub Desktop

GitHub Desktop includes everything it needs. You do not install anything else.

1. Install GitHub Desktop and open it.
2. Click **Sign in to GitHub.com**. Your web browser opens a GitHub page. Log in, then click **Authorize**.
3. Go back to GitHub Desktop. If it asks you to configure Git, go to Part 2.

### On a shared lab computer

Sign out when you finish.

- **IntelliJ:** go to **Settings > Version Control > GitHub**, select your account, and click **-**.
- **GitHub Desktop:** go to **File > Options > Accounts** and click **Sign out**. On macOS, it is **GitHub Desktop > Settings > Accounts**.

## Part 2 - Set your name and email

Every commit is stamped with a name and an email address. We read your commit history at the interview, so your real name must appear on every commit. Use the email address of your GitHub account, so that GitHub links each commit to you.

If you do not want your email address to be public, use the private `noreply` address that GitHub gives you. You find it at **GitHub > Settings > Emails**.

### If you use IntelliJ

IntelliJ asks for your name and email the first time you commit (Part 4), in a box called **Git User Name Is Not Defined**.

1. Type your own name, for example `Aoife Byrne`, and your GitHub email address.
2. Tick **Set properties globally**, so you are not asked again on this computer.
3. Click **Set and Commit**.

If IntelliJ does not ask, your name and email are already set on this computer. Check them after your first push (Part 4).

### If you use GitHub Desktop

1. Go to **File > Options > Git**. On macOS, it is **GitHub Desktop > Settings > Git**.
2. Type your own name in **Name**, and choose your GitHub email address in **Email**.
3. Click **Save**.

## Part 3 - Create the ICA2 project

Create the project in IntelliJ, whichever tool you use for GitHub. Use **Maven** as the build system. Maven stores the JUnit library in a file called `pom.xml`, which goes into your repository. This means your project compiles from a fresh clone on any computer, which is a hand-in requirement (brief, section 10).

### 3.1 Create a Maven project

1. Go to **File > New > Project**.
2. Choose **Java** on the left.
3. Fill in the form:

| Field | What to enter |
|:--|:--|
| **Name** | `L8-Y2-OOP-ICA2-STUDENT_NAME`, with your own name, for example `L8-Y2-OOP-ICA2-Aoife-Byrne` |
| **Location** | A folder on your own drive, not OneDrive, Google Drive or Dropbox |
| **Create Git repository** | Leave this unticked. Part 4 does it for you. |
| **Build system** | Maven |
| **JDK** | JDK 25. If you do not have it, choose **Download JDK**. |
| **Add sample code** | Untick it |
| **GroupId** (under **Advanced Settings**) | `ica2` |
| **ArtifactId** | Leave it as the project name |

4. Click **Create**.

The rules for the repository name are in section 10 of the brief. Use only the letters A to Z and hyphens, with no spaces, accents or apostrophes.

> [!WARNING]
> Do not keep your project in a OneDrive, Google Drive or Dropbox folder. These tools sync files while Git is writing them, and this can break your repository.

### 3.2 Add JUnit 5

1. Open `pom.xml` in the top folder of the project.
2. Add this block just before the closing `</project>` tag. If your `pom.xml` already has a `<dependencies>` section, add only the `<dependency>` part inside it.

```xml
<dependencies>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.11.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

3. Click the **Load Maven Changes** button that appears at the top right of the editor. You can also open the **Maven** tool window and click **Reload All Maven Projects**.

The [JUnit in IntelliJ cheat sheet](../../../../shared/cheat%20sheets/cheatsheet_junit_in_intellij.md) has more help if IntelliJ still cannot find JUnit.

### 3.3 Add the starter code

1. In the **Project** tool window, right-click `src/main/java` and choose **New > Package**. Name it `ica2.api`.
2. Copy the three starter files, `HelpDesk.java`, `DeskCommand.java` and `TicketFilter.java`, into the `ica2.api` package.
3. Create a second package called `ica2.model`, in `src/main/java`.
4. In `ica2.model`, create the empty classes `Ticket` and `Agent`, and the empty enums `Status` and `Priority`.
5. Go to **Build > Build Project**. The interfaces now compile.

Your tests go in `src/test/java`, in the same package names as the classes they test.

### 3.4 Add your README and progress log

1. Right-click the top folder of the project, and choose **New > File**. Name it `README.md`.
2. Do the same again, and name the second file `PROGRESS.md`.
3. Type a heading into each file for now, such as `# ICA2 - Help Desk`. Section 7 of the brief lists what goes in each file.

### 3.5 Check the .gitignore file

The `.gitignore` file lists files that Git must not track. Check that there is a `.gitignore` file in the top folder of your project, and that it contains the line `target/`. If there is no `.gitignore` file, create one (**New > File**) and type these lines into it:

```text
target/
.idea/
*.iml
```

The `target` folder and IntelliJ's own settings files are made again on each computer, so they do not belong in your repository.

Do not add `reports` to `.gitignore`. Your coverage report in `reports/coverage/` must be committed (brief, section 6.3).

## Part 4 - Put the project on GitHub

Your repository must be **private**, and named `L8-Y2-OOP-ICA2-STUDENT_NAME`, the same as your project.

### If you use IntelliJ

IntelliJ can create the GitHub repository, make your first commit and upload it, all in one step.

1. Go to **Git > GitHub > Share Project on GitHub**. If you see a **VCS** menu instead of a **Git** menu, the same item is under **VCS > Share Project on GitHub**.
2. Fill in the dialog:

| Field | What to enter |
|:--|:--|
| **Repository name** | `L8-Y2-OOP-ICA2-STUDENT_NAME`, the same as your project name |
| **Private** | Tick it |
| **Remote** | Leave it as `origin` |
| **Description** | `ICA2 Help Desk - COMP C8Z03 OOP` |

3. Click **Share**.
4. IntelliJ asks which files to add to the first commit. Tick the `src` folder, `pom.xml`, `.gitignore`, `README.md` and `PROGRESS.md`. Leave `target` unticked.
5. Type a commit message that follows the [commit message guidelines](https://github.com/nmcguinness/L8-OOP-Module-Content/blob/main/notes/shared/general/commit-message-guidelines.md), for example `chore: add starter interfaces and empty model classes`.
6. Click **Add**.

### If you use GitHub Desktop

1. Close the project in IntelliJ (**File > Close Project**), so that both programs are not changing files at the same time.
2. In GitHub Desktop, go to **File > Add local repository**.
3. Click **Choose**, and pick your project's top folder, the one that holds `pom.xml`.
4. GitHub Desktop says the folder is not a Git repository yet. Click **create a repository** in that message.
5. Check that **Name** is `L8-Y2-OOP-ICA2-STUDENT_NAME`. Leave **Initialize this repository with a README** unticked, and set **Git ignore** and **License** to **None**. You already have a README and a `.gitignore`.
6. Click **Create repository**. GitHub Desktop makes a first commit of your files for you.
7. Click **Publish repository** at the top.
8. Tick **Keep this code private**, then click **Publish repository**.
9. Open the project in IntelliJ again (**File > Open**).

### Check it on GitHub

Open your repository on GitHub. In IntelliJ, IntelliJ shows a link when it finishes. In GitHub Desktop, go to **Repository > View on GitHub**. Check three things:

- The word **Private** appears next to the repository name.
- Your files are there, and there is no `target` folder.
- Click the commit count above the file list. Your first commit shows your GitHub username and picture. If it shows only a plain name with no picture, your email does not match your GitHub account: see Part 2.

> [!CAUTION]
> Your repository must be **private**. A public repository lets other students copy your work, and you are both responsible if they do. If you made it public by mistake, go to the repository's **Settings > General**. At the bottom, under **Danger Zone**, click **Change visibility** and choose **Private**.

## Part 5 - Add the lecturer and submit the link

Do this straight after Part 4. It must be done before show and tell 1. Both steps happen on the GitHub website and on Moodle, whichever tool you use.

### 5.1 Add the lecturer as a collaborator

1. On your repository's GitHub page, click **Settings**.
2. Click **Collaborators** on the left. GitHub may ask for your password again.
3. Click **Add people**.
4. Type the lecturer's GitHub username, `nmcguinness`, and choose it from the list.
5. Click **Add to repository**.

The lecturer appears as **Pending** until they accept the invitation. This is normal, and you do not need to do anything more.

### 5.2 Put the link on Moodle

1. Copy the address of your repository from your browser. It looks like `https://github.com/your-username/L8-Y2-OOP-ICA2-Aoife-Byrne`.
2. Paste it into the ICA2 repository link submission on Moodle.

## Part 6 - Your everyday routine

Each time you finish a method or a group of tests, commit and push. The brief asks for at least 30 commits, made in at least 4 different weeks.

A **commit** saves a snapshot of your work on your computer. A **push** uploads your commits to GitHub. Until you push, we cannot see your work.

> [!WARNING]
> IntelliJ and GitHub Desktop can both show a button that writes the commit message for you with AI (in GitHub Desktop it uses Copilot). Do not use it. It counts as an AI tool under section 11 of the brief. Write every commit message yourself.

### If you use IntelliJ

1. Press **Ctrl+K** (**Cmd+K** on macOS), or click **Commit** in the tool bar on the left.
2. Tick the files you changed. Click a file to see exactly what you changed in it.
3. Type a commit message that follows the [commit message guidelines](https://github.com/nmcguinness/L8-OOP-Module-Content/blob/main/notes/shared/general/commit-message-guidelines.md).
4. Click **Commit and Push**, then click **Push** in the next dialog.

You can also click **Commit** to commit only, and push later with **Ctrl+Shift+K** (**Cmd+Shift+K** on macOS), or **Git > Push**.

### If you use GitHub Desktop

1. Save your files in IntelliJ (**Ctrl+S**, or **Cmd+S** on macOS).
2. Switch to GitHub Desktop, and click the **Changes** tab on the left.
3. Tick the files you changed. Click a file to see exactly what you changed in it.
4. Type a commit message in the **Summary** box at the bottom left. Follow the [commit message guidelines](https://github.com/nmcguinness/L8-OOP-Module-Content/blob/main/notes/shared/general/commit-message-guidelines.md).
5. Click **Commit to main**.
6. Click **Push origin** at the top.

### Working on more than one computer

If you work on a lab computer and at home, push before you leave one computer, and pull before you start on the other.

| | IntelliJ | GitHub Desktop |
|:--|:--|:--|
| **Get a copy on a new computer, the first time** | **File > New > Project from Version Control**, choose **GitHub**, pick your repository, and click **Clone** | **File > Clone repository**, pick your repository on the **GitHub.com** tab, and click **Clone**. Then open the folder in IntelliJ with **File > Open**. |
| **Each time you sit down to work** | **Git > Pull** | Click **Fetch origin**, then **Pull origin** if it appears |

## Part 7 - Push a show and tell tag

A **tag** is a name that marks one commit, like a bookmark. Unlike a branch, a tag never moves: if you make more commits after you tag, the tag still points to the commit you tagged. This is why we use tags. We look at the commit each tag points to, so we see your work exactly as it was at each show and tell and at the hand-in, even if you keep working afterwards.

| Tag | Push it before | Check your work against |
|:--|:--|:--|
| `st1` | Your show and tell 1 lab (Semester 3, Week 12, second lab) | The [show and tell 1 checklist](ica2_show_and_tell_1_checklist.md) |
| `st2` | Your show and tell 2 lab (Semester 4, Week 1) | The [show and tell 2 checklist](ica2_show_and_tell_2_checklist.md) |
| `final` | The hand-in deadline (Monday of Semester 4, Week 2, at 21:00) | The hand-in checklist in section 10 of the brief |

Type each tag name exactly as shown: lower case, with no spaces. We search for these three names, so a tag called `ST1`, `st-1` or `showandtell1` will not be found.

> [!IMPORTANT]
> A tag only marks work that is **committed**. Changes you have not committed are not in the tag, even if they are saved in IntelliJ. A tag on your computer is not on GitHub until you **push** it.

### 7.1 Before you tag

1. Check your work against the checklist for this tag (see the table above).
2. Add your `PROGRESS.md` entry for this show and tell.
3. Commit everything, and push (Part 6). When you finish, the list of changed files must be empty: in IntelliJ's **Commit** tool window, or in GitHub Desktop's **Changes** tab.

### 7.2 Tag in IntelliJ

1. Go to **Git > New Tag**.
2. Type the tag name, for example `st1`. Leave the **Commit** box empty, so that the tag goes on your latest commit.
3. Click **Create Tag**.
4. Go to **Git > Push**. At the bottom of the dialog, tick **Push tags**, and choose **All** from the list next to it.
5. Click **Push**. IntelliJ pushes the tag even if there are no new commits to push.

To tag an earlier commit instead, open the **Git** tool window (**Alt+9**, or **Cmd+9** on macOS) and click the **Log** tab. Right-click the commit you want, choose **New Tag**, then push the tag as in steps 4 and 5.

### 7.3 Tag in GitHub Desktop

1. Click the **History** tab on the left.
2. Right-click your latest commit, at the top of the list, and choose **Create Tag**.
3. Type the tag name, for example `st1`, and click **Create Tag**. The tag now appears next to the commit.
4. Click **Push origin** at the top. GitHub Desktop pushes your new tag with it.

### 7.4 Check the tag on GitHub

Do this every time, whichever tool you use.

1. Open your repository's GitHub page.
2. Click the **Tags** link next to the branch name. If you cannot see it, click the branch list (it says `main`), then click the **Tags** tab.
3. Your tag must appear in the list. If it does not, it was not pushed, and we cannot see it.
4. Click the tag name. GitHub shows your files as they were at that commit. Check that your latest work is there.

### 7.5 Check exactly what we will see

The best check is to download the tagged version, as we do, and run it.

1. On GitHub, open your tag (section 7.4, step 4).
2. Click **Code**, then **Download ZIP**.
3. Unzip it into a new, empty folder, for example on your desktop.
4. In IntelliJ, go to **File > Open** and choose that folder. Wait for Maven to finish loading.
5. Build the project, run `Demo`, and run your tests.

If something is missing, it was not committed or not pushed before you tagged. Fix it as in section 7.6. Delete the test folder when you finish, and do not work in it.

### 7.6 If you tag the wrong commit

**Before the deadline**, you can move a tag. For example, if you tagged `st1` and then fixed a bug you wanted to show, commit and push the fix first. Then delete the old tag and create it again on your latest commit.

**Delete the old tag on GitHub:**

1. On your repository's GitHub page, open the tag (section 7.4).
2. Click **Delete** (the bin icon), and confirm.

**Delete the old tag on your computer:**

- **IntelliJ:** open the **Git** tool window and click the **Log** tab. Right-click the commit that has the tag, then choose **Tag 'st1' > Delete**.
- **GitHub Desktop:** click the **History** tab. Right-click the commit that has the tag, then choose **Delete Tag 'st1'**.

**Create and push the tag again** on your latest commit, as in section 7.2 or 7.3. Then check it on GitHub (section 7.4).

> [!WARNING]
> **After the deadline**, never delete, move or re-create a tag. A tag that is moved after the deadline is treated as late work. If you find a problem after the deadline, ask the lecturer.

## Part 8 - Check your repository from a fresh clone

Your project must compile, and `Demo` must run, from a fresh clone (brief, section 10). Check this before each show and tell and before you hand in. Section 7.5 checks a tag. This part checks your latest work.

1. Clone your repository into a new, empty folder, for example on your desktop. Use the steps for a new computer in Part 6.
2. Open the clone in IntelliJ, and wait for Maven to finish loading.
3. Run `Demo` and your tests.

If something is missing in the fresh clone, it was not committed or not pushed. Go back to your normal project, commit and push the missing file, then try again. Delete the test folder when you finish. In GitHub Desktop, also remove the clone from the list: right-click it in the **Current repository** list and choose **Remove**.

## Troubleshooting

| Problem | What to do |
|:--|:--|
| **Share Project on GitHub** is not in the IntelliJ menu | Check that the GitHub plugin is on, at **Settings > Plugins > Installed**. Then check Part 1. |
| Push fails with "rejected", or GitHub Desktop says there are newer commits on the remote | GitHub has a commit that your computer does not, often because you edited a file on the GitHub website. Pull first (**Git > Pull** in IntelliJ, or **Fetch origin** then **Pull origin** in GitHub Desktop), then push again. |
| Push fails with "authentication failed" | Your login has expired. Sign out and sign in again (Part 1). |
| Commits show the wrong name, or no picture, on GitHub | Your name or email is wrong. Fix it (Part 2). Commits made before the fix keep the old name, so tell the lecturer. |
| The `target` folder is on GitHub | Check that `target/` is in `.gitignore` (Part 3.5). Then delete the `target` folder in IntelliJ's **Project** window, and commit and push the deletion. Maven makes the folder again when you build, and Git now ignores it. |
| "Cannot resolve symbol" for JUnit | Reload Maven (Part 3.2). See the [JUnit in IntelliJ cheat sheet](../../../../shared/cheat%20sheets/cheatsheet_junit_in_intellij.md). |
| You created the repository on the GitHub website instead | That is fine. Clone it (Part 6), then create the Maven project inside the cloned folder. |
| GitHub Desktop does not show changes you made in IntelliJ | Save the files in IntelliJ, then click back into GitHub Desktop. |
| Your tag is not on GitHub | You created the tag but did not push it. Push it (Part 7.2, step 4, or Part 7.3, step 4), then check again. |
| You cannot create a tag because it already exists | You made the tag before. Find it in IntelliJ's **Log** tab, or GitHub Desktop's **History** tab, to see which commit it marks. If that is the wrong commit, and the deadline has not passed, move it (Part 7.6). |
| The tag on GitHub does not have your latest work | You tagged before you committed or pushed that work. Commit and push it, then move the tag before the deadline (Part 7.6). |
| You named the tag wrongly, for example `ST1` | Delete it as in Part 7.6, then create and push the correct tag. |

If you are still stuck, bring your laptop to the lab, or ask on the module forum on Moodle. Write down the exact error message.

## Setup checklist

| Item | Done |
|:--|:--|
| IntelliJ connected to GitHub, or GitHub Desktop installed and signed in | [ ] |
| Your own name and GitHub email set (Part 2) | [ ] |
| Maven project named `L8-Y2-OOP-ICA2-STUDENT_NAME`, with JUnit 5 in `pom.xml` | [ ] |
| Starter interfaces in `ica2.api`, empty model classes in `ica2.model`, project builds | [ ] |
| `README.md`, `PROGRESS.md` and `.gitignore` in the top folder | [ ] |
| Repository on GitHub, marked **Private**, with your name on the first commit | [ ] |
| Lecturer added as a collaborator | [ ] |
| Repository link on Moodle | [ ] |
| A fresh clone builds and runs | [ ] |
| You know how to create, push and check a tag (Part 7), and the tag `st1` is on GitHub before show and tell 1 | [ ] |
