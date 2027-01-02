@Library('Jenkins-Shared-Lib') _

pipeline {
    agent { label 'agent1' }

    tools {
        maven 'Maven3'
    }

    stages {
        stage('Maven Build') {
            steps {
                mavenBuild()
            }
        }
    }
}
