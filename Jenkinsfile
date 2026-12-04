pipeline{
    agent any

    stages{
        stage('Build'){
            steps{
                echo 'Building the project using... '
                bat '''
                    ver

                    echo Build completed
                '''
            }
        }
        stage('Java version'){
            steps{
                echo 'Java system version is'
                bat 'javac --version'
            }
        }
            
    }

    post{
        success{
            echo 'Pipeline executed successfully!'
        }
        failure{
            echo 'Pipeline failed.'
        }
    }
}