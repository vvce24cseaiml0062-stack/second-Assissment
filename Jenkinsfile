
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven3'
    }

    stages {

        // Stage 1: Get source code from GitHub
        stage('SCM Synchronization') {
            steps {
                echo 'Pulling latest code from GitHub'
                checkout scm
            }
        }

        // Stage 2: Validate Maven project
        stage('Static Verification') {
            steps {
                echo 'Checking Maven project'
                bat 'mvn validate'
            }
        }

        // Stage 3: Compile and execute JUnit tests
        stage('Compilation & Automated Testing') {
            steps {
                echo 'Compiling and running tests'
                bat 'mvn clean package'
            }

            post {
                always {
                    echo 'Publishing JUnit test reports'
                    junit allowEmptyResults: true,
                          testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }

        // Stage 4: SonarQube Code Quality Analysis
        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube analysis'

                withSonarQubeEnv('SonarQube-Local') {

                    withCredentials([
                        string(
                            credentialsId: 'sonar-token',
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {

                        bat '''
                            echo Checking SonarQube credentials...

                            if not defined SONAR_TOKEN (
                                echo ERROR: SonarQube token is missing
                                exit /b 1
                            )

                            echo Token successfully loaded.
                            echo Running SonarQube analysis...

                            mvn sonar:sonar "-Dsonar.token=%SONAR_TOKEN%"
                        '''
                    }
                }
            }
        }
    }

    // Final pipeline status
    post {
        success {
            echo 'SUCCESS: Build, Testing and SonarQube Analysis completed!'
        }

        failure {
            echo 'FAILED: Check Jenkins Console Output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
