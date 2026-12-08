pipeline {
    agent any

    stages {
        stage("Prepare") {
            steps {
                bat "cp /home/azureuser/configfiles/dev_configfiles/echopulse/docker-compose.yml docker-compose.yml"
            }
        }

        stage("Deploy") {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'ghcr-credentials',
                    usernameVariable: 'GHCR_USER',
                    passwordVariable: 'GHCR_TOKEN'
                )]) {
                    bat '''
                        set +x
                        echo "$GHCR_TOKEN" | docker login ghcr.io -u "$GHCR_USER" --password-stdin

                        docker compose -f docker-compose.yml pull echo.pulse.api

                        docker compose -f docker-compose.yml up -d --no-deps echo.pulse.api
                    '''
                }
            }
        }
    }
}
