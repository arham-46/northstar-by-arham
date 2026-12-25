
pipeline {
    agent any

    environment {
        S3_BUCKET = 'Northstar-by-arham'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/arham-46/Northstar-by-arham.git'
            }
        }

        stage('Validate Website') {
            steps {
                sh '''
                    if [ ! -f index.html ]; then
                        echo "ERROR: index.html not found!"
                        exit 1
                    fi

                    echo "Website validation successful!"
                '''
            }
        }

        stage('Deploy to S3') {
            steps {
                sh '''
                    aws s3 cp index.html s3://${S3_BUCKET}/index.html

                    echo "Website successfully deployed!"
                '''
            }
        }
    }

    post {
        success {
            echo 'Northstar deployment completed successfully!'
        }

        failure {
            echo 'Northstar deployment failed!'
        }
    }
}

