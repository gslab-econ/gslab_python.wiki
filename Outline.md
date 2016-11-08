### gslab_scons



LB:
 - Allow command line arguments to be passed to the builder calls.
 - Implement checks for mode/release options per https://github.com/gslab-econ/gslab_python/issues/16#issuecomment-258572300
 - SVN export builder
 - Write unit tests for release.py functions
 - We need to rethink how we are doing logging. The current way doesn't seem robust to tracking warnings or errors that occur in code because the log files can be replaced and not everything gets build each time. It's also useful to know how long a given piece of code took to run, but this information gets lost easily in the scons framework. Do we want to create a log file for each build step and store it in some 'log' folder that gets versioned? 
 - Specify scons 2.4 or greater as a requirement. Include scons 2.4 or greater as requirement so that cache format is the same across users (i.e., using 2 alphanumeric directory names instead of the old standard of 1 alphanumeric directory names). Include function to check that cache is formatted appropriately and re-configure if not. See code [here](https://github.com/gslab-econ/gslab_python/files/579151/scons-configure-cache.txt)). 