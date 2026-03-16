pipeline{
  agent any
  stages{
    stage('Clone'){
      steps{
        git url : 'https://github.com/chethan6186/prct2-jk.git', branch: 'main'
          }
    }
    stage('Run Script'){
      steps{
        sh'chmod +x script.sh'
        sh'./script.sh'
      }
    }
  }
}
