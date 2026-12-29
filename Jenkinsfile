pipeline {
    agent any

    stages {
        stage('build') {
            agent {
                docker {
                    image 'node:18-alpine'
                }
            }

            steps {
                sh '''
                    echo 'Testing Jenkins Pipeline'
                    npm --version
                    node --version
                    npm ci --cache .npm
                    npm run build
                '''
            }
        }
    }
}