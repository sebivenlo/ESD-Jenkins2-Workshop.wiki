# Configure SonarQube
1. Go to http://localhost:9000 on linux/mac or http://192.168.178.99.100:9000 on Windows.
2. In the top menu bar on the right side click on "Log in".
3. Use user="admin" and password="admin" to log in.
4. A popup menu opens in which SonarQube wants to generate an Access Token.
5. Select a name for the token and click on "Generate".
6. Copy the token and save it somewehere on your machine, we will need it later in Jenkins.
7. Next choose "Java" as your language and "Maven" as your build tool.
8. Click on the "Finish this tutorial" button at the bottom of the page. 

## Configure SonarQube Server in Jenkins
1. In the left menu of Jenkins choose "Manage Jenkins" and then "Configure System".
2. Go to the section "SonarQube servers".
3. Give your server a name.
4. Fill in the URL of your server http://sonarqube:9000.
5. Fill in the saved SonarQube token that you saved earlier in this workshop.
6. Click on the "Save" Button at the bottom of the page.

## Configure SonarQube Scanner in Jenkins
1. In the left menu of Jenkins choose "Manage Jenkins" and then "Global Tool Configuration".
2. In section "SonarQube Scanner" click on the button "Add SonarQube Scanner".
4. Select a name for the Scanner.
5. Click on the "Save" Button at the bottom of the page.  

Next step [Create your first Jenkins item](https://github.com/sebivenlo/ESD-Docker-Workshop/wiki/Create-your-first-Jenkins-Item).

