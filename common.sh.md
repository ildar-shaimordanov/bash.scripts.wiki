## common.sh

*Draft document*

Script for trapping and processing errors and logging messages

Usage

    $ cat demo.sh
    #!/bin/bash

    . "${0%/*}/common.sh"

    info "Hello, world!"
    date | info

Once running the script `demo.sh` will create directories `tmp` and `log` locally under the script's home directory. All output will be automatically redirected to the log file `log/demo.sh.log`. Each log entry will be prepended with the actual date/time, PID and message level as follows:

    2015/02/25 01:22:34 (20540) (INFO): ==== demo.sh Starting ====
    2015/02/25 01:22:34 (20540) (INFO): Hello, world!
    2015/02/25 01:22:34 (20540) (INFO): Wed, Feb 25, 2015  1:22:34 AM
    2015/02/25 01:22:35 (20540) (INFO): Exit Code=0

The special function `info` writes its arguments (in the first case) or the output redirected from another command (the second case) to the log file. 

There are set of other functions with the same functionality but different logging level:
* `debug`
* `info`
* `notice`
* `warn`
* `die`
* `error`

`die` is the special function that outputs a message and stops the script execution immediately. 
`error` logs a message out to the log file but continues the script execution. 

