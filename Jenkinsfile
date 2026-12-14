pipeline {
    agent {
        label 'windows'
    }

    environment {
        TOMCAT_HOME  = 'E:\\Tomcat_Web_Server\\apache-tomcat-10.1.63'
        CATALINA_HOME = 'E:\\Tomcat_Web_Server\\apache-tomcat-10.1.63'
        CATALINA_BASE = 'E:\\Tomcat_Web_Server\\apache-tomcat-10.1.63'
        WAR_SRC      = 'target\\employee-portal.war'
        WAR_BACKUP   = 'E:\\Tomcat_Web_Server\\employee-portal-backup.war'
        WAR_DEST     = 'E:\\Tomcat_Web_Server\\apache-tomcat-10.1.63\\webapps\\employee-portal.war'
        EXPLODED_DIR = 'E:\\Tomcat_Web_Server\\apache-tomcat-10.1.63\\webapps\\employee-portal'
        PORTAL_URL   = 'http://localhost:8081/employee-portal/'
        HEALTH_URL   = 'http://localhost:8081/employee-portal/health'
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
                if not exist "%WAR_SRC%" exit /b 1

                call "%TOMCAT_HOME%\\bin\\shutdown.bat"
                timeout /t 3 /nobreak >nul

                if exist "%WAR_DEST%" copy /Y "%WAR_DEST%" "%WAR_BACKUP%"
                if exist "%EXPLODED_DIR%" rmdir /S /Q "%EXPLODED_DIR%"
                copy /Y "%WAR_SRC%" "%WAR_DEST%"
                if errorlevel 1 exit /b 1

                start "" "%TOMCAT_HOME%\\bin\\startup.bat"
                '''
            }
        }

        stage('Health Check') {
            steps {
                powershell '''
                $ok = $false
                for ($i = 0; $i -lt 15; $i++) {
                    try {
                        $res = Invoke-WebRequest -Uri $env:HEALTH_URL -UseBasicParsing
                        if ($res.StatusCode -eq 200 -and $res.Content -match '"status"\\s*:\\s*"UP"') {
                            Write-Output "Health check passed: $($res.Content)"
                            $ok = $true
                            break
                        }
                    } catch {
                        Start-Sleep -Seconds 2
                    }
                }
                if (-not $ok) {
                    Write-Error "Health check failed at $env:HEALTH_URL"
                    exit 1
                }
                '''
            }
        }

        stage('Deployment Status') {
            steps {
                echo 'Employee Portal deployment completed.'
                echo "Application: ${env.PORTAL_URL}"
                echo "Health: ${env.HEALTH_URL}"
            }
        }
        stage('Complete Deployment') {
            steps {
                echo 'Pipeline finished cleanly.'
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