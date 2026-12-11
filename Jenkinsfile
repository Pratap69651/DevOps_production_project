pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                sh '''
                    test -f Dockerfile
                    test -f app/index.html
                    echo "Project files validated"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t pratap-webapp:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Test Container') {
            steps {
                sh '''
                    docker rm -f test-${BUILD_NUMBER} 2>/dev/null || true

                    docker run -d \
                      --name test-${BUILD_NUMBER} \
                      -p 8082:80 \
                      pratap-webapp:${BUILD_NUMBER}

                    sleep 5

                    curl -f http://localhost:8082

                    docker rm -f test-${BUILD_NUMBER}
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f v1 2>/dev/null || true

                    docker run -d \
                      --name v1 \
                      -p 8080:80 \
                      pratap-webapp:${BUILD_NUMBER}

                    sleep 5
                    curl -f http://localhost:8080
                '''
            }
        }
    }
}
