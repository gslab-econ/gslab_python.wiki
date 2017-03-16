# Improvements

  *  Consider adding functionality to print SCons tree in state_of_repo logger (see [here](https://github.com/gslab-econ/gslab_python/issues/34#issuecomment-275198373)). 
  *  Create tool/emitter to specify raw data downloads as sources 'dynamically' (see [here](https://github.com/gslab-econ/gslab_python/issues/27#issuecomment-277489137)). 
  *  See if there is a way to force scons to rebuild a target if that target has been modified (see [here](https://github.com/gslab-econ/gslab_python/issues/27#issuecomment-277489137)). 
  * Address potential problems in gslab_scons [raised during a testing review](https://github.com/gslab-econ/gslab_python/pull/49#issuecomment-284099311).
  * Consider adding integration tests for gslab_scons builders. Be mindful of Windows-specific issues. 
  * The release.py function doesn't always ignore files properly when considering what is versioned or not (congress_text is an example of this). Also, its annoying to keep ignoring large versioned files if there are a lot of them. So an option to a batch ignore for individual files and a separate ignore for total commit size could be nice. It also would be nice if it recognized that the files were already versioned, and not ask about those, but only ask about new versioned files (need to think about this part some more though).
  * We should use ZIP 64 compression in the release script. Found in gslab-econ/congress_text#177.
