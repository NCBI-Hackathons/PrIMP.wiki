Instructions for new Development Environment. 

Navigate to Binder:

https://mybinder.org/v2/gh/NCBI-Hackathons/BadStomach/master?urlpath=lab

Setup Git:

`git config --global user.email "you@example.com"`
`git config --global user.name "Your Name"`

Checkout working copy of code:

`git clone https://github.com/NCBI-Hackathons/BadStomach.git`

Change into the tracked code directory:

`cd BadStomach/`

Create Branch for your changes

`git checkout -b branch-name-here `

Make Changes to files.

Check which files have been changed:

`git status`

Stage each of the files to be committed:

`git add file-name-here`

Commit file changes to the branch:

`git commit -m "Required message about your changes"`

Push your changes. Enter your github username and password upon request. 

`git push`

Ask Ken to merge the changes. 

Request the latest version of the code from github:

`git fetch`

`git merge origin/master`

Create a new branch as shown above.



