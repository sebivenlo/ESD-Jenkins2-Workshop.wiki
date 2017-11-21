```groovy   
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
```