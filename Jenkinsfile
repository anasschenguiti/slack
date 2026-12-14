pipeline {
  agent any
  stages {
    stage('Build') {
      steps { echo 'Building...' }
    }
  }
  post {
    success {
      slackSend channel: '#builds',
                color: 'good',
                message: "✅ Build réussi: ${env.JOB_NAME} #${env.BUILD_NUMBER} (${env.BUILD_URL})"
    }
    failure {
      slackSend channel: '#builds',
                color: 'danger',
                message: "❌ Build échoué: ${env.JOB_NAME} #${env.BUILD_NUMBER} (${env.BUILD_URL})"
    }
  }
}
