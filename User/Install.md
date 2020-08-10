## Installation options

There are two options for installing and using PLCC.

1. Install and use PLCC natively. See below.
2. Install and use PLCC through Docker. See [PLCC-in-Docker](https://github.com/ourPLCC/plcc-in-docker).

## Installing PLCC natively

1. Install Java JDK 5+
    - Download and install Java JDK 5+. We recommend installing a version of [OpenJDK](https://openjdk.java.net/).
    - Define a JAVA_HOME environment variable whose value is the full path to the JDK's installation directory.
    - Add $JAVA_HOME/bin (on Linux) or %JAVA_HOME%\bin (on Windows) to the front of your PATH environment variable.
    - Confirm your installation by opening a new terminal and entering `javac -version` and `java -version` and checking that they report the correct and same version number.

2. Install Python 3+
    - Download and install [Python 3+](https://www.python.org/). 
    - Add the full path to the directory containing the python command to the front of your PATH environment variable.
    - Confirm your installation by opening a new terminal and entering `python --version` (Windows) or `python3 --version` (*NIX) and checking that it reports the correct version number.

3. Install git
    - Download and install [Git](https://git-scm.com/).
    - Confirm your installation by opening a new terminal (git-bash on Windows) and entering `git --version` and checking that it reports the correct version number.
     On MacOS, you get Git if you install Xcode and its command line additions.

4. Clone ourPLCC/plcc
    - Open a terminal (git-bash on Windows).
    - Change directories to the location where you want to install plcc. For example, maybe your home directory.
        ```
        cd
        ```
    - Run the following commands
        ```
        git clone https://github.com/ourPLCC/plcc.git
        cd plcc
        pwd
        ```

5. Configure environment variables
    - `LIBPLCC` -- Create a new environment variable named LIBPLCC and set its value to the path printed by `pwd` in the last step.
      On Windows, you will need to replace `/` with `\` in the path printed by `pwd`.
    - `PATH` -- Add `$LIBPLCC/Bash` (on Linux) or `%LIBPLACC%\Batch` (on Windows) to the front of your PATH environment variable.
    - Confirm your installation by opening a new terminal and entering `plccmk`. It should report something OTHER than "command not found".
