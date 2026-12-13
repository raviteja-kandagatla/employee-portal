
pipeline {

    agent {
        label 'windows'
    }

    environment {
        TOMCAT_HOME = 'E:\\Tomcat_Web_Server\\apache-tomcat-10.1.63'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                bat '''
                if not exist "%TOMCAT_HOME%\\webapps" exit /b 1

                copy /Y target\\employee-portal.war "%TOMCAT_HOME%\\webapps\\employee-portal.war"

                if errorlevel 1 exit /b 1
                '''
            }
        }

        stage('Deployment Status') {
            steps {
                echo 'Employee Portal deployment completed.'
                echo 'Application: http://localhost:8080/employee-portal/'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESS - DEPLOYMENT SUCCESS'
        }

        failure {
            echo 'Deployment failed. Check Jenkins console output.'
        }
    }
}
