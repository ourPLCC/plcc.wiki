# PLCC-in-Docker

A Docker image containing PLCC and its dependencies.

# Getting started

The following command downloads, installs, and runs a PLCC container with access to the files in your current working directory.

```bash
docker run -it --rm -v "${PWD}:/workdir" ourplcc/plcc-in-docker:latest
```

The first time you run this command will take a bit of time to download the plcc-in-docker image. Subsequent runs will be much faster.

After running, you'll be running in a Bash shell running inside a linux-based Docker container with PLCC, Java, and Python pre-installed. At this point you can use editors inside or outside the container to modify your files. Inside the container you have access to all of the PLCC commands, Java (javac and java), and Python.

```bash
plcc --version
javac --version
java --version
python --version
```

When you are done, exit the container.

```bash
exit
```

You can also run specific commands inside the container and immediately exit after it completes. For example, if you had a `grammar` file in your current working directory, you could run PLCC on that file as follows:

```bash
docker run -it --rm -v "${PWD}:/workdir" ourplcc/plcc-in-docker:latest plcc grammar
```

# Upgrading to a new version

When a new version of the image comes out, you won't immediately receive it because Docker caches the version that it first downloaded. To get the most recent image, run the following command.

```bash
docker pull ourplcc/plcc-in-docker:latest
```

Now the new image will be used the next time you run plcc-in-docker.

# Versions and Docker tags

The version number of PLCC-in-Docker mirrors that of PLCC. So PLCC-in-Docker v2.0.1 contains PLCC v2.0.1.