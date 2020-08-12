## Installation options

There are two options for installing and using PLCC.

1. Install and use PLCC natively. See below.
2. Install and use PLCC through Docker. See [PLCC-in-Docker](https://github.com/ourPLCC/plcc-in-docker).

## Installing PLCC natively
> Version 2.0.0 or above

1. Install Java JDK 5 or higher (we recommend OpenJDK 11).
2. Install Python 3.8 or higher
3. Download a zip of the desired version of PLCC from the [PLCC Releases page](https://github.com/ourPLCC/plcc/releases).
4. Extract the zip to a location where you want the home of PLCC to be located.
5. Identify the PLCC's `src` directory within the directory (or subdirectories) created when you extracted the zip.
6. Define a new environment variable named LIBPLCC whose value is the full path to PLCC's src directory.
7. Add the full path to PLCC's src directory to beginning of the PATH environment variable.
