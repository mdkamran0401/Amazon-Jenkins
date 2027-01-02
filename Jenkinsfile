@Library('Jenkins-Shared-Lib') _

pipeline {

    agent { label 'agent1' }

    tools {
        maven 'Maven3'
    }

    parameters {
        choice(
            name: 'TARGET_ENV',
            choices: ['dev', 'staging', 'prod'],
            description: 'Select target environment'
        )

        string(
            name: 'WAR_FILE',
            defaultValue: '',
            description: 'Path to the built WAR artifact'
        )

        booleanParam(
            name: 'DEPLOY_TO_TOMCAT',
            defaultValue: false,
            description: 'Deploy the WAR after building'
        )
    }

    stages {
        stage('Build') {
            steps {
                echo "Target environment: ${params.TARGET_ENV}"

                mavenBuild()
            }
        }

        stage('Find Artifact') {
            steps {
                sh 'find . -type f -path "*/target/*.war"'
                sh 'find . -type f -path "*/target/*.jar"'
            }
        }
        
        stage('Archive Artifacts') {
    steps {
        archiveArtifacts(
            artifacts: 'Amazon-Web/target/*.war',
            fingerprint: true
        )
    }
}

        stage('Deploy Preview') {
            when {
                expression {
                    params.DEPLOY_TO_TOMCAT == true
                }
            }

            steps {
                echo "Deploying ${params.WAR_FILE} to ${params.TARGET_ENV}"
            }
        }
    }
}
