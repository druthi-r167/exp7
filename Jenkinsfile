pipeline{
  agent any
  stages{
    stage('1. Checkout source code'){
      steps{
      echo 'Pulling code from Git repo'
      checkout scm
    }
  }
  stage('2. Build and execute'){
    steps{
    echo 'executing first.py'
    bat '"C:/Users/Druthi/AppData/Local/Programs/Python/Python315/python.exe" first.py'
  }
}
stage('3. Code stability check'){
  steps{
  echo 'Verifying pipeline execution'
  bat 'echo"Python executed successfully"'
  }
  }
}
    post{
      success{
        echo 'SUCCESS:Pipeline executed successfully'
      }
      failure{
        echo 'FAILURE:Pipeline failed'
      }
    }
  }
