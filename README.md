pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/company/project.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('SonarQube') {
            steps {
                sh 'mvn sonar:sonar'
            }
        }

        stage('Trivy Scan') {
            steps {
                sh 'trivy image myapp'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t myapp:v1 .'
            }
        }

        stage('Docker Push') {
            steps {
                sh 'docker push shilpa/myapp:v1'
            }
        }

        stage('Deploy') {
            steps {
                sh 'kubectl apply -f deployment.yaml'
            }
        }

    }
}
