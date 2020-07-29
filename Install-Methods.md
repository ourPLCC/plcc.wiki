There are two ways to install PLCC: [for use with Docker](Install-PLCC-with-Docker) or [for use natively](Install-PLCC-Natively). To help you decide, here is a comparison.

## For use with Docker

- PRO: The installation process is simple --- You run a single Docker command.
- PRO: Dependency isolation --- PLCC's dependencies cannot interfere with those of another application running on your system.
- CON: Requires Docker to be installed and running to use PLCC. Depending on your operating system and your machine, Docker may be challenging to install and may consume a decent amount of resources (typically 4GB+ of main memory).
- PRO/CON/PRO: You can extend the PLCC environment with other applications, but this requires Docker know-how to persist these changes. But once you do, you can share your custom image with others allowing them to have the same exact environment as you!

## For use natively

- PRO: Docker does not need to be installed and running.
- CON: The installation process is manual and error prone.
- CON: PLCC's dependencies may conflict with those of other applications. For example if you currently have an application that requires a different version of Python to be installed, you may break the other application by installing PLCC. Similarly, by installing another application that installs a different version of a dependency of PLCC, you may break PLCC.

## Our recommendation

If you can reasonable use Docker, do so. If not, try the native setup.