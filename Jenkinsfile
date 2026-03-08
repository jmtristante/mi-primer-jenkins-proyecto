pipeline {
  agent any

  stages {
    stage('Build') {
      steps {
        echo '========== STAGE BUILD =========='
        echo 'Descargando dependencias'
        sh 'echo "Simulando: pip install -r requirements.txt"'
      }
    }

    stage('Test') {
      steps {
        echo '========== STAGE TEST =========='
        echo 'Ejecutando tests'
        sh 'echo "Simulando: pytest tests/"'
        sh 'echo "Tests pasados: 15/15"'
      }
    }

    stage('Report') {
      steps {
        echo '========== STAGE REPORT =========='
        sh 'date'
        echo 'Pipeline completada exitosamente'
      }
    }
  }

  post {
    always {
      echo '=== Finalizando pipeline ==='
    }
    success {
      echo 'Pipeline exitosa'
    }
    failure {
      echo 'Pipeline falló'
    }
  }
}
