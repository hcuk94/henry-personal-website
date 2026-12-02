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
                sh '''
                    set -eu

                    pagefind_version='1.6.0'
                    case "$(uname -m)" in
                        x86_64) pagefind_target='x86_64-unknown-linux-musl' ;;
                        aarch64|arm64) pagefind_target='aarch64-unknown-linux-musl' ;;
                        *) echo "Unsupported Pagefind build architecture: $(uname -m)" >&2; exit 1 ;;
                    esac

                    pagefind_archive="pagefind-v$pagefind_version-$pagefind_target.tar.gz"
                    pagefind_url="https://github.com/Pagefind/pagefind/releases/download/v$pagefind_version/$pagefind_archive"
                    pagefind_tmp="$(mktemp -d)"
                    trap 'rm -rf "$pagefind_tmp"' EXIT

                    if command -v curl >/dev/null 2>&1; then
                        curl --fail --location --silent --show-error "$pagefind_url" --output "$pagefind_tmp/$pagefind_archive"
                        curl --fail --location --silent --show-error "$pagefind_url.sha256" --output "$pagefind_tmp/$pagefind_archive.sha256"
                    elif command -v wget >/dev/null 2>&1; then
                        wget --quiet "$pagefind_url" --output-document="$pagefind_tmp/$pagefind_archive"
                        wget --quiet "$pagefind_url.sha256" --output-document="$pagefind_tmp/$pagefind_archive.sha256"
                    else
                        echo 'Pagefind setup requires curl or wget on the Jenkins agent' >&2
                        exit 1
                    fi

                    (cd "$pagefind_tmp" && sha256sum --check "$pagefind_archive.sha256")
                    tar --extract --gzip --file "$pagefind_tmp/$pagefind_archive" --directory "$pagefind_tmp"
                    "$pagefind_tmp/pagefind" --site _site
                '''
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
                        rsync --archive --compress --delete --omit-dir-times \
                            --rsh="ssh -i $SSH_KEY -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new" \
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
                        rsync --archive --compress --delete --omit-dir-times \
                            --rsh="ssh -i $SSH_KEY -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new" \
                            _site/ "$SSH_USER@$DEPLOY_HOST_WWW1:/var/www/henrycole.uk/html/"
                        rsync --archive --compress --delete --omit-dir-times \
                            --rsh="ssh -i $SSH_KEY -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new" \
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
