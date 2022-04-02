# 01 - **Docker Basics**


01.1 **Docker Install**

   1. Install Docker: https://docs.docker.com/engine/install/
      1. **Quick Links:**
         1. Fedora Linux: https://docs.docker.com/engine/install/fedora/
         2. Ubuntu Linux: https://docs.docker.com/engine/install/ubuntu/
   2. Install Docker Compose: https://docs.docker.com/compose/install/



01.2. **Startup the containers by running the command bellow:** 

   1. Startup the containers: `docker-compose up -d`
   2. Startup and Recreate the containers: `docker-compose up -d --force-recreate`
   3. Run only MySQL container: `docker-compose -f docker-compose-mysql.yml up -d`

01.3.  **Examples of others Docker Compose commands:**

   1. To see the containers status:  `docker-coompose ps`
   2. To stop the containers:  `docker-compose stop`
   3. To list other commands available:  `docker-compose --help`
   4. Clean/Reset everything: `sudo docker system prune -a`
   5. Build the images: `docker-compose build`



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


# 03 -  **SSH Key**

1. To check if its alreary exist: `ls -al ~/.ssh`
2. To generate it: `ssh-keygen -t rsa -b 4096 -C "YOUR GITHUB EMAIL"`
3. To see your SSH Publick Key: `cat ~/.ssh/id_rsa.pub`