pipeline {
    agent any

    stages {
        stage('Install Dependencies') {
            steps {
                withPythonEnv('Python3') {
                    bat 'pip install -r requirements.txt'
                }
            }
        }

        stage('Run Tests') {
            steps {
                withPythonEnv('Python3') {
                    bat 'pytest --junitxml=results.xml'
                }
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
