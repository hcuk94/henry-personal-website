pipeline {
    agent {
        label 'docker-agent-jekyll'
    }

    options {
        disableConcurrentBuilds()
        timestamps()
    }

    environment {
        JEKYLL_ENV = 'production'
    }

    stages {
        stage('Install dependencies') {
            steps {
                sh 'bundle install'
            }
        }

        stage('Build site') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'staging' || env.CHANGE_TARGET == 'staging') {
                        sh 'bundle exec jekyll build --drafts --config _config.yml,_config.staging.yml'
                    } else {
                        sh 'bundle exec jekyll build'
                    }
                }
                sh 'npm install --global pagefind'
                sh 'pagefind --site _site'
            }
        }

        stage('Deploy staging') {
            when {
                branch 'staging'
            }
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'ssh-key-cicduser',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    ),
                    string(credentialsId: 'servername-www1', variable: 'DEPLOY_HOST')
                ]) {
                    sh '''
                        rsync --archive --compress --delete \\
                            --rsh="ssh -i $SSH_KEY -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new" \\
                            _site/ "$SSH_USER@$DEPLOY_HOST:/var/www/staging.henrycole.uk/html/"
                    '''
                }
            }
        }

        stage('Deploy production') {
            when {
                branch 'main'
            }
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'ssh-key-cicduser',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    ),
                    string(credentialsId: 'servername-www1', variable: 'DEPLOY_HOST_WWW1'),
                    string(credentialsId: 'servername-www2', variable: 'DEPLOY_HOST_WWW2')
                ]) {
                    sh '''
                        rsync --archive --compress --delete \\
                            --rsh="ssh -i $SSH_KEY -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new" \\
                            _site/ "$SSH_USER@$DEPLOY_HOST_WWW1:/var/www/henrycole.uk/html/"
                        rsync --archive --compress --delete \\
                            --rsh="ssh -i $SSH_KEY -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new" \\
                            _site/ "$SSH_USER@$DEPLOY_HOST_WWW2:/var/www/henrycole.uk/html/"
                    '''
                }
            }
        }
    }

    post {
        always { cleanWs() }
    }
}
