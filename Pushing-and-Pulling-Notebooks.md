The ISETBIO Jupyter Hub server (ISETBIO-HUB) is a Cloud service where users can see and run example ISETBIO code. This Wiki describes the organization of the ISETBIO-HUB so you can make effective use of it.

When you login, you are provided with your own copy of our [ISETBIO notebooks](https://github.com/isetbio/notebooks). We use git to manage the ISETBIO notebooks.  This lets us update and sync the ISETBIO notebooks to the server. It also protects our notebooks from server errors and Jupyter user errors.

Normally, the ISETBIO-HUB notebooks are automatically sync'd when you start up on the site (by running a Matlab kernel). So, most users won't do anything special. 

A few users may want more control of the git repository. Here's a little primer for getting started with pulling/pushing notebook changes from/to GitHub.

# Pull
You can pull changes from GitHub into your Jupyter account home folder.  This is located at
```
~/toolboxes/notebooks
```

## Automatic
When you log in and "Start My Server", the server will automatically pull in notebook changes for you.  In order to avoid update conflicts, it will also klobber any changes you have made to our shared notebooks.  The klobber only applies to shared notebooks.  If you have created new flies or folders, these will be untouched.

## Terminal
You can also work with Git from the terminal.  From the "My Server" page, on the right hand side, you can choose
 - New -> terminal

From the terminal, getting changes from GitHub into your working copy should be straightforward:
```
cd ~/toolboxes/notebooks
git pull
```

This will fetch changes from our GitHub repository and apply them to your working copy.  If you have modified shared notebooks, this may produce a conflict and cause Git to complain.

To avoid a conflict, one option is to klobber your local changes and accept whatever is on GitHub.  This would be similar to what the server does for you automatically:
```
cd ~/toolboxes/notebooks
git reset --hard
git pull
```

Again, the klobber will apply only to shared notebooks, not to new files or folders that you have added.

# Push
You can push changes from your working copy up to GitHub to make them available to others.  This is the way to promote a local notebook to a shared notebook.

## Terminal
Pushing changes from the terminal should also be straightforward, plus a few extra steps.

### Config
First is some one-time Git configuration which is slightly annoying.  It wants to know who you are and it wants you to acknowledge some Git behavior that changed recently.
```
git config --global user.email "your_email@example.com"
git config --global user.name "Your Name"
git config --global push.default simple
```

### Add and Commit Files
Now you can add and commit files that you worked on.  If you added or deleted files, you must tell Git about them:
```
git rm the-file-i-deleted
git add the-file-i-added
git commit -m "I deleted a file and added a new file."
```

If you only modified files, you can do a one-line commit:
```
git commit -a -m "I modified some existing files."
```

### Push
Once you have committed changes, you can push the change set to GitHub:
```
git push
```

Git will ask you to enter your GitHub username and password.  Only people with permission may push to our notebooks folder.

Sometimes when you push, Git will complain and ask you to pull first.  This happens when someone else has recently pushed changes that you haven't seen yet.  Go ahead and pull then push and Git should handle the details.
```
git pull
git push
```

## Seeing Changes 
After you so a successful push, you should see your changes in the "My Server" page of the Jupyter web interface.  

Everyone else should see your changes, too, the next time they "Start My Server" or `git pull`.
