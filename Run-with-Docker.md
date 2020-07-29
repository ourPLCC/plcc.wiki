If installed PLCC for use with Docker, open a terminal/PowerShell, position it in the directory with your work, and start the PLCC session.

```
mkdir mywork
cd mywork
docker run -it --rm -v ${PWD}:/home/my/work ourplcc/plcc
```

When you want to end the session, type exit.

```
exit
```