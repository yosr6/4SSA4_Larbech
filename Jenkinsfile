pipeline {
    agent any

    triggers {
        githubPush()
    }

    tools {
        maven 'Maven'
    }

    environment {
        SONAR_PROJECT_KEY = 'projet-devops-backend'
        DOCKERHUB_BACKEND_IMAGE = 'yosrlarbech/yosrlarbech_4ssa4_projetdevops-backend'
        DOCKERHUB_FRONTEND_IMAGE = 'yosrlarbech/yosrlarbech_4ssa4_projetdevops-frontend'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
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
                        withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                            sh 'mvn sonar:sonar -Dsonar.projectKey=${SONAR_PROJECT_KEY} -Dsonar.token=${SONAR_TOKEN}'
                        }
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    sh '''
                        sleep 5
                        QG_STATUS=$(curl -s -u "${SONAR_TOKEN}:" "http://192.168.33.10:9000/api/qualitygates/project_status?projectKey=${SONAR_PROJECT_KEY}" | grep -o '"status":"[^"]*"' | head -n1 | cut -d'"' -f4)
                        echo "SonarQube Quality Gate Status: ${QG_STATUS}"
                        if [ "${QG_STATUS}" != "OK" ]; then
                            echo "Quality Gate failed: ${QG_STATUS}"
                            exit 1
                        fi
                    '''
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
                sh 'docker build -t ${DOCKERHUB_BACKEND_IMAGE}:latest ./backend'
                sh 'docker build -t ${DOCKERHUB_FRONTEND_IMAGE}:latest ./frontend'
                sh 'docker compose -p projetdevops build'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh 'docker push ${DOCKERHUB_BACKEND_IMAGE}:latest'
                    sh 'docker push ${DOCKERHUB_FRONTEND_IMAGE}:latest'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker compose -p projetdevops up -d'
            }
        }
    }

    post {
        success {
            echo 'Pipeline CI/CD terminé avec succès !'
        }
        failure {
            echo 'Le pipeline a échoué.'
        }
    }
}
