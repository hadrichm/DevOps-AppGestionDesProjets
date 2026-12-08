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
                        sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar -Dsonar.projectKey=DevOps-AppGestionDesProjets'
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

        stage('Deploy (docker-compose)') {
            steps {
                sh '''
                    # supprime les anciens conteneurs lances par docker run
                    docker rm -f backend-app mysql || true
                    if docker compose version >/dev/null 2>&1; then
                        docker compose up -d
                    else
                        docker-compose up -d
                    fi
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
                    echo "Test du end-point GET /entreprise/all :"
                    curl -s -f http://localhost:8081/entreprise/all
                '''
            }
        }
    }
}
