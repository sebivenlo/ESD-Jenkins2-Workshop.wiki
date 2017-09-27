# First Jenkins Configuration
1. Open your browser and point to http://localhost:8080 or http://192.168.99.100:8080. 
1. Go to the "docker_home/secrets" folder on your machine. (For windows: <HOMEPATH>\jenkins_home
linux/mac: ~/jenkins_home)
2. Open the file "initialAdminPassword" and copy the String in it.
3. Paste the string with the password in the input field of jenkins and click "next".
4. At the first start of jenkins choose the option "Install default plugins".

## Install SonarQube plugin 
1. In the left menu of Jenkins choose "Manage Jenkins" and then "Manage Plugins".
2. In the top bar click on "Available" and then search for "SonarQube Scanner for Jenkins".

## Configure JDK
1. In the left menu of Jenkins choose "Manage Jenkins" and then "Global Tool Configuration".
2. In section "JDK" click on the button "Add JDK".
3. Unselect "Install automatically".
4. Write a name in the "Name" field.
5. Write "/docker-java-home" in the "JAVA_HOME" field.
6. Click on the "Save" Button at the bottom of the page.

## Configure Maven
1. In the left menu of Jenkins choose "Manage Jenkins" and then "Global Tool Configuration".
2. In section "Maven" click on the button "Add Maven".
3. Write a nanme in the "Name" field and leaf the rest as it is.
4. Click on the "Save" Button at the bottom of the page.