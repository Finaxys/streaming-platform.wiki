Note : If you want to see how to install Jenkins, check out the doc : [Jenkins installation](https://github.com/Finaxys/streaming-platform/wiki/Jenkins-Installation)

# Create a Jenkins pipeline

<!-- MarkdownTOC -->

- [Configuration on the Jenkins Web Interface](#configuration-jenkins)
- [Configuration on Github](#configuration-github)

<!-- /MarkdownTOC -->

<a name="configuration-jenkins"></a>
## Configuration on Jenkins Web Interface
Log in with your account to the [Jenkins Web Interface](http://167.114.228.137:8080/)
In the left menu, click on "New item".

### In "General" tab
    - Pipeline name : <your pipeline name>
    - Select "Pipeline"
    - Click "Ok"
    - Description : <description text>

    - Check "Discard old builds"
        - Max # of builds to keep : 50
        - Check "GitHub project"
            - Project url : <your_git_https_url> (eg: https://github.com/Finaxys/streaming-platform.git/ )
       
### In "Build Triggers" tab
    - Check "GitHub hook trigger for GITScm polling"
  
### In "Pipeline" tab
    - Definition : Select "Pipeline script from SCM"
       - SCM : Select "Git"
           - Repository url : <your_repo_url/> (Don't forget the ending '/' ! eg: https://github.com/Finaxys/streaming-platform.git/)
           - Add the credentials (or click on "Advanced" to configure it (see instruction just below)
           - To Add Credentials (The steps may differ according to your the configuration you want): 
               - Kind : Select "SSH Username with private key"
               - Username : <your-github-username>
               - Private Key : Enter directly
               - Key : <Copy/Paste the private ssh key>
               - Click on "Add"
       - Fill the script path (from the root of your project) (eg: Jenkinsfile)
    
         Here is an example of jenkinsFile : 

           /* ---- BEGIN ---- */
           node {
                    git branch: 'master', url: 'git@github.com:Finaxys/streaming-platform.git'
                    GIT_COMMIT = sh(returnStdout: true,script: "git log -n 1 --pretty=format:'%h'")

                    stage ('Compile') {
                        sh 'mvn compile -pl inject-layer,stream-layer2'
                    }
    
                   stage ('Test') {
                       sh 'mvn test -pl inject-layer,stream-layer2'
                   }
    
                   stage ('Package') {
                       sh 'mvn package -pl inject-layer,stream-layer2'
                       sh 'echo ${WORKSPACE}'
                   }

                   stage('Archival') {
                       archiveArtifacts 'stream-layer2/target/*.jar'
                       sh 'rm -rf /home/artifacts/'+GIT_COMMIT
                       sh 'mkdir /home/artifacts/'+GIT_COMMIT
                       sh 'cp ${WORKSPACE}/stream-layer2/target/FinanceFlinkProject*.jar /home/artifacts/'+GIT_COMMIT
                       sh 'cp ${WORKSPACE}/stream-layer2/target/FinanceFlinkProject*.jar /home/snapshots'
	               sh 'rm -f ${WORKSPACE}/stream-layer2/target/FinanceFlinkProject_dev.jar'
                       sh 'mv ${WORKSPACE}/stream-layer2/target/FinanceFlinkProject*.jar  ${WORKSPACE}/stream-layer2/target /FinanceFlinkProject_dev.jar'
                   }

                   stage('Deploy') {
                       sh '/var/lib/jenkins/flink-1.4.2/bin/flink run ${WORKSPACE}/stream-layer2/target/FinanceFlinkProject_dev.jar'
                       cleanWs()
                   }
                }
           /* ----- END ----- */

        - Check "Lightweight checkout"

<a name="configuration-github"></a>
## Configuration on Github
### Add the webhook url
    - You have to add the webhook url into the project's Github repository in order to
      get the "Auto Trigger" mechanism to work : 
      Settings > Webhooks > Service > Add Webhook > Fill the payload URL with your Jenkins webhook
    - Check "Just the push event"

Now, your Jenkins pipeline will automatically trigger whenever the repository changes (new commit).




