pipeline {
  agent any
  environment { IMAGE = "poojapooja123/project-2-repo" }
  stages {
    stage('Build') {
      steps { sh 'docker build -t $IMAGE:$BUILD_NUMBER .' }
    }
    stage('Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
          sh 'docker push $IMAGE:$BUILD_NUMBER'
        }
      }
    }
    stage('Deploy') {
      steps {
        sh 'docker rm -f kanban || true'
        sh 'docker run -d --name kanban --restart unless-stopped -p 80:8080 $IMAGE:$BUILD_NUMBER'
      }
    }
  }
  post { always { sh 'docker logout' } }
}
