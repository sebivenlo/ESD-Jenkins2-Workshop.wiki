## Creation of the item
1. In the left menu of Jenkins choose "New Item".
2. Choose a name for the new Item like "PubExample".
3. Choose "Freestyle project" as type.
4. Click on the "OK" Button at the bottom of the page.

## Configuration of the item
1. In section "Source Code Management" select "Git".
2. Under "Repository URL" fill in <https://github.com/sebivenlo/Jenkins-Workshop-PubExample.git>.
3. In section "Build Environment" select "Delete Workspace before build starts".
4. In section "Build" click on "Add build step" and select "Invoke top-level Maven targets".
5. For "Maven Version" select "default" from the dropdown menu.
6. In the inuput filed "Goals" type "test".
7. Add a second build step with "Add build step" and select "Execute SonarQube Scanner".
8. The only field which have to be filled is "Path to project properties" with the value "./sonar-project.properties". 
>This file is stored at the top of the Example Repository and is responsible for the configuratio of a SonarQube project.

9. In section "Post-build Actions" click on "Add post-build action" and select "Publish JUnit test report result".
10. In "Test report XMLs" write "**/target/surefire-reports/*.xml".
11. Click on the "Save" Button at the bottom of the page.                   

## Run the item
1. In the left menu of Jenkins click on "Build Now".
2. In the "Build History" on the bottom left of the page a new item should be visible now.
3. When the dot do not falsh anymore and the color is blue, the item runs sucessfully. Otherwise it would be read
4. Now you can click on the item and you will be forwarded to the details of the build. In the case the build was not successfull, please read the consol output to find the problem.
5. Click on "Test Result".
6. On this page you get additional information about all tests runned during the build.

## See the test results on SonarQube
1. Go to http://localhost:9000 or http://192.168.99.100:9000 if you use Docker Toolbox.
2. In the top menu bar on the right side click on "Log in".
3. Log in as admin, if you created an admin user
4. On the window you find in the center now a list item with the name "Jenkins 2 Example". Click on it.
5. Now you can look inside several aspects of the standard codequality defined by the default Java rules from SonarQube. By clicking on some aspects you get more information about the issue. Just take a look around.
> Questions: Are all comments from SonarQube useful? Are there some rules you say "I would do tat different"?

Next step [Create your second Jenkins item](Create-your-second-Jenkins-Item-and-deploy-a-webapplication).
