pipeline{
  agent any
  stages {
    stage('checkout') {
      steps {
        deleteDir()
        sh '''
        git clone https://github.com/Ameesha-vijayan/devshop1.git
        '''
      }
    }
    stage('deploy') {
      steps {
        sh '''
        rm -rf /var/www/html/*
        cp -r devshop1/* /var/www/html/
        '''
        }
        }
        }
        }
