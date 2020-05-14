If installed PLCC for use with Docker, open a terminal/PowerShell, position it in the directory with your work, and start the PLCC session.

```
mkdir mywork
cd mywork
docker run -it --rm -v ${PWD}:/home/my/work ourplcc/plcc
```

When you wnat to end the session, type exit.

```
exit
```

If you installed PLCC for native use, open a terminal/PowerShell, and position it in the directory with your work.

```
mkdir mywork
cd mywork
```

You are ready to work.

Here's a summary of the PLCC commands:

```
plcc                    runs plcc.py on 'file'
plccmk [-c] [file]:     runs plcc.py on 'file' and uses javac to compile all
                            of the resulting Java files in the Java directory.
                        The optional '-c' flag will remove all previous
                            Java files if there were any
                        The 'file' name defaults to 'grammar'
scan:                   Runs the Java/Scan program (only scan for tokens)
parse:                  Runs the Java/Parser program (only scan and parse)
rep:                    Runs the Java/Rep program
                            (scan, parse, and enter read-eval-print loop)
rep-t:                  Runs the Java/Rep program with the trace flag
```