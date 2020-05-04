The Openroberta server is a lightweight server and build as small as possible (but there is room for improvements :-). Many people are interested in running a private server. In spite of the fact that we encourage people to use our server at https://lab-openroberta.org we assist people doing that. Reasons could be, for example, not to rely on the internet access as provided by a school for a teacher or to become familiar with server technology for an experienced user. Thus there is a need for a good **How to run a private server** in our project.

There are some very short remarks how this can be done in the `README.md` at the root of our git repository and the `README.md` in our `docker` folder. But this only lists commands without any explanation why this is needed and what pitfalls are possible. We would like to have a howto, that

* describes the needed tools and their installation (git, java, maven, ...) at least for a (very) small number of well-known Linux variants (ubuntu, raspian)
* explains the file system structure of the git repository
* the generation of the binaries with maven
* exporting an instance of the lab into an export folder
* running the exported instance

As a first step we would like to treat Linux systems only. Doing this for Windows10 is not a big deal, the main effort is the tool installation, with git you get a unix-like bash for free, so that almost everything written for Linux can be used for Windows10, too. But this is not required.

What is needed urgently is a clean description, how to do that for RaspberryPi's, especially the documentation of possible pitfalls (resource limitations, Wifi access problems, setting up a web server as nginx/apache2). As we encountered many of these problems, we can help here. As a last (but not least) part we would like to get a description how a binary image can be generated, that runs the generated server on power-on of a Raspberry and shutdowns the server gracefully on power-off. We have implementations for that, of course, that can be analyzed for the documentation.