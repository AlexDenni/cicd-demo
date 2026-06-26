pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                python3 -m venv venv
                . venv/bin/activate
                pip install -r requirements.txt
                '''
            }
        }

        stage('Run Application') {
    steps {
        sh '''
        pkill -f "python.*app.py" || true
        nohup ./venv/bin/python app.py > app.log 2>&1 &
        sleep 5
        '''
    }
}
     stage('Health Check') {
    steps {
        sh '''
        sleep 5
        curl http://localhost:5000
        '''
    }
}    }
}
