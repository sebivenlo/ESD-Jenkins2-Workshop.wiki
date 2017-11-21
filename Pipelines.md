# The other way to work with Jenkins. Working with Pipelines.

Try to rebuild the Jenkins test project, but this time with Pipelines. You can use the Jenkins Documentaton about Pipelines [here](https://jenkins.io/doc/book/pipeline/). There are two types of Pipelines the Declarative Pipeline or the Scripted Pipeline use one of them to get the job done.

>Du kannst SonarQube rauslassen es funktioniert nur manchmal in Pielines.

Here is an example solution but try it yourself first.
<details open>
<summary>Testing Pipeline</summary>
<br>
````groovy
node {
    def mvnHome
    stage('Preparation') {
        // Get the repository
        git 'https://github.com/sebivenlo/Jenkins-Workshop-PubExample.git'
        mvnHome = tool 'Default'
    }
    stage('Build') {
        withMaven(
            maven: 'Default',
            mavenLocalRepo: '.repository') {
                // Run the maven test
                sh 'mvn test'
            }
    }
    stage('Results') {
        // Publish the results
        junit 'target/surefire-reports/*.xml'
    }
}
````