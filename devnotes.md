# Development Notes

This is little notebook keeping an unordered list of things I have encounted when developing LoSTanSible.

### Checkout Dockerfile from other repo into my master

The Dockerfile from waleeka's modern-deep-learning-docker Github repo served as a basis for my ow setup. Below I list the steps how to retrieve the Dockerfile from the repo instead of copy&paste.

Rationale: Later updates on the file are just a merge step away.

```
git remote add mdl-docker https://github.com/waleedka/modern-deep-learning-docker.git
git fetch
git checkout mdl-docker/master -- Dockerfile
```

### Merge Dockerfile updates from other repo into my master

*<to be completed>*


### Install StarUML3 under Windows without Installer

1. Download StarUML3 from http://staruml.io/download
1. Open the `StarUML Setup 3.0.1.exe` using 7zip.
1. Copy the content of `\$PLUGINSDIR\app-64.7z\` in directory of you choice
1. Start `StarUML.exe`


### Using virtualenv in Docker under Windows

The regular call
```
virtualend my_project
```
does not work when the shared directory is located on the windows host. Rather use the ``--always-copy`` option
```
virtualend --always-copy my_project
```
