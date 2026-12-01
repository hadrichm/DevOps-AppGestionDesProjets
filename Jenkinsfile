
pipeline {
    agent any

    environment {
        DOCKERHUB_REPO = 'hadrichm/backend-app'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Repository already checked out by Jenkins'
            }
        }

        stage('Build') {
            steps {
                dir('backend') {
                    sh 'mvn clean compile'
                }
            }
        }

        stage('Tests') {
            steps {
                dir('backend') {
                    sh 'mvn test'
                }
            }
        }

        stage('SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh '''
                            mvn sonar:sonar \
                            -Dsonar.projectKey=DevOps-AppGestionDesProjets
                        '''
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Package') {
            steps {
                dir('backend') {
                    sh 'mvn package -DskipTests'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                    -t backend-app:latest \
                    -t ${DOCKERHUB_REPO}:latest \
                    -f backend/Dockerfile backend
                '''
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        set +x
                        echo "$DOCKER_TOKEN" | docker login \
                        -u "$DOCKER_USER" --password-stdin
                        docker push ${DOCKERHUB_REPO}:latest
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy MySQL') {
            steps {
                sh '''
                    docker network create app-network || true
                    docker rm -f mysql || true

                    docker run -d \
                    --name mysql \
                    --network app-network \
                    -e MYSQL_ROOT_PASSWORD=root \
                    -e MYSQL_DATABASE=test_db \
                    -p 3306:3306 \
                    mysql:8.0

                    for i in $(seq 1 30); do
                        if docker exec mysql mysqladmin ping \
                        -h 127.0.0.1 -uroot -proot --silent; then
                            echo "MySQL is ready"
                            break
                        fi
                        sleep 2
                    done
                '''
            }
        }

        stage('Deploy Backend') {
            steps {
                sh 'docker rm -f backend-app || true'

                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        set +x
                        echo "$DOCKER_TOKEN" | docker login \
                        -u "$DOCKER_USER" --password-stdin
                        docker pull ${DOCKERHUB_REPO}:latest
                        docker logout
                    '''
                }

                sh '''
                    docker run -d \
                    --name backend-app \
                    --network app-network \
                    -p 8081:8080 \
                    ${DOCKERHUB_REPO}:latest
                '''
            }
        }

        stage('Verification') {
            steps {
                sh '''
                    sleep 20
                    docker ps
                    docker inspect -f '{{.State.Status}}' backend-app
                    docker logs --tail 100 backend-app
                '''
            }
        }
    }
}
