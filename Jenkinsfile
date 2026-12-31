pipeline {
  agent any
  parameters { booleanParam(name: 'FORCE_FAIL', defaultValue: false, description: 'Test rollback') }
  environment { IMAGE = "poojapooja123/project-2-repo" }
  stages {
    stage('Checkout') {
      steps {
        checkout scm
        script { env.TAG = "${env.BUILD_NUMBER}-" + sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim() }
      }
    }
    stage('Build and Tag') {
      steps { sh 'docker build -t $IMAGE:$TAG .' }
    }
    stage('Login and Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
          sh 'docker push $IMAGE:$TAG'
        }
      }
    }
    stage('Deploy') {
      steps {
        script {
          env.PREVIOUS = sh(script: "docker inspect -f '{{.Config.Image}}' kanban 2>/dev/null || true", returnStdout: true).trim()
          env.DEPLOYED = 'yes'
        }
        sh 'docker rm -f kanban || true'
        sh 'docker run -d --name kanban --restart unless-stopped --memory=256m --cpus=0.5 -p 80:8080 $IMAGE:$TAG'
      }
    }
    stage('Health Check') {
      steps {
        sh '''
          for i in $(seq 1 18); do
            [ "$(docker inspect -f '{{.State.Health.Status}}' kanban)" = "healthy" ] && break
            sleep 5
          done
          [ "$(docker inspect -f '{{.State.Health.Status}}' kanban)" = "healthy" ]
          curl -fsS http://localhost/ > /dev/null
        '''
        script { if (params.FORCE_FAIL) { error('Forced failure to test rollback') } }
      }
    }
  }
  post {
    success { echo "PASS: deployed $IMAGE:$TAG" }
    failure {
      script {
        if (env.DEPLOYED == 'yes' && env.PREVIOUS) {
          sh 'docker rm -f kanban || true'
          sh 'docker run -d --name kanban --restart unless-stopped --memory=256m --cpus=0.5 -p 80:8080 $PREVIOUS'
          echo "ROLLBACK: restored ${env.PREVIOUS}"
        }
      }
    }
    always { sh 'docker logout' }
  }
}
