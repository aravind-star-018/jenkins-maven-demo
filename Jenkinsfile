pipeline {
    agent any
    tools { maven 'Maven3' }
    triggers { githubPush() }
    stages {
        stage('Build') {
            steps {
                script {
                    if (isUnix()) { sh 'mvn -B clean package' }
                    else          { bat 'mvn -B clean package' }
                }
            }
        }
    }
    post {
        success { archiveArtifacts artifacts: 'target/*.jar', fingerprint: true }
    }
}
