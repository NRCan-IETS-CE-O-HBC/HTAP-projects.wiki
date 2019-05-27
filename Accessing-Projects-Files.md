**Welcome to the HTAP-projects wiki! This page provides the information on retrieving documentation for specific HTAP projects and research:**

# Method 1: Download from Github
This is a good option to retrieve project info and files when the material is being reviewed and not developed. This method also does not require any installation of git.

1. Navigate to the main project [page](https://github.com/NRCan-IETS-CE-O-HBC/HTAP-projects).
2. Select the project you wish to download from the `Branch` drop-down menu:
***
![](http://drive.google.com/uc?export=view&id=1glWr6Qv6kJgj8wTJ8elqLTwzA3yH0Qwo)
***
3. On the left-hand side select `Clone or download`, then `Download ZIP`:
***
![](http://drive.google.com/uc?export=view&id=1_NlGL0ipVOZT7iLZdFPDpPeCeIA3t8g9)
***
# Method 2: Git Clone
This method is appropriate if you wish to contribute files to projects. It will require installation of git. Instructions to install [git on Windows](https://git-scm.com/downloads).
1. Open _PowerShell_, _cmd_, or _bash_. Navigate to a folder where you wish to save project files. To download the files type the command `git clone https://github.com/NRCan-IETS-CE-O-HBC/HTAP-projects <FOLDER_NAME>`, where `<FOLDER_NAME>` is the name you select for the folder where you will save the documents.
2. Once the download is complete navigate into the folder: `cd <FOLDER_NAME>`
3. Pull the information for the specific project using the command `git checkout <Project_Branch>`, where `<Project_Branch>` is one of the projects from the branch list:
***
![](http://drive.google.com/uc?export=view&id=1glWr6Qv6kJgj8wTJ8elqLTwzA3yH0Qwo)
***
4. All files for that project will now be downloaded to that folder, and will be under versioning control (track what has changed, can submit new changes, etc.). How to use git is beyond the scope of this Wiki, and the interested reader is directed to the numerous online resource.