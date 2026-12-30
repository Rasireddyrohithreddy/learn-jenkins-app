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
                    node --version
                    npm --version
                    npm ci --cache .npm
                    npm run build
                '''
            }
        }
        stage('test') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    test -f build/index.html
                    npm test
                '''
            }
        }
        stage('extra files') {
            steps {
                sh '''
                    mkdir -p Students
                    echo 'student 1=Rohith' > Students/Students_details.txt
                    cat Students/Students_details.txt
                    echo 'Hello World' > build/index-hello.html
                    cat build/index-hello.html
                '''
            }
        }
    }
}