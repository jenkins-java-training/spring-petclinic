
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

stage('JMeter Performance Test') {
    steps {
        sh '''
            set -eu

            # Download and install JMeter
            JMETER_VERSION=5.6.3

            curl -fsSL \
              https://archive.apache.org/dist/jmeter/binaries/apache-jmeter-${JMETER_VERSION}.tgz \
              -o /tmp/jmeter.tgz

            tar -xzf /tmp/jmeter.tgz -C /opt

            export PATH="/opt/apache-jmeter-${JMETER_VERSION}/bin:$PATH"

            # Start Spring PetClinic
            APP_JAR=$(find target -maxdepth 1 -name '*.jar' \
                ! -name '*-sources.jar' \
                ! -name '*-javadoc.jar' | head -n 1)

            java -jar "$APP_JAR" --server.port=8080 \
                > app.log 2>&1 &

            APP_PID=$!
            trap 'kill "$APP_PID" 2>/dev/null || true' EXIT

            # Wait for application startup
            for i in $(seq 1 60); do
                if curl -fsS http://localhost:8080/ >/dev/null; then
                    break
                fi
                sleep 2
            done

            curl -fsS http://localhost:8080/ >/dev/null

            # Execute JMeter
            mkdir -p jmeter
            rm -rf jmeter/report jmeter/results.csv

            jmeter -n \
                -t jmeter/petclinic.jmx \
                -Jhost=127.0.0.1 \
                -Jport=8080 \
                -l jmeter/results.csv \
                -e \
                -o jmeter/report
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
        
        script {
    if (fileExists('jmeter/results.csv')) {
        perfReport(
            sourceDataFiles: 'jmeter/results.csv'
        )
    }

    if (fileExists('jmeter/report/index.html')) {
        publishHTML(target: [
            reportDir: 'jmeter/report',
            reportFiles: 'index.html',
            reportName: 'JMeter Report',
            keepAll: true,
            alwaysLinkToLastBuild: true,
            allowMissing: true
        ])
    }
}
        
        }

        success {
            echo 'Build and static analysis completed!'
        }

        failure {
            echo 'Build or static analysis failed!'
        }
    }
}
