pipeline{
	agent any
	tools{ maven 'Maven'}
	stages{
		stage('Checkout'){
		steps{ git branch :'master',url:''}
		}
		stage('Build'){
		steps{ sh 'mvn clean package'}
		}
		stage('Test'){
		steps{ sh 'mvn test'}
		}
		stage('Run application'){
		steps{ sh 'java -jar target/Maven-1.0-SNAPSHOT.jar'}
		}
		}
	post{
	 	success{ echo 'Build and deployment successfull'}
	 	failure{ echo 'Build failed'}
	 	}
	 	}
