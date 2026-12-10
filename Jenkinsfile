pipeline{
    agent any
    environment {
        DIRECTORY_PATH="pipeline_repo"
        TESTING_ENVIRONMENT="dev"
        PRODUCTION_ENVIRONMENT="main"
    }
    stages{
        stage("Build"){
            steps{
                echo "Fetch the source code from the directory path specified by the environment variable"
                echo "Compile the code and generate any necessary artefacts"
            }
            post{
                success{
                    echo "========Build executed successfully========"
                }
                failure{
                    echo "========Build execution failed========"
                }
            }
        }
        stage("Test"){
            steps{
                echo "Unit tests"
                echo "Integration tests"
            }
            post{
                success{
                    echo "========Test executed successfully========"
                }
                failure{
                    echo "========Test execution failed========"
                }
            }
        }
        stage("Code Quality Check"){
            steps{
                echo "Check the quality of the code"
            }
            post{
                success{
                    echo "========Code Quality Check executed successfully========"
                }
                failure{
                    echo "========Code Quality Check execution failed========"
                }
            }
        }
        stage("Deploy"){
            steps{
                echo "Deploy the application to a testing environment specified by the environment variable"
            }
            post{

                success{
                    echo "========Deploy executed successfully========"
                }
                failure{
                    echo "========Deploy execution failed========"
                }
            }
        }
        stage("Approval"){
            steps{
                sleep 10
            }
            post{
                success{
                    echo "========Approval received========"
                }
                failure{
                    echo "========Approval not received========"
                }
            }
        }
        stage("Deploy to Production"){
            steps{
                echo "Project deployed from $DIRECTORY_PATH to $PRODUCTION_ENVIRONMENT"
            }
            post{
                success{
                    echo "========Deploy to Production executed successfully========"
                    mail to: "s223512028@deakin.edu.au",
                        subject: "Deployment: Successful",
                        body: "Deployment was successful"
                }
                failure{
                    echo "========Deploy to Production execution failed========"
                    mail to: "s223512028@deakin.edu.au",
                        subject: "Deployment: Failure",
                        body: "Deployment was not successful"
                }
            }
        }
        
    }
}