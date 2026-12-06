pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                bat 'docker compose -f docker-compose.build.yml run --rm build'
            }
        }
        stage('Test') {
            steps {
                bat 'docker compose -f docker-compose.test.yml run --rm test'
            }
        }
    }
}