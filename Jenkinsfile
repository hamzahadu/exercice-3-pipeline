pipeline {
    agent any

    stages {
        stage('Informations') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'date'
                        sh 'ls -la'
                    } else {
                        bat 'date /t & time /t'
                        bat 'dir /a'
                    }
                }
            }
        }
    }
}
