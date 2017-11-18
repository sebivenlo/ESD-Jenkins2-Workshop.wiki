# First Jenkins Configuration
1. Open your browser and point to http://localhost:8080 or http://192.168.99.100:8080. 
<<<<<<< HEAD
1. Go to the "docker_home/secrets" folder on your machine. (For windows: HOMEPATH\jenkins_home
=======
2. Go to the "docker_home/secrets" folder on your machine. (For windows: <HOMEPATH>\jenkins_home
>>>>>>> 967cbaaed105e6b3fbe160d5c97b14c7967e0234
linux/mac: ~/jenkins_home)
3. Open the file "initialAdminPassword" and copy the String in it.
4. Paste the string with the password in the input field of jenkins and click "next".
5. At the first start of jenkins choose the option "Install default plugins".

## Install SonarQube and Deployment plugin
1. In the left menu of Jenkins choose "Manage Jenkins" and then "Manage Plugins".
2. In the top bar click on "Available" and then search for "SonarQube Scanner for Jenkins" and click on the radio button in front of the plugin, do the same for the "Deploy to container Plugin".
3. Click on the "Install without restart" Button at the left bottem on the page.
4. Check the field "Restart Jenkins when installation is complete and no jobs are running".
5. In some cases it could happen that the browser window is not loaded, then please make a manual reload.
6. Sign now in with your username and password or in the case you did not create that with the initial admin 
password stored in the file "docker_home/secrets/initialAdminPassword" in your jenkins home folder 
(Windows: <HOMEPATH>\jenkins_home, Liunx/Mac: ~/jenkins_home)

## Configure JDK
1. In the left menu of Jenkins choose "Manage Jenkins" and then "Global Tool Configuration".
2. In section "JDK" click on the button "Add JDK".
3. Unselect "Install automatically".
<<<<<<< HEAD
4. Write "Default" in the "Name" field.
=======
4. Write a name in the "name" field.
>>>>>>> 967cbaaed105e6b3fbe160d5c97b14c7967e0234
5. Write "/docker-java-home" in the "JAVA_HOME" field.
6. Click on the "Save" Button at the bottom of the page.

## Configure Maven
1. In the left menu of Jenkins choose "Manage Jenkins" and then "Global Tool Configuration".
2. In section "Maven" click on the button "Add Maven".
<<<<<<< HEAD
3. Write "Default" in the "Name" field and leaf the rest as it is.
=======
3. Write "default" in the "Name" field and leaf the rest as it is.
>>>>>>> 967cbaaed105e6b3fbe160d5c97b14c7967e0234
4. Click on the "Save" Button at the bottom of the page.

Nest step [Configure SonarQube](https://github.com/sebivenlo/ESD-Docker-Workshop/wiki/Configure-SonarQube).
