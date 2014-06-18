To start the robot framework hub as a standalone server, open up a prompt and run the following command:

    $ python -m rfhub

This will launch the server, which will listen on port 7070. The server will have access to all built-in keywords, as well as some common installed libraries. For example, if you have Selenium2Library installed, it will be found by the hub.

You can have the hub scan additional folders for resource files and libraries by providing the path one or more folders on the command line. 

For example, if you have keywords in `/projects/automation/keywords`, you could start the server like this:

    $ python -m rfhub /projects/automation/keywords

