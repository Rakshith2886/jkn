pipeline {
    agent any

    parameters {
        string(
            name: 'DOCKERHUB_REPO',
            defaultValue: 'rakshith2886/jkn',
            description: 'Docker Hub image repository, for example username/my-app'
        )
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                script {
                    if (!(params.DOCKERHUB_REPO ==~ /^[a-z0-9]+([._-][a-z0-9]+)*(\/[a-z0-9]+([._-][a-z0-9]+)*)?$/)) {
                        error('Set DOCKERHUB_REPO to a valid Docker Hub image repository.')
                    }
                    if (!fileExists('Dockerfile')) {
                        error('A Dockerfile is required at the repository root.')
                    }
                }
            }
        }

        stage('Build and Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKERHUB_USERNAME',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    script {
                        env.DOCKERHUB_REPO = params.DOCKERHUB_REPO
                        if (isUnix()) {
                            sh '''
                                set +x
                                printf '%s' "$DOCKERHUB_TOKEN" | docker login --username "$DOCKERHUB_USERNAME" --password-stdin
                                docker build --tag "$DOCKERHUB_REPO:$BUILD_NUMBER" --tag "$DOCKERHUB_REPO:latest" .
                                docker push "$DOCKERHUB_REPO:$BUILD_NUMBER"
                                docker push "$DOCKERHUB_REPO:latest"
                                docker logout
                            '''
                        } else {
                            bat '''
                                @echo off
                                powershell -NoProfile -Command "$env:DOCKERHUB_TOKEN | docker login --username $env:DOCKERHUB_USERNAME --password-stdin"
                                if errorlevel 1 exit /b %errorlevel%
                                docker build --tag "%DOCKERHUB_REPO%:%BUILD_NUMBER%" --tag "%DOCKERHUB_REPO%:latest" .
                                if errorlevel 1 exit /b %errorlevel%
                                docker push "%DOCKERHUB_REPO%:%BUILD_NUMBER%"
                                if errorlevel 1 exit /b %errorlevel%
                                docker push "%DOCKERHUB_REPO%:latest"
                                if errorlevel 1 exit /b %errorlevel%
                                docker logout
                            '''
                        }
                    }
                }
            }
        }
    }
}
