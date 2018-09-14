# Instructions for new Development 

## Option 1: Local PrIMP Instance

1. Checkout working copy of code on the your machine. Install Git Bash if on Windows:

    `git clone https://github.com/NCBI-Hackathons/PrIMP.git`

2. Download and install docker on your computer.

* For Mac: https://docs.docker.com/docker-for-mac/
* For Windows: https://docs.docker.com/docker-for-windows/
* For Linux: https://docs.docker.com/engine/installation/ 

    *Go into the Docker "Settings" then "Shared Drives" to allow the containers to read/write data on your computer.*

3. Build the Dockerfile into an image:

    `docker-compose build`

4. The file docker-compose.yml has pre-configured settings appropriate for running a container on a personal machine:

    `docker-compose up`

5. Launching using these docker-compose.yml settings will connect the folders `notebooks/` and `data/` in the container to the corresponding files in your host directory. You will also see a copy of all the files in the `work/` directory. This `work/` copy of everything exists to make sure there is a copy of everthing in the mybinder.org version of the code. 

6. Because changes inside the docker are mirrored on your computer, use git on host machine (not inside the container) to commit and push changes. 

## Option 2: Use MyBinder.org

1. Navigate to Binder:

    https://mybinder.org/v2/gh/NCBI-Hackathons/PrIMP/master?urlpath=lab

    *Note: Replace "master" in the link above with a branch name or commit id to request that Binder to give you a specific version of our codebase. Useful if you don't want to wait for MyBinder.org to rebuild everytime you commit a small change.*

2. Checkout working copy of code:

    `git clone https://github.com/NCBI-Hackathons/PrIMP.git`

3. Change into the tracked code directory:

    `cd PrIMP/`

4. Use git inside the container to push changes 


## Git Quick Guide

0. Tell git who you are:

    `git config --global user.name = "Jane Doe"`

    `git config --global user.email = janedoe@example.org`

1. Create Branch for your changes

    `git checkout -b branch-name-here `

2. Make Changes to files.

3. Check which files have been changed:

    `git status`

4. Stage each of the files to be committed:

    `git add file-name-here`

5. Commit file changes to the branch:

    `git commit -m "Required message about your changes"`

6. Push your changes. Enter your github username and password upon request. 

    `git push`

7. Make a pull request on github.com

8. Integrate latest changes into your version of the code. 

    `git fetch`

    `git merge origin/master`