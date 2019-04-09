# Jenkins

**Jenkins** is a self-contained, open source automation server which can be used to automate all sorts of tasks related to building, testing, delivering and/or deploying software.

**Jenkins** can be installed through native system packages, Docker, or even run standalone by any machine with a Java Runtime Environment (JRE) installed.

## Using a Jenkinsfile (Pipeline)

Jenkins Pipeline is a suite of plugins that supports implementing and integrating continuous delivery pipelines into Jenkins. Pipeline provides an extensible set of tools for modeling simple-to-complex delivery pipelines "as code" via the Pipeline DSL.

## Deployment

The most basic continuous delivery pipeline will have, at minimum, three stages which should be defined in a Jenkinsfile: _**Build**_, _**Test**_, and _**Deploy**_.

**## the RunWAR Jenkinsfile**

`pipeline {`
    `agent any`

    `stages {`
		   `stage('Preparation') { // for display purposes`
		      `// Get some code from a GitHub repository`
		      `git 'https://github.com/cfmlprojects/runwar.git'`
		   `}`
		   `stage('Build') {`
		      `if (isUnix()) {`
		         `sh "'$WORKSPACE/gradlew' publishRunwarPublicationToMavenRepository"`
		      `} else {`
		         `bat("$WORKSPACE/runwar" publishRunwarPublicationToMavenRepository)`
		      `}`
		   `}`
		   `stage('Results') {`
		      `junit '**/target/surefire-reports/TEST-*.xml'`
		      `archive 'dist/*.jar'`
		   `}`
    `}`

    `post {`
        `always  {`
            `echo "Build completed. currentBuild.result = ${currentBuild.result}"`
        `}`

        `changed {`
            `echo 'Build result changed'`

            `script {`
                `if(currentBuild.result == 'SUCCESS') {`
                    `echo 'Build has changed to SUCCESS status'`
                `}`
            `}`
        `}`

        `failure {`
            `echo 'Build failed'`
        `}`

        `success {`
            `echo 'Build was a success'`
        `}`
        `unstable {`
            `echo 'Build has gone unstable'`
        `}`
    `}`
`}`

