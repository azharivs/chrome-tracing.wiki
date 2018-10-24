To discover chorme bugs, we need to trace it continuousely for a long time with several executions of user action. To do this, we need to have an automated and online mechanism to detect performance issues in run time so that we can trace that period of time with LTTng. For this demo, we will collect JSON and CTF traces of navigation as follows:

1- Create a snapshot LTTng session (use 'snapshot_trace.txt')

2- Download the code of the local server (python)

3- Create the output directory (named 'out'), and execute: "python server.py out"

4- Download the code of jank finder, and execute "python jank.py"

5- Launch chrome with the flagship navigation "% --enable-navigation-tracing --trace-upload-url=http://localhost:8080"

The traces are produced in the directory 'out'. To speed things up, there is a piece of code to test chrome. In chrome extensions, activate the developer mode, load an unpacked extension and install  the extension.
Now, you have to wait to receive plenty of traces. To control the sites that it navigates, use alexa.json

![](/home/majid/Desktop/n1.png)

![](/home/majid/Desktop/n2.png)