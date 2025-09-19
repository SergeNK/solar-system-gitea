pipeline {
    agent any

    stages {
        stage('VM Node Version') {
            steps {
                ssh '''
                    node -v
                    npm -v
                '''
            }
        }
    }
}