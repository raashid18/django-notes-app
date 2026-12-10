@Library("shared") _

pipeline {
    agent any

    environment {
        PATH = "/usr/local/bin:/opt/homebrew/bin:/Applications/Docker.app/Contents/Resources/bin:${env.PATH}"
    }

    stages {
        stage("Hello") {
            steps {
                hello()
            }
        }

        stage("Code") {
            steps {
                clone("https://github.com/LondheShubham153/django-notes-app.git", "main")
            }
        }

        stage("Build") {
            steps {
                script {
                    build.call("notes-app", "latest", "raashid324")
                }
            }
        }

        stage("Push to dockerhub") {
            steps {
                script {
                    push.call("notes-app", "latest", "raashid324")
                }
            }
        }

        stage("Deploy") {
            steps {
                echo "Deploying full stack via Docker Compose..."
                sh "docker compose down && docker compose up"
            }
        }
    }
}
