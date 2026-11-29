
pipeline {
    agent {
        docker {
            image 'maven:3.9.9-eclipse-temurin-17'
            args '-v /root/.m2:/root/.m2'
        }
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'develop',
                    url: 'https://github.com/jenkins-java-training/spring-petclinic.git'
            }
        }

        stage('Build & Test') {
            steps {
                sh 'mvn clean package -Dcheckstyle.skip=true'
            }
        }

        stage('Static Analysis') {
            steps {
                sh '''
                    mvn org.apache.maven.plugins:maven-checkstyle-plugin:3.6.0:checkstyle \
                        -Dcheckstyle.config.location=sun_checks.xml

                    mvn org.apache.maven.plugins:maven-pmd-plugin:3.28.0:pmd \
                        org.apache.maven.plugins:maven-pmd-plugin:3.28.0:cpd

                    mvn com.github.spotbugs:spotbugs-maven-plugin:4.10.5.0:spotbugs
                '''
            }
        }

    }

    post {
        always {
            junit allowEmptyResults: true,
                  testResults: 'target/surefire-reports/*.xml'

            recordIssues enabledForFailure: true,
                tools: [
                    checkStyle(pattern: '**/target/checkstyle-result.xml'),
                    pmdParser(pattern: '**/target/pmd.xml'),
                    cpd(pattern: '**/target/cpd.xml'),
                    spotBugs(pattern: '**/target/spotbugsXml.xml')
                ]

            archiveArtifacts artifacts: 'target/*.jar',
                             allowEmptyArchive: true,
                             fingerprint: true
        }

        success {
            echo 'Build and static analysis completed!'
        }

        failure {
            echo 'Build or static analysis failed!'
        }
    }
}
