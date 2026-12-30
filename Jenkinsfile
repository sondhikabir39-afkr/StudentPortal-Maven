pipeline{
    agent any

    stages{
        stage('checkout'){
            steps{
                echo 'take the code'
            }
        }
    

                stage('build'){
                    steps{
                        sh 'mvn clean compile'
                    }
                 }
        stage('testing'){
            steps{
                sh 'mvn test'
            }
            post {
             always {
             junit 'target/surefire-reports/*.xml'
         }
    }
        }
        stage('packaging'){
            steps{
                sh 'mvn package'
            }
        }
        stage('archive-artifacts'){
            steps{
                archiveArtifacts artifacts: 'target/*.war', fingerprint:true
            }
        }
        stage('tomcat deployment'){
            steps{
                withCredentials([usernamePassword(
                    credentialsId:'deployment',
                    usernameVariable: 'Tomcat_User',
                    passwordVariable:'Tomcat_Pass'
                    )])
                {
                                 sh '''
                 curl --fail --show-error \
                   --user "$TOMCAT_USER:$TOMCAT_PASS" \
                   --upload-file target/StudentPortal-1.0.war \
                   "http://172.31.10.128:8080/manager/text/deploy?path=/StudentPortal&update=true"
            '''
        
    }
            }
        }
    }
}
// pipeline {
//     agent any

//     stages {
//         stage('Checkout') {
//             steps {
//                 echo 'Source code fetched from GitHub'
//             }
//         }

//         stage('Build') {
//             steps {
//                 sh 'mvn clean compile'
//             }
//         }

//      stage('Test') {
//        steps {
//         sh 'mvn test'
//     }
//        post {
//           always {
//             junit 'target/surefire-reports/*.xml'
//         }
//     }
// }

//         stage('Package WAR') {
//             steps {
//                 sh 'mvn package -DskipTests'
//             }
//         }

//         stage('Verify WAR') {
//             steps {
//                 sh 'ls -lh target/*.war'
//             }
//         }
//         stage('Archive Artifact') {
//     steps {
//         archiveArtifacts artifacts: 'target/*.war', fingerprint: true
//     }
// }
//         stage('Deploy to Tomcat') {
//     steps {
//         withCredentials([usernamePassword(
//             credentialsId: 'tomcat-deploy',
//             usernameVariable: 'TOMCAT_USER',
//             passwordVariable: 'TOMCAT_PASS'
//         )]) {
//             sh '''
//                 curl --fail --show-error \
//                   --user "$TOMCAT_USER:$TOMCAT_PASS" \
//                   --upload-file target/StudentPortal-1.0.war \
//                   "http://172.31.8.77:8080/manager/text/deploy?path=/StudentPortal&update=true"
//             '''
//         }
//     }
// }
//     }
// }
