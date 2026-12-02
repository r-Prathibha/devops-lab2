pipeline{
    agent any
    stages{
        stage('checkout'){
            steps{
                checkout scm
            }
        }
        stage('build'){
            steps{
                echo 'compiling java aplication'
                bat 'javac app.java apptest.java'
            }
        }
        stage('test'){
            steps{
                echo 'executing automated tests'
                bat 'java -cp . apptest'
            }
        }
        stage('run application'){
            steps{
                echo 'running java application'
                bat 'java -cp app'
            }
            
        }
    }
    post{
        success{
            echo 'CI pipeline completed succesfully'
        }
        failure{
            echo 'pipeline failedgit add .'
        }
    }
}

