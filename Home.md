The <b>Robot Framework Hub</b> is a lightweight, zero-configuration web server that provides access to the robot framework test assets on your workstation. Over time, the hub will be expanded to provide services such as a web-based test runner, reporting tools, and tools to aid in the creation of test cases and keywords. 

<a href="https://github.com/boakley/robotframework-hub/wiki/Screenshots">
<img src="https://raw.githubusercontent.com/wiki/boakley/robotframework-hub/images/hub-home_thumbnail.jpg"></img>
<img src="https://raw.githubusercontent.com/wiki/boakley/robotframework-hub/images/hub-search_thumbnail.jpg"></img></a>

### It's crazy easy to get started

    $ pip install robotframework-hub
    $ python -m rfhub /path/to/my/test/suite

For more information see [[Installation]]

### It has a simple streamlined interface

* web: http://localhost:7070/doc/keywords
* api: http://localhost:7070/api/keywords

### It integrates with the amazing brackets editor

Install the [robot framework extension](https://github.com/boakley/brackets-robotframework) for the open source [brackets](http://www.brackets.io) editor, and it will use the hub to get code completion information as well as keyword documentation. For more information see [[Integration With brackets]]


### This is only the beginning...

Features planned for later releases include:

* Web-based front-end to the robot test runner (pybot)
* Web-based dashboard for coordinating testing efforts
* Website for browsing test cases
* Website for browsing test results
* Services to validate the quality of resource and test case files
* RESTful API for all of the above

### More information

Want to look at the source? Check it out here: https://github.com/boakley/robotframework-hub