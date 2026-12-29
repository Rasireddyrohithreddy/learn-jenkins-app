pipeline {
    agent any{
        stages{
            stage('build') {
                agent {
                    docker {
                    image 'node:22-alpine'
                    reuseNode true
                    sh '''
                    npm ci
                    npm run build
                    npm start
                    '''
                    }
                }
            }
            stage ('Test stage')
        }
    }
}