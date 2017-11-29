## Creation of the item
1. In the left menu of Jenkins choose "New Item".
2. Give the item the name "Webshop".
1. Choose "Freestyle project" as type.
1. Click on the "OK" Button at the bottom of the page.

## Configuration of the item
1. In section "Source Code Management" select "Git".
2. Under "Repository URL" fill in "https://github.com/sebivenlo/Jenkins-Workshop-ExampleWebapplication.git".
3. In section "Build Environment" select "Delete Workspace before build starts".
4. In section "Build" click on "Add build step" and select "Invoke top-level Maven targets".
5. For "Maven Version" select "default" from the dropdown menu.
6. In the inuput field "Goals" type "install".
>With the goal "install" we install the model jar in the Maven Repository of the Jenkins instance. We need this jar file in the next build step.

7. Cick on the "Advanced" button and for "POM" type "model/pom.xml". 
8. Add a second build step with "Add build step" and select "Invoke top-level Maven targets" again.
9. For "Maven Version" select "default" from the dropdown menu again.
10. In the inuput field "Goals" type "package".
11. Cick on the "Advanced" button and for "POM" type "webshop/pom.xml".
>Normally it is not neccessary to specify the POM location but in this example the POM files are not in the root directory of the repository.

12. In section "Post-build Actions" click on "Add post-build action" and select "Deploy war/ear to a container".
13. In the input field "WAR/EAR files" type "webshop/target/*.war".
14. In "Context path" type "webshop".
15. Click on "Add Container" and select "GlassFish 3.x".
16. In the new window under "Containers" add authentification data for the container with a click on "Add" and select "Jenkins".
17. In the popup window that oppens type in the field "Username" admin and in the field "Password" admin. Finally click the "Add" button and select your credentials.
18. For "GlassFish home" type "http://glassfish:8080".
>Here is also the docker network responsible for that URL.

19. Click on "Advanced" and type "4848" for "GlassFish admin port" and "glassfish" for "GlassFish hostname".
12. Click on the "Save" Button at the bottom of the page.                   

## Run the item
1. In the left menu of Jenkins in your Project "Webshop" click on "Build Now".
2. In the Build History list click on the number of the latest build.
3. Now in the new window click on "Console Output" in the left menu of Jenkins to see the output of your new item.

## Access the webapplication
Go to http://localhost:8080/webshop or http://192.168.99.100:8080/webshop if you use Docker Toolbox to play with your deployed webapplication.

Next step [Try Jenkins Pipelines](The-other-way-to-work-with-Jenkins).
