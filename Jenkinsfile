pipeline { 
    agent any 
 
    tools { 
        jdk 'jdk11' 
    } 
 
    stages { 
        stage('Checkout') { 
            steps { 
                git branch: 'master', url: 'https://github.com/RAKESH-564/pipeline-git-repo.git' 
            } 
        } 
 
        stage('Build') { 
            steps { 
                sh './build.sh' 
            } 
        } 
 
        stage('Archive') { 
            steps { 
                archiveArtifacts artifacts: 'app.jar', fingerprint: true 
            } 
        } 
    } 
 
    post { 
        always { 
            cleanWs() 
        } 
    } 
} 
