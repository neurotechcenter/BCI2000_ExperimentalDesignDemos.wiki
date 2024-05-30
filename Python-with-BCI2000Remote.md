Python with BCI2000Remote

Note that the current version of numpy breaks psychopy. Use the command pip install "numpy<1.24" to downgrade numpy

This script demonstrates how to start up an instance of BCI2000 from a Python script. It uses [BCI2000Remote](https://www.bci2000.org/mediawiki/index.php/User_Tutorial:BCI2000Remote) to connect to BCI2000 and [PsychoPy](https://www.psychopy.org/) as the stimulus presentation software. It is critical to use events (not states!) when using BCI2000Remote to reflect the activity of a task.

Note that PsychoPy on MacOS is very limited. It is currently not working with the newer Apple Silicon architecture

# Contents

* runme.bat
* Python_BCI2000Remote.m
* Python_BCI2000Remote_mac.m

# Steps

* Setup path and subject name
* Load BCI2000RemoteLibraries
* Set operator path
* Startup BCI2000
* Establish connection to three modules
* Load parameters
* Inspect states and events
* Wait for BCI2000 to start running
* PsychoPy application
  * Set events according to the behavior of the task
  * Set 'Running' state to 0 when task finishes