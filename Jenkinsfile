node {
  def app

    stage('Clone') {
        checkout scm
    }

    stage('Build Image') {
        app = docker.build("zak/nginx")
    }

    stage('Run Image') {
        docker.image ('nginx:latest').withRun('-p 80:80') { c ->
        sh 'docker ps'
        sh 'curl localhost'
        }
    }
}
