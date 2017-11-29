Welcome to the Jenkins Workshop! 

Please use the sidebar or the links at the bottom of each page to navitage trough the wiki.

Some hints before starting the Workshop:
1. Please shutdown the PostgreSQL service if it is running. It could get in conflict with the ports. After stopping the docker images you could restart your service.
2. To use SonarQube you require at least 8 GB RAM. If you do not have that. You could skip the SonarQube parts and shoutdown the running Docker image after running the Docker-compose file.
3. Sometimes it happens that SonarQube do not get any connection. That could be read inside the consol output of Jenkins. Than change the configuration and remove the SonarQube settings, so that you can work through Jenkins.
4. If you are using Docker Toolbox on Windows it coulod be that you have a different IP. Please check that. Than you just have to add the parts after the double dot.
5. If you are using the Docker Toolbox all Docker comands used in this Workshop need to be executed in the Docker Toolbox Commandline Window.

To start with the workshop please go to [Installation](Deployment-of-the-environment).
