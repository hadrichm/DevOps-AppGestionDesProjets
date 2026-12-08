pipeline {
    agent any

    environment {
        DOCKERHUB_REPO = 'hadrichm/backend-app'
        NETWORK        = 'app-network'
    }

    triggers {
        githubPush()                 // Webhook GitHub (push)
        // cron('H/2 * * * *')       // Decommenter uniquement pour tester le declenchement periodique
    }

    stages {

        stage('GIT') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/hadrichm/DevOps-AppGestionDesProjets.git'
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
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh 'mvn sonar:sonar -Dsonar.projectKey=DevOps-AppGestionDesProjets'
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
                archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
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
                        echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${DOCKERHUB_REPO}:latest
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy MySQL') {
            steps {
                sh '''
                    docker network inspect ${NETWORK} >/dev/null 2>&1 || docker network create ${NETWORK}

                    if [ "$(docker ps -aq -f name=^mysql$)" ]; then
                        echo "Conteneur mysql existant -> demarrage"
                        docker start mysql
                    else
                        docker run -d \
                          --name mysql \
                          --network ${NETWORK} \
                          -e MYSQL_ROOT_PASSWORD=root \
                          -e MYSQL_DATABASE=test_db \
                          -p 3306:3306 \
                          mysql:8.0
                    fi

                    for i in $(seq 1 30); do
                        if docker exec mysql mysqladmin ping -h 127.0.0.1 -uroot -proot --silent; then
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
                        echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                        docker pull ${DOCKERHUB_REPO}:latest
                        docker logout
                    '''
                }

                sh '''
                    docker run -d \
                      --name backend-app \
                      --network ${NETWORK} \
                      -p 8081:8080 \
                      ${DOCKERHUB_REPO}:latest
                '''
            }
        }

        stage('Verification') {
            steps {
                sh '''
                    docker ps
                    echo "Attente du demarrage de backend-app (max 3 min)..."
                    for i in $(seq 1 36); do
                        if docker logs backend-app 2>&1 | grep -q "Started BackendApplication"; then
                            break
                        fi
                        sleep 5
                    done
                    docker logs --tail 100 backend-app
                    docker logs backend-app 2>&1 | grep "Started BackendApplication"
                '''
            }
        }
    }
}
