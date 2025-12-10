pipeline {
    agent any // Or specify a specific agent if needed

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/minkahbaraka/fitnesse-test.gitl' // Replace with your repository URL
            }
        }

        stage('Run FitNesse Tests') {
            steps {
                script {
                    // Use Maven to run FitNesse tests if using the JUnit runner
                    sh 'mvn clean install -Dfitnesse.suite=MyTestSuite' // Replace with your FitNesse suite name
                    // Alternatively, if not using Maven/JUnit runner, directly execute FitNesse
                    // sh 'java -jar fitnesse.jar -c "MyTestSuite?suite&format=xml" -p 8080 -d .'
                }
            }
        }

        stage('Publish Results') {
            steps {
                junit '**/target/surefire-reports/TEST-*.xml' // Or specify the path to your FitNesse JUnit XML reports
            }
        }
    }

    post {
        always {
            // Optional: Clean up workspace or send notifications
        }
    }
}
