This chapter lists some specific build case. These specific build case are not relevant for every build configuration. However, some third party libraries require some specific tools which shall be listed in the following:

# Options to Obtain Third-party Libraries

This project may involve some third-party libraries. These libraries have optional checkout folders that can be found at `sources/jvxLibraries/thirdparty`.
Two options exist how these librries can be obtained:

1) Projects obtained using Git: These projects can be found in `sources/jvxLibraries/thirdparty/git`,
2) Projects obtained from public web space: These projects can be found in `sources/jvxLibraries/thirdparty/web`.

In both cases, the cmake build system involves a shell script that is written in bash format. On windows, a bash script does not run in the command shell or a power shell. However, since a user typically involves a git bash to contact the git servers, the git bash is also involved for these commands.
