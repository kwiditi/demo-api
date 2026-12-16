pipeline {
  agent any

  environment {
    REGISTRY   = 'docker.io'
    IMAGE_NAME = 'docker.io/TON_USER_DOCKERHUB/demo-api'
    IMAGE_TAG  = "${env.BUILD_NUMBER}-${env.GIT_COMMIT.substring(0, 7)}"
  }

  options {
    timeout(time: 30, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '15'))
    disableConcurrentBuilds()
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Install & Lint') {
      agent { docker { image 'node:22-alpine'; reuseNode true } }
      steps {
        sh 'npm ci'
        sh 'npm run lint'
      }
    }

    stage('Tests') {
      agent { docker { image 'node:22-alpine'; reuseNode true } }
      steps {
        sh 'JEST_JUNIT_OUTPUT_DIR=reports npm test -- --reporters=default --reporters=jest-junit'
      }
      post {
        always { junit 'reports/junit.xml' }
      }
    }

    stage('Build image') {
      steps {
        sh 'docker build --pull -t "$IMAGE_NAME:$IMAGE_TAG" .'
      }
    }

    stage('Scan sécurité') {
      steps {
        sh '''
          docker run --rm \
            -v /var/run/docker.sock:/var/run/docker.sock \
            -v trivy-cache:/root/.cache/ \
            aquasec/trivy:0.76.1 image --scanners vuln \
            --severity CRITICAL --exit-code 1 --no-progress "$IMAGE_NAME:$IMAGE_TAG"
        '''
      }
    }

    stage('Push') {
      when { branch 'main' }
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
            usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh '''
            echo "$DH_PASS" | docker login "$REGISTRY" -u "$DH_USER" --password-stdin
            docker push "$IMAGE_NAME:$IMAGE_TAG"
            docker tag "$IMAGE_NAME:$IMAGE_TAG" "$IMAGE_NAME:latest"
            docker push "$IMAGE_NAME:latest"
          '''
        }
      }
    }

    stage('Déploiement recette') {
      when { branch 'main' }
      steps {
        sh '''
          docker rm -f demo-api-recette || true
          docker run -d --name demo-api-recette -p 3001:3000 \
            -e APP_VERSION="$IMAGE_TAG" "$IMAGE_NAME:$IMAGE_TAG"
        '''
      }
    }

    stage('Smoke test') {
      when { branch 'main' }
      steps {
        retry(5) {
          sleep 3
          sh 'docker exec demo-api-recette wget -qO- http://127.0.0.1:3000/health'
        }
      }
    }

    stage('Validation production') {
      when { branch 'main' }
      steps {
        input message: 'Déployer en production ?', ok: 'Déployer'
        echo "Production : déploiement simulé de ${env.IMAGE_NAME}:${env.IMAGE_TAG}"
      }
    }
  }

  post {
    success { echo "Pipeline réussi : ${env.IMAGE_NAME}:${env.IMAGE_TAG}" }
    failure { echo "Pipeline en échec sur ${env.BRANCH_NAME} : voir le stage en rouge" }
    always {
      sh 'docker logout "$REGISTRY" || true'
      cleanWs()
    }
  }
}
