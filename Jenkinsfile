pipeline {
    agent any

    stages {
        stage('build') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    echo 'Testing Jenkins Pipeline'
                    npm --version
                    node --version
                    npm ci --cache .npm
                    npm run build
                    npm test
                '''
            }
        }
        stage('test') {
            steps {
               sh '''
               rm -rf Students
               mkdir -p Students
               touch Students/Students_details.txt
               echo 'student 1=Rohith' >> Students/Students_details.txt
               cat Students/Students_details.txt
               test -f build/index.html
               '''
            }
        }
        stage('remove'){
            steps {
                sh '''
                rm -rf build/index.html
                touch build/index-hello.html
                echo 'Hello World' >> build/index-hello.html
                cat build/index-hello.html
                '''
            }
        }
    } 
}