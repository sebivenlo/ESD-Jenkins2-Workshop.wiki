# Access SonarQube 
1. Go to http://localhost:9000 or http://192.168.99.100:9000 if you use Docker Toolbox.
2. In the top menu bar on the right side click on "Log in".
3. Use user="admin" and password="admin" to log in.
4. A popup menu opens in which SonarQube wants to generate an Access Token.
5. Specify a name like "SonarQube token" for the token and click on "Generate".
6. Copy the token and save it somewehere on your machine, we will need it later in Jenkins and click on "Continue".
7. Next choose "Java" as your language and "Maven" as your build tool.
8. Click on the "Finish this tutorial" button at the bottom of the page. 

## Configure SonarQube Server in Jenkins
1. In the left menu of Jenkins choose "Manage Jenkins" and then "Configure System".
2. Go to the section "SonarQube servers".
3. Give your server a name like "SonarQubeServer".
4. Fill in the URL of your server http://sonarqube:9000.
> That has to do with the docker network which was created by executing the docker-compose file. It is an intern network address.

5. Fill in the saved SonarQube token that you saved earlier in this workshop.
6. Click on the "Save" Button at the bottom of the page.

## Configure SonarQube Scanner in Jenkins
1. In the left menu of Jenkins choose "Manage Jenkins" and then "Global Tool Configuration".
2. In section "SonarQube Scanner" click on the button "Add SonarQube Scanner".
4. Select a name for the Scanner like "SonarQubeScanner".
5. Click on the "Save" Button at the bottom of the page.  

Next step [Create your first Jenkins item](Create-your-first-Jenkins-Item).

