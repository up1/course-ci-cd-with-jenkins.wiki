```
node {
    stage('Pull code') {     
    }
    stage('Compile') {   
    }
    stage('SonarQube') {  
    }
    stage('Test') {  
    }
    stage('Package') {   
    }
    stage('Upload') {  
    }
    stage('Deploy') {   
    }
    stage('final testing') {
        parallel Chrome: {
            stage ('Chrome'){
            }
        }, Firefox: {
            stage ('Firefox'){
            }
        }, IE: {
            stage ('IE'){
            }
        }
    }
    stage('Notify') {
    }
}
```