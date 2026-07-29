# Best Practices

Firefly is a shared resource used by many people. The (poor) behavior of one application can impact the performance of others if the application causes the network or fileserver to degrade.

It is everyone's responsibility to ensure the cluster remains healthy and accessible for all.

Below is a collection of best practices that help ensure the cluster performs well.

Happy computing!


# Containers

Python applications and conda environments access a tremendous number of files. On a network file system this creates many small metadata requests that severely impacts the performance of the application and can impact the experience of other users.

As much as possible, these applications should be placed inside a container. Since a container appears as a single file to the operating system, the number of metadata requests is significantly reduced.

On firefly, `apptainer` can be used to run containers:

```bash
$ ml load apptainer
$ apptainer --version
apptainer version 1.5.2
```

# VS Code Settings

VScode defaults to scanning your directories and monitoring when files change. This also leads to many metadata requests to the file server. The following settings reduces these requests:

```
"files.watcherExclude": {
    "**": true
},
"search.exclude": {
    "**/.git": true,
    "**/.conda": true,
    "**/.*": true,
    "**/scratch": true, 
    "**/.snapshots": true,
},
"search.followSymlinks": false,
"search.useIgnoreFiles": true,
"search.useGlobalIgnoreFiles": true,
"search.quickOpen.includeSymbols": false

```