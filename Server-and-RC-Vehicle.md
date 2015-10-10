Server
---
**Premise**

The server is based on Apache 2.4.12 for Ubuntu and was placed on an Intel NUC, which runs when the computer is booted up. The idea is, every time we get data, we put it onto a SQL Database running locally on the NUC. When the mission is over and all of the data has successfully been put into the database, the NUC will place the .db file into Apache's root folder, which is visible and accessible via the server, which can then be pulled from for processing. It is currently viewable at 72.47.166.105:8080, but only when it's online.

**Steps for Setup**

* Installed necessary files, including SQL and Apache. This was done using simple `sudo apt-get install mysql-server` and `sudo apt-get install apache2` commands in the shell.
* The SQL code has already been written by Cameron, but will change if needed based on the real world data. Since these will be the same since it's using the same data, we will be collaborating on how to do this code.
* To make the server publicly available, I port forwarded the router to my server on port 8080.
* Once the server was going, it was only a matter of slapping together the ugliest but simplest front page you've ever seen. The .db files are accessible on 72.47.166.105:8080/data.
* The next step will be to write a script that will save all of the data to the SQL server and place it into the Apache root folder, then, when it detects a connection, will boot up the server so the data can be accessed.

**Questions/Concerns**

* In certain situations/areas, including school routers, we won't be able to port forward and therefore the data won't be accessible. We will have to use our own router or set up a wifi hotspot with cellular data, but then the domain/IP address will also change. This will mean we'll have to manually enter the IP address each time we upload from a different location.
* Cameron's code is based on pull requests and not push requests from my server. This means that Cameron will have to pull at a specific time (when it's connected and finished saving to a .db file) or else he won't get any data returned from the server, or even worse, get the wrong data entirely.

**Other Comments**

* Note that SQL and Apache are all run using their default settings. There was simply no reason to change it.
* I used port 8080 because Suddenlink blocks any incoming requests on port 80, along with several other commonly used ports. This took a lot longer than I wanted it to, mainly because I had to do a lot of extra work to even access my router (it's made by Apple, if that's any indicator.)

RC Vehicle/ArduRover
---
**Premise**

Our idea for the project includes remotely directing the RC Vehicle by using a computer. Therefore, we decided on using ArduRover, which utilizes open source software and a GPS module/Autopilot module, because it is proven to work. All of its relevant information can be seen [here](http://rover.ardupilot.com/).

**Steps for Setup**

* [View ArduRover's step by step instructions.](http://rover.ardupilot.com/wiki/apmrover-setup/)

**Questions/Concerns**

* This part of the project, if nothing else, will serve as a proof of concept. We have concerns stemming from the RC car itself and whether it will be capable of fulfilling the role we want it to. If it ends up not being compatible and the need for a more specific RC vehicle arises, we can still say that we have an RC vehicle capable of being controlled through a computer which we can show on demo day.

**Other Comments**

* The GPS module is a 3DR UBlox Module.

**Status**

* The final product had some unforeseeable issues I couldn't fix. The steering servo was stuck turning right and thus the car was continuously doing circles. The issue is hopefully with the car (being that it was an old junk car we found in storage), as the other option is that the Pixhawk is fried, meaning that's an expensive part to replace.

UPDATE
---
Due to time constraints, we had to drop the use of the car. We will solely be focusing on GPR.