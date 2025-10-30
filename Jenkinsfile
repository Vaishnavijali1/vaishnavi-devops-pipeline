pipeline {
  agent any
  stages {
    stage('Clone Repo') {
      steps {
        git 'https://github.com/Vaishnavijali1/vaishnavi-devops-pipeline.git'
      }
    }
    stage('Build Docker Image') {
      steps {
        sh 'docker build -t mywebapp .'
      }
    }
    stage('Run Container') {
      steps {
        sh 'docker run -d -p 8081:80 mywebapp'
      }
    }
  }
}
