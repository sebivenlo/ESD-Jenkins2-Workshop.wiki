1. Clone the repository to your local machine.
2. Create a folder with the name "jenkins_home" in your home directory.
> We need that to avoid permission problems witch docker-compose. 
3. Depending on your system go to the cloned repository in the folder "windows" or "linux-mac".

3. Open the folder in your terminal.
4. In the folder execute `docker-compose up -d`.
5. Execute `docker ps` in your terminal and if you see three containers with the names "jenkins", "sonarqube" and "glassfish" you good to go.

Next step [Configuration of Jenkins](Jenkins-Configurations)
 
