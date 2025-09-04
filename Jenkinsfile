pipeline {
    agent any

    stages {
        stage('Install Dependencies') {
            steps {
                bat 'pip install -r requirements.txt'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'pytest --junitxml=results.xml'
            }
            post {
                always {
                    junit 'results.xml'
                }
            }
        }

        stage('Package') {
            steps {
                bat 'zip -r app.zip app.py'
                archiveArtifacts artifacts: 'app.zip', fingerprint: true
            }
        }
    }
}

