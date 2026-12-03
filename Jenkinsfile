pipeline{
    agent any
    stages{
        stage('build'){
            steps{
                sh "docker build -t medomadodevops/teste:${env.BUILD_NUMBER} ."
                withCredentials([usernamePassword(credentialsId: 'dockerhub', passwordVariable: 'pass', usernameVariable: 'user')]) {
                sh "docker login -u $user -p $pass"
                sh "docker push medomadodevops/teste:${env.BUILD_NUMBER}"
}
            }
        }
        
        stage('deploy'){
            steps{
                sh "docker run -d -p 500${env.BUILD_NUMBER}:8080 medomadodevops/teste:${env.BUILD_NUMBER}"
            }
        }
    }
}
