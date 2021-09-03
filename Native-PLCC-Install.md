# Installation options

There are two options for installing and using PLCC.

1. Install and use PLCC natively. Presented below.
2. Install and use PLCC through Docker. See [plcc-in-docker](plcc-in-docker).

# Install PLCC natively
> Version 2.0.0 or above

1. You need Command Prompt (on Windows) or a Bash shell to run PLCC's scripts.
2. Install Java JDK 5 or higher. We recommend [OpenJDK](https://openjdk.java.net/).
  * Ensure `java` and `javac` are in your PATH environment variable and are available from your shell. If not add the folder that contains `java` and `javac` to your PATH environment variable.
  * Ensure `java --version` and `javac --version` report the same version. If not, in the PATH environment variable, move the folder containing `java` and `javac` to the front of your PATH.
3. Install Python 3.8 or higher
  * Ensure `python` is in your PATH and available in your shell. If not, add the folder containing python to your PATH.
  * Ensure `python --version` reports the version of Python you installed. If not, you may need to adjust your PATH.
4. Download a zip of the desired version of PLCC from the [PLCC Releases page](https://github.com/ourPLCC/plcc/releases).
5. Extract the zip to a location where you want the home of PLCC to be located.
6. Identify the PLCC's `src` directory within the directory (or subdirectories) created when you extracted the zip.
7. Define a new environment variable named LIBPLCC whose value is the full path to PLCC's src directory.
8. Add the full path to PLCC's src directory to beginning of the PATH environment variable.
