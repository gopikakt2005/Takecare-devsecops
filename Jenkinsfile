pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        IMAGE_NAME = 'takecare-app'
        APP_URL = 'http://127.0.0.1:8002'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'TakeCare source code checked out'
            }
        }

        stage('SAST - Semgrep') {
            steps {
                sh '''
                    docker run --rm \
                    -v "$WORKSPACE:/src" \
                    -w /src \
                    semgrep/semgrep:latest \
                    semgrep scan --config auto \
                    --json --output /src/sast-report.json /src || true
                '''
            }
        }

        stage('Dependency Scan') {
            steps {
                sh '''
                    docker run --rm \
                    -v "$WORKSPACE:/src" \
                    -w /src \
                    python:3.10-slim \
                    sh -c "pip install --no-cache-dir pip-audit && pip-audit -r requirements.txt -f json -o dependency-report.json || true"
                '''
            }
        }

        stage('DAST - OWASP ZAP') {
            steps {
                sh '''
                    curl -f "$APP_URL" -o /dev/null

                    docker run --rm --network host \
                    -v "$WORKSPACE:/zap/wrk/:rw" \
                    ghcr.io/zaproxy/zaproxy:stable \
                    zap-baseline.py \
                    -t "$APP_URL" \
                    -J dast-report.json \
                    -r dast-report.html || true
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Application Check') {
            steps {
                sh '''
                    docker run --rm \
                    ${IMAGE_NAME}:${BUILD_NUMBER} \
                    python manage.py check
                '''
            }
        }

        stage('Archive Security Reports') {
            steps {
                archiveArtifacts artifacts: '*-report.json, *-report.html',
                    allowEmptyArchive: true
            }
        }
    }

    post {
        success {
            echo 'TakeCare Pipeline Completed!'
        }

        failure {
            echo 'TakeCare Pipeline Failed - Check Console Output'
        }
    }
}
