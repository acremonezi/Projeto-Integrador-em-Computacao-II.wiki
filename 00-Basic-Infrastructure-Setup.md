# 01 - **Docker Basics**


01.1 **Docker Install**

   1. Install Docker: https://docs.docker.com/engine/install/
      1. **Quick Links:**
         1. Fedora Linux: https://docs.docker.com/engine/install/fedora/
         2. Ubuntu Linux: https://docs.docker.com/engine/install/ubuntu/
   2. Install Docker Compose: https://docs.docker.com/compose/install/


01.2 **Docker Basics**

03.1. **Startup the containers by running the command bellow:** 

   `docker-compose up -d`

03.2.  **Examples of others Docker Compose commands:**

   1. To see the containers status:  `docker-coompose ps`
   2. To stop the containers:  `docker-compose stop`
   3. To list other commands available:  `docker-compose --help`

03.3.  **Enjoy it and have fun!**


# 02 -  **Git Basics**

02.1. **Git Install**

1. Fedora Linux: `sudo dnf install git`
2. Ubuntu Linux: `sudo apt install git`

02.2. **Git Setup**
1. `git config --global user.name YOURNAME`
2. `git config --global user.email "YOUR GITHUB EMAIL"`

02.3. **Set “Visual Studio Code” as default editor**
1. `git config --global core.editor "code --wait"`
2. `git config --global -e` e adicionar a linha de código abaixo
3. ```
   [diff]
   tool = default-difftool
   [difftool "default-difftool"]
   cmd = code --wait --diff $LOCAL $REMOTE
   ```

02.1. **Clone this Git repository**

`git clone https://github.com/acremonezi/Projeto-Integrador-em-Computacao-II`

02.2.  **Examples of others Git commands:**

   1. Add files to stage area:  `git add .`
   2. Commit:  `git commit -m "descrição do commit"`
   3. Push changes to your-branch: `git push origin your-branch`


