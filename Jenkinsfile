// PulseCI Pipeline Definition — pulseci-api-service (develop branch)
// Language: Python | Priority: MEDIUM (develop branch = +10, fix keyword = +10)

pipeline {
    agent { label 'python' }

    environment {
        PYTHON_VERSION = '3.11'
        FLASK_ENV      = 'testing'
    }

    stages {
        stage('Init') {
            steps {
                echo 'Setting up Python virtual environment...'
                sh 'pip install -r requirements.txt'
                sh 'pip install pytest coverage flake8'
            }
        }

        stage('Build') {
            steps {
                echo 'Syntax-checking and compiling Python modules...'
                sh 'python -m py_compile app.py'
                sh 'python -m py_compile auth/middleware.py'
                sh 'flake8 . --count --max-line-length=120 --statistics'
            }
        }

        stage('Test') {
            steps {
                echo 'Running pytest suite with coverage...'
                sh 'pytest tests/ -v --cov=. --cov-report=xml'
                sh 'coverage report --fail-under=70'
            }
        }

        stage('Deploy') {
            when { anyOf { branch 'main'; branch 'release/*' } }
            steps {
                echo 'Starting gunicorn server...'
                sh 'gunicorn app:app --bind 0.0.0.0:8000 --daemon'
                sh 'sleep 2 && curl -f http://localhost:8000/health'
            }
        }
    }
}
