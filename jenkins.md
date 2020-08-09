### Install Jenkins from https://www.jenkins.io/
    Download War file
    Save war on a folder in desktop
    Go to jenkins folder and execute Java -jar Jenkins.war
    Grab the password
    Hit Localhost:8080 for Jenkins to show up

### how to restart Jenkins:
    Localhost:8080/restart
### How to get system info
    Localhost:8080/systeminfo


### How to start jenkins on different port
    java -jar jenkins.war --httpPort=9090


### install Jenkins CLI
     Download CLI from here http://localhost:8080/cli/
     Go to CLI location
     java -jar jenkins-cli.jar -s http://localhost:8080 -auth username:password


