This page contains random thoughts about how to execute robot tests via the hub. 

**Note: none of this has been implemented yet**

## Restful interface

### Create a new job

    POST to /api/jobs with a body that defines the job to run:

    { 
      cwd: '/path/to/some/folder',
      command: ["python","-m","robot.run","--variable","FOO:BAR", "...", "tests"],
      user: "username to associate with this test",
      comments: "freeform text field"
    }

Returns a job id

### get job status

    GET /api/jobs/<job id>

Returns a JSON document like:

    {
      running: false,
      status: <exit code>
      config: <the dictionary that was POSTed to create the job>
    }

### Get stdout/stderr:

    GET /api/jobs/<job id>/output

Returns a JSON document:

    {
      stdout: "...",
      stderr: "..."
    }

The problem with the above is you lose the order that stdout and stderr is interleaved. Is that really a problem?

Returns the requested file


## Web interface

### See list of all jobs

    GET /jobs

Returns a web document that lists all jobs. The output should include pass/fail information, and perhaps links to the log, report and output.xml files. The Jenkins dashboard with the robot framework plugin is similar to what we should do here. 

    GET /jobs?running=true
    GET /jobs?running=false

Returns a web document that only lists running jobs, or only lists stopped jobs

### See web page of single job

    GET /jobs/<job id>

Returns a web page with the command that was run, the status, and the normal console output. If the test is running, the page should provide live update of the console output. If it has stopped, links to the log, report and output.xml. Maybe show a trend graph of all tests with the same exact parameters. 

### See log, report or output.xml

    GET /jobs/<job id>/log.html
    GET /jobs/<job id>/report.html
    GET /jobs/<job id>/output.xml


## Open questions

Should creating a job automatically start it, or should that be a two-step process? ie: create it in one step, then call the "start" method in a separate call. This would make it possible to define a job and then run it as many times as you want. 