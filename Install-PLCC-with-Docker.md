Use these instructions to install PLCC with Docker and for use through Docker.

1. [Install and run Docker](https://www.docker.com/).
2. Start a [PowerShell](https://docs.microsoft.com/en-us/powershell/?view=powershell-7) or an Linux-based terminal.
3. Run a PLCC Docker container in the directory where your PLCC files are located.
    ```
    mkdir mywork
    cd mywork
    docker run -it --rm -v "${PWD}:/home/my/work" ourplcc/plcc
    ```

This last command is how you start the PLCC environment. This one command downloads, installs, and runs a PLCC Docker container. The first time you run the command will be slower than subsequent runs.

After starting the PLCC environment, you are running inside a bash shell within the Docker container. You are running as the `me` user, and your current working direction is `/home/my/work`. Within this shell, you have access to any PLCC, Java JDK, Python, or common Bash command. Also, when you run the above command, the files in your current working directory outside the container are mounted to `/home/my/work` inside the container. So any changes you make to files and directories in `/home/my/work` will be reflect outside the container as well. The reverse is true too. So you can use your favorite development environment in your host machine to edit those same files.

To end your session, issue the `exit` command.

```
exit
```
