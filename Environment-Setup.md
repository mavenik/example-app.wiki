## Operating System
*Required to run everything*

Linux or macOS. Windows users can use Ubuntu via [WSL](https://learn.microsoft.com/en-us/windows/wsl/install).

## Docker Desktop setup
*Required to run Laravel components*

1. [macOS](https://docs.docker.com/desktop/install/mac-install/)
2. [Ubuntu/Debian](https://computingforgeeks.com/how-to-install-docker-on-ubuntu/?expand_article=1)

## Laravel Setup
*Required to learn this course*

Execute the following on your Linux/MacOS terminal. [Official Laravel doc for reference](https://laravel.com/docs/10.x/installation#getting-started-on-linux) (do not scroll once the page is loaded)

1. `docker context use default`
2. `curl -s https://laravel.build/example-app | bash`
3. `cd example-app`
4. `./vendor/bin/sail up`

**Bonus step** - Add a bash alias so that you can run sail with `sail` instead of `./vendor/bin/sail`

1. Open `~/.bashrc` and add this line to it

    `alias sail='[ -f sail ] && sh sail || sh vendor/bin/sail'`
2. Save file
3. Start a fresh terminal to check if this works

        cd example-app
        sail up

**Note** - DO NOT setup php, composer, artisan, apache2, mysql, etc separately. It is all included in your *sail* setup already.

## Git setup
*Required for code versioning*

1. Check if Git is installed

    `which git`

2. Install Git

    2.1 Ubuntu/Debian

    `sudo apt install git`

    2.2 macOS
    
    `brew install git`

## Code editors
*Required for writing code*

### Vim
1. Check if Vim is installed

   `which vim`

2. Install Vim

    2.1 Ubuntu/Debian

    `sudo apt install vim`

    2.2 macOS

    `brew install vim`

3. [Vim tutorial for beginners](https://www.youtube.com/watch?v=ggSyF1SVFr4)

### VSCode
1. [Download and Install](https://code.visualstudio.com/download)
2. [Using VSCode with WSL](https://code.visualstudio.com/docs/remote/wsl)
3. [VSCode tutorial for beginners](https://www.youtube.com/watch?v=B-s71n0dHUk)

## Github profile
*Required for hosting code repositories*

Sign up with Github at https://github.com

## Setup SSH authentication for Github
*Required to securely push commits*

1. [Generate SSH key](https://docs.github.com/en/github-ae@latest/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
2. [Add SSH key to Github account](https://docs.github.com/en/github-ae@latest/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

## Create an example-app repository on Github
1. Login to https://github.com
2. Select new repository from left pane

![](https://docs.github.com/assets/cb-34248/mw-1440/images/help/repository/repo-create-global-nav-update.webp)

3. Create a repository with name `example-app` and initialise it WITHOUT a Readme file

![](https://github.com/mavenik/example-app/assets/717284/e68b8275-cfd8-4d05-8e35-9e8c16ffc25c)

4. Copy SSH URL of your repository

![](https://github.com/mavenik/example-app/assets/717284/f8136468-8186-468b-aa47-971116bde03e)


## Initialize your local code with git
1. `cd example-app`
2. `git init`
3. `git config user.name <your name E.g. Nikhil Lanjewar>`
4. `git config user.email <your email linked with Github account>`
5. `git remote add origin <SSH URL E.g. git@github.com:mavenik/example-app.git>`

## Push your first commit
1. `git add .`
2. `git commit -a -m 'First commit'`
3. `git branch -M main`
4. `git push -u origin main`
