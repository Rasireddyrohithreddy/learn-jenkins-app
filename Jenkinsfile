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
        stage('test') {
            steps {
               sh '''
               mkdir -p Students/Students_details.txt
               echo 'student 1=Rohith' >> Students/Students_details.txt
               '''
            }
        }
    }
}