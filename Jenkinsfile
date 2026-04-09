pipeline {
  agent any
  stages {
    stage('Stage1') {
      steps {
        echo 'Stage one executed'
      }
    }

    stage('Stage2') {
      steps {
        echo 'Stage 2 Step 1 executed'
        echo 'Stage 2 Step 2 executed'
      }
    }

    stage('Stage3') {
      parallel {
        stage('Stage3') {
          steps {
            echo 'Parallel step executed'
          }
        }

        stage('Stage4') {
          steps {
            echo 'Parallel step executed'
          }
        }

      }
    }

  }
}