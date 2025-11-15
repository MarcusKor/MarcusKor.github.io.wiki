* ### Purpose
This is a way to secure and stabilize space for a separate Docker image container on a hard disk other than the one allocated to the main operating system.

***

* ### HowTo
```
C:\> start /w "" "Docker Desktop Installer.exe" install -accept-license \
 --installation-dir=<Installation path> \
 --wsl-default-data-root=<Installation path of docker images for wsl> \
 --windows-default-data-root=<Installation path of docker images for windows>
```

***

* ### Help
<img width="640" height="469" alt="image" src="https://github.com/user-attachments/assets/81a633ee-4413-4cc0-bff2-595ac1436331" />
