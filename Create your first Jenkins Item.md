# Create your first Jenkins Item

## Creation of the item
1. In the left menu of Jenkins choose "New Item".
2. Choose a name for the new Item.
1. Choose "Freestyle project" as type.
1. Click on the "OK" Button at the bottom of the page.

## Configuration of the item
1. In section "Source Code Management" select "Git".
2. Under "Repository URL" fill in <Example Repository>.
3. In section "Build Environment" select "Delete Workspace before build starts".
4. In section "Build" click on "Add build step" and select "Invoke top-level Maven targets".
5. For "Maven Version" select "Name" from the dropdonw menu.
6. In the inuput filed "Goals" type "deploy".
7. Add a second build step with "Add build step" and select "Execute SonarQube Scanner".
8. The only field which have to be filled is "Path to project properties" with the value "./sonar-project.properties". This file is tored at the top of the Example Repository and is responsible for the configuratio of a SonarQube project.
9. In section "Post-build Actions" click on "Add post-build action" and select "Publish JUnit test report result".
10. in "Test report XMLs" write "target/surefire-reports/*.xml".
11.  Click on the "Save" Button at the bottom of the page.                   
