# Building applications using Apache Maven

Let's build applications using Apache Maven. Apache Maven is a modern build tool which takes the process of building applications to a new level by taking the build process from a regular scripting paradigm to a complete OO process.

To understand how Apache Maven works as a build tool, we first have to understand the regular build process. The regular build process would contain the following procedure -

- Get the source. You may need to download or fetch the source from a source code repository. For this, you might need to know the tag or version of the source code you want to build.
- Prepare a build area. You will probably want to create a set of directories, perhaps according to some standardized directory layout.
- Configure the build. In this step, you will determine what optional components can be built based on the current environment. You might want to set build numbers and version numbers to be included in the build.
- Validate the source code. You may have a standard style guide and you wish to ensure all code conforms to this before you build a release.
- Compile the source code.
- Build the compiled code into libraries potentially including non-code resources such as properties, images and sound files.
- Run the system's tests to validate the build.
- Build the documentation for the software. This may range from something as simple as collecting text files up to processing content through some form of publishing system to produce the documentation in its final form.
- Package up all of the components of the software – code, resources, images, documentation, etc. – into a deployable package. You might need to produce several packages in different formats for different target users.
- Deploy the software to some standard location for use or distribution.
