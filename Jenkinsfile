node {
    def registryProjet='registry.gitlab.com/boualiazak-group/push-registry-jenkins'
        def IMAGE="${registryProjet}:version-${env.BUILD_ID}"
    
        echo "IMAGE = $IMAGE"

    stage('Clone') {
            checkout scm
        }

        def img = stage('Build') {
            docker.build("$IMAGE", '.')
        }
    
    stage('RUN') {
        img.withRun("--name run-$BUILD_ID -p 80:80") { c ->
            sh 'curl localhost'
        }
    }
    
    stage('PUSH') {
        docker.withRegistry('https://registry.gitlab.com', '01') {
            img.push 'latest'
            img.push()
        }
    }
}
