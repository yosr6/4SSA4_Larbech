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
    }

    stages {
        stage('GIT') {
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

        stage('Docker Build & Deploy') {
            steps {
                sh 'docker compose -p projetdevops build'
                sh 'docker compose -p projetdevops up -d'
            }
        }
    }

    post {
        success {
            echo 'Pipeline terminé avec succès !'
        }
        failure {
            echo 'Le pipeline a échoué.'
        }
    }
}
