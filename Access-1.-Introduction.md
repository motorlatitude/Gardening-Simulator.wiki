## What is Git?
Git is a version control system. It allows us to share files without trampling on each others toes. Any changes you make will be local and will need to be uploaded to the cloud where the changes will be combined with main project. This system allows people to work on the same files at the same time and will allows us to merge those files together as needed. 

To understand the basics of git I recommend having a quick read of the about section on the git website https://git-scm.com/about.

## What is git-lfs?
Git is designed to handle small files for coding projects, it doesn't like dealing with big resource files such as images, 3d objects, music, etc. Unfortunately these kind of files are prevalent when developing a game and we need a way to filter out these big files and store them somewhere else as GitHub imposes strict storage and bandwidth limitations.
Git-lfs (LFS is short for Large File Storage) replaces any of the big files with reference files that are just small text files that will point to where these large files are stored. In our case these files will be store in a Google Drive share.
For a more detailed look at git-lfs I recommend having a look at the project website https://git-lfs.github.com/.