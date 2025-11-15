* ### Purpose
This is a method to secure usable space and stabilize the operation of the operating system by partitioning a separate operating system onto a hard disk other than the hard disk allocated for the main operating system.

***

* ### HowTo
```
C:\> wsl -l -o
C:\> wsl --install -d <DistroName>
C:\> wsl -l -v
C:\> wsl --export <DistroName> <Exported file name>
C:\> mkdir <Installation path on another hard disk>
C:\> wsl --import <A new distribution name> <Installation path on another hard disk> <Exported file name>
C:\> wsl -l -v
C:\> wsl --unregister <DistroName>
C:\> wsl -d <A new distribution name>
```
***

* ### Help
<img width="480" height="508" alt="image" src="https://github.com/user-attachments/assets/408632db-ebc8-43c9-aeaf-070aa337f9d3" />
<img width="480" height="670" alt="image" src="https://github.com/user-attachments/assets/e31ee076-f790-4dfd-af65-420d6a5272d3" />
<img width="480" height="728" alt="image" src="https://github.com/user-attachments/assets/46882af8-0ce7-4a39-b062-3f9964fa041c" />
<img width="480" height="666" alt="image" src="https://github.com/user-attachments/assets/532ba29b-731d-497b-a935-c8efb061bbbb" />
<img width="480" height="422" alt="image" src="https://github.com/user-attachments/assets/caa4c41c-41c0-4df8-acf5-9bdb3fc44feb" />