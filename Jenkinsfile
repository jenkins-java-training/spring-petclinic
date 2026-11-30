
pipeline {
    agent any

    stages {
        stage('JMeter Performance Test') {
            steps {
                sh '''
                    docker run --rm \
                      -v "$WORKSPACE:/work" \
                      --entrypoint jmeter \
                      dhanasekarsiva/jmeter:v5.6.3 \
                      -n -t /work/performance/test.jmx \
                      -l /work/performance/results.jtl
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'performance/results.jtl',
                             allowEmptyArchive: true
        }
    }
}
