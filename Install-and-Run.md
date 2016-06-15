This page shows you how to install and run live demonstrations of Java performance problems.

This repo has 5 numbered challenges and there is one numbered folder (01,02,05,06,07) for each challenge.  Inside each numbered folder, you compare the performance of two alternative technical approaches to the same SOA/REST-like processing.  For example, for challenge 02, ```02/load-02a.sh``` is the first approach and ```02/load-02b.sh``` is the second approach to compare.

Each challenge on codegolf.stackexchange.com is for just one numbered folder.
The readme-0?.txt file in each numbered folder offers some clues.

## Step 0: Supported Platforms
These Performance examples should run on any platform.  Tested on MacOS and MS-Windows.  Should work on Linux.

## Step 1: Install Prerequisites
1. Install JDK 1.8 or greater.
2. Maven (http://maven.apache.org).  Make sure 'mvn' is in the PATH.
3. JMeter, 2.13 or greater (http://jmeter.apache.org)

## Step 2: Install and Build War File
  <p>
[Step 2 Screencast](http://g.recordit.co/yb8Otyglc2.gif "Animated GIF of install" target="_blank")  (the perfSandbox name in the screencast is out of date).

1. Clone the repo from github.com:  https://github.com/eostermueller/performanceGolf (or download and unzip).
2. PG_HOME.  The folder with README.md will be referred to as PG_HOME.  The bin, warProject and db folders are siblings f README.md.
3. Build the war file

  <pre>
  cd $PG_HOME/warProject
  mvn clean package
  </pre>
  ...and be sure to look for the "[INFO] BUILD SUCCESS" message and look for the output war file:
  <pre>
  $PG_HOME/warProject/target/performanceGolf.war
  </pre>
  
## Step 3: Configure Environment / Install and Load Database.
  <p>
[Step 3 Screencast](http://g.recordit.co/V7vOn5fR1J.gif "Animated GIF of install" target="_blank")  (the perfSandbox name in the screencast is out of date).

1. Edit the "$PG_HOME/bin/setenv.sh" and add JMETER_HOME and JAVA_HOME locations.
2. Download the latest H2 .zip file (http://www.h2database.com/h2-2016-05-26.zip) to the $PG_HOME/db folder. 
3. cd to the db folder and unzip the file.
4. chmod +x *.sh and start the database:  ./startDb.sh
5. While still in the 'db' folder, run "./loadDb.sh" to populate the H2 database. This script will take a few minutes to run, depending on your hardware.  

    <code>
loadDb.sh will create 200mb of data in the db/data folder.  To change the location, change BASE_DIR in  startDb.sh and restart the db and rerun loadDb.sh.
    </code>
6. Warm up the database by running the 00_warmup (see below for details).  Stop the warmup test after about 3 minutes.  Re-run this warmup any time you restart the DB.
</pre>


## Step 4: Compare Performance of 2 Solutions in Each Numbered Folder
[Step 4 Screencast](http://g.recordit.co/GWDvnNfw3A.gif "Animated GIF to run one test" target="_blank")  (the perfSandbox name in the screencast is out of date).


You will need 4 command prompts to run each test (see html table below for quick reference).  For mac/linux, consider using [Tmux](http://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/ "a tmux blog post with install instructions for mac/linux"), as shown in the screencast, to manage all those prompts.  For MS-Win, we made sure you can double-click to launch all the batch files.

This example shows how to compare the performance of the two tests (a & b) in numbered folder 02.

1. In prompt 1, start the db....might already be started from above.
2. In prompts 2 & 3, 'cd' to the 02 folder.  
3. In prompt 2, run ./startPsWar-02.sh.  Wait till it starts
4. Run ./load-02a.sh in prompt 3. Let it run for a minute or so and get a feel for the performance, then use Ctrl+C to stop it.
5. Run the other load script -- ./load-02b.sh -- and see if it performance better or worse.
6. Answer the questions in the 02/readme-02.txt file.  There might even be some hints in there.

What do these gobbledygook metrics mean?
<pre>
summary + 263689 in    10s = 26368.9/s Avg:     0 Min:     0 Max:    73 Err:     0 (0.00%) Active: 20 Started: 20 Finished: 0
</pre>
The text 
```
10s = 26368.9/s
```
...means that in the last 10 seconds, throughput was 26,368.9 requests per second.  That's fast.  Avg/Min/Max are in ms.  

## Reference
This reference shows the processes that run in each of the four prompts.
Again, the 02 folder is used as an example.

| | script | description | notes | to stop the process |
|---|---|---|---|---|
| 1| ./db/startDb.sh | H2 DB | This same process must be started for all sandboxes (00_warmup, 01, 02, etc...) | Use Ctrl+C |
| 2| 02/startPsWar-02.sh | Spring Boot Jetty Web Server | Startup Script specific to the 02 sandbox | Use Ctrl+C |
| 3| 02/load-02a.sh | JMeter load (via cmd line) | One of two load scripts specific to the 02 sandbox | Use Ctrl+C |
| 4| none | none | Used for checking things out, like using JAVA_HOME/bin/jps to confirm which java processes are running ||




Other notes:

1. Once you start the H2 db with 'db/startDb.sh', just leave it running until the next time you shut down your machine.  This is window 1 in the table above.  If you restart the db, also rerun the 00_warmup for about 3 min.
2. The startPsWar\*.sh files all listen on the same port.  This will keep you from accidentally starting two war files at the same time.  The war file is started when it displays __"Started PerformanceSandboxApp in 9.013 seconds"__
3. If there are any errors, there is a setup issue.  The output of the "./load\*.sh" scripts must always have this:  __Err:     0 (0.00%)__
