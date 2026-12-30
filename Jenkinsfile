pipeline {
    agent any

    stages {
        stage('Where am I') {
            steps {
                sh '''
                    pwd
                    whoami
                    date
                    df -h .
                '''
            }
        }
        stage('Create') {
            steps {
                sh '''
                    rm -rf demo
                    mkdir -p demo
                    touch demo/students.txt
                    ls -l demo
                    echo 'Rohith' > demo/students.txt
                    echo 'Anil' >> demo/students.txt
                    echo 'Sujay' >> demo/students.txt
                '''
            }
        }
        stage('Read') {
            steps {
                sh '''
                    cat demo/students.txt
                    head -n 1 demo/students.txt
                    tail -n 1 demo/students.txt
                    grep 'Rohith' demo/students.txt
                    wc -l demo/students.txt
                    sort demo/students.txt
                '''
            }
        }
        stage('Copy, move, find') {
            steps {
                sh '''
                    cp demo/students.txt demo/copy.txt
                    mv demo/copy.txt demo/backup.txt
                    find demo -name '*.txt'
                '''
            }
        }
        stage('Run a script') {
            steps {
                sh '''
                    echo 'echo Hello from my script' > demo/hello.sh
                    chmod +x demo/hello.sh
                    ./demo/hello.sh
                '''
            }
        }
        stage('Check and delete') {
            steps {
                sh '''
                    test -f demo/backup.txt
                    rm demo/backup.txt
                    ls demo
                '''
            }
        }
    }
}