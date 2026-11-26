# DevOps Lab -- Jenkins Pipelines and Freestyle Projects

This file contains simple, practical steps and code for the Jenkins
Pipeline and Freestyle experiments.

## Before starting

1.  Open Jenkins in your browser: `http://localhost:8080`.
2.  Sign in.
3.  For each experiment, create a separate Jenkins job using the name
    suggested below.
4.  After saving, click **Build Now** (or **Build with Parameters** for
    the parameterized job).
5.  Open the build number and select **Console Output** to see the
    result.

### Important: Choose the correct build step

-   **Pipeline experiments:** choose **New Item → Pipeline** and paste
    the code into **Pipeline → Definition → Pipeline script**.
-   **Freestyle experiments on Windows:** choose **Add build step →
    Execute Windows batch command**.
-   **Freestyle experiments on Linux:** choose **Add build step →
    Execute shell** and use the Linux code supplied below.

The commands depend on the computer where the Jenkins agent runs, not
just the computer where you open the browser.

------------------------------------------------------------------------

# Part A -- Jenkins Pipeline Experiments

## Experiment 2 -- Create a simple Jenkins Pipeline

### Steps

1.  Jenkins dashboard → **New Item**.
2.  Enter `Simple-Pipeline`.
3.  Select **Pipeline** → **OK**.
4.  Scroll to the **Pipeline** section.
5.  Set **Definition** to **Pipeline script**.
6.  Paste this code into the **Script** box.
7.  Click **Save → Build Now**.
8.  Open the build number → **Console Output**.

### Pipeline code

``` groovy
pipeline {
    agent any

    stages {
        stage('Hello') {
            steps {
                echo 'Hello Jenkins'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the project'
            }
        }

        stage('Finish') {
            steps {
                echo 'Pipeline completed successfully'
            }
        }
    }
}
```

### Expected result

The Console Output displays the three messages: `Hello Jenkins`,
`Building the project`, and `Pipeline completed successfully`.

------------------------------------------------------------------------

## Experiment 3 -- Jenkins pipeline for workspace file handling

### Steps

1.  Create a new item named `Workspace-File-Pipeline`.
2.  Select **Pipeline** → **OK**.
3.  In the Pipeline section, choose **Pipeline script**.
4.  Paste the code below.
5.  Click **Save → Build Now**.
6.  Open **Console Output** to check the messages and file listing.

### Pipeline code -- Windows agent

``` groovy
pipeline {
    agent any

    stages {
        stage('Create File') {
            steps {
                writeFile file: 'hello.txt', text: 'Hello from Jenkins workspace'
                echo 'File created'
            }
        }

        stage('Read File') {
            steps {
                script {
                    def content = readFile('hello.txt')
                    echo "File content: ${content}"
                }
            }
        }

        stage('List Files') {
            steps {
                bat 'dir'
            }
        }
    }
}
```

### Pipeline code -- Linux agent

Use this version instead if the Jenkins agent runs Linux. The only
platform-specific command here is `sh 'ls'`.

``` groovy
pipeline {
    agent any

    stages {
        stage('Create File') {
            steps {
                writeFile file: 'hello.txt', text: 'Hello from Jenkins workspace'
                echo 'File created'
            }
        }

        stage('Read File') {
            steps {
                script {
                    def content = readFile('hello.txt')
                    echo "File content: ${content}"
                }
            }
        }

        stage('List Files') {
            steps {
                sh 'ls'
            }
        }
    }
}
```

### Expected result

Jenkins creates `hello.txt` in the job workspace, reads its contents,
and lists the workspace files. The Console Output should show
`Hello from Jenkins workspace` and `hello.txt`.

------------------------------------------------------------------------

## Experiment 5 -- Parameterized Jenkins Pipeline

### Steps

1.  Create a new item named `Parameterized-Pipeline`.
2.  Select **Pipeline** → **OK**.
3.  In the Pipeline section, select **Pipeline script**.
4.  Paste the code below.
5.  Click **Save**.
6.  Select **Build with Parameters**.
7.  Enter a name and click **Build**.
8.  Open **Console Output**.

### Pipeline code

``` groovy
pipeline {
    agent any

    parameters {
        string(name: 'USERNAME', defaultValue: 'Student',
               description: 'Enter your name')
    }

    stages {
        stage('Welcome') {
            steps {
                echo "Welcome ${params.USERNAME}"
            }
        }
    }
}
```

### Expected result

If you enter `Ravi`, the output displays `Welcome Ravi`. The output
changes according to the name entered.

------------------------------------------------------------------------

## Experiment 7 -- Scheduled Jenkins Pipeline

### Steps

1.  Create a new item named `Scheduled-Pipeline`.
2.  Select **Pipeline** → **OK**.
3.  In the Pipeline section, select **Pipeline script**.
4.  Paste the code below.
5.  Click **Save**.
6.  Jenkins will schedule the job to run approximately every five
    minutes.
7.  Check **Build History** and open a build's **Console Output**.

### Pipeline code

``` groovy
pipeline {
    agent any

    triggers {
        cron('H/5 * * * *')
    }

    stages {
        stage('Scheduled Task') {
            steps {
                echo 'Hello Jenkins'
                echo 'This is a scheduled pipeline'
            }
        }
    }
}
```

### Expected result

Jenkins automatically starts a new build about every five minutes. `H/5`
means Jenkins chooses a consistent minute pattern in five-minute
intervals; it may not run at exactly 00, 05, 10, etc.

------------------------------------------------------------------------

## Experiment 9 -- Jenkins pipeline with multiple stages

### Steps

1.  Create a new item named `Multi-Stage-Pipeline`.
2.  Select **Pipeline** → **OK**.
3.  In the Pipeline section, select **Pipeline script**.
4.  Paste the code below.
5.  Click **Save → Build Now**.
6.  Open **Console Output**. You can also view the stage results in the
    Pipeline Stage View if available.

### Pipeline code

``` groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the application'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the application'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the application'
            }
        }
    }
}
```

### Expected result

The stages run in this order: **Build → Test → Deploy**.

------------------------------------------------------------------------

# Part B -- Jenkins Freestyle Experiments

## Common steps for Freestyle jobs

1.  Jenkins dashboard → **New Item**.
2.  Enter the job name.
3.  Select **Freestyle project** → **OK**.
4.  Open the **Build Steps** section.
5.  Click **Add build step**.
6.  On Windows, select **Execute Windows batch command**. On Linux,
    select **Execute shell**.
7.  Paste the matching code below.
8.  Click **Save → Build Now**.
9.  Open the build number → **Console Output**.

For Experiments 14 and 15, follow the additional configuration steps
given under those experiments.

------------------------------------------------------------------------

## Experiment 11 -- Freestyle job to create and copy files

### Windows code

Paste this into **Build Steps → Execute Windows batch command**.

``` bat
echo Hello Jenkins > file1.txt
copy file1.txt file2.txt
echo Files created and copied successfully
dir
```

### Linux code

Paste this into **Build Steps → Execute shell**.

``` sh
echo "Hello Jenkins" > file1.txt
cp file1.txt file2.txt
echo "Files created and copied successfully"
ls
```

### Expected result

The workspace contains `file1.txt` and `file2.txt`. The Console Output
displays the success message and file names.

------------------------------------------------------------------------

## Experiment 12 -- Continuous Integration and Continuous Delivery (CI/CD) using Jenkins

This is a simple lab demonstration of the CI/CD stages. The echo
commands show the stages in the Console Output; they do not perform a
real deployment.

### Step 1 -- Create a GitHub repository

1.  Sign in to GitHub.
2.  Create a repository named `CICD-Demo`.
3.  Add a file named `index.html` with this content:

``` html
<html>
<body>
    <h1>Hello Jenkins CI/CD</h1>
</body>
</html>
```

4.  Commit the file to the repository.
5.  Copy the repository URL.

### Step 2 -- Create the Jenkins Freestyle job

1.  Jenkins dashboard → **New Item**.
2.  Enter `CI-CD-Demo`.
3.  Select **Freestyle project** → **OK**.

### Step 3 -- Connect GitHub

1.  In **Source Code Management**, select **Git**.
2.  Paste the GitHub repository URL.
3.  Set the branch to `*/main` (use `*/master` if your repository's
    default branch is `master`).

### Step 4 -- Add the build commands

Under **Build Steps**, select **Execute Windows batch command** and
paste:

``` bat
echo Starting CI/CD Process
echo Building the application
echo Testing the application
echo Deploying the application
echo CI/CD completed successfully
```

For a Linux Jenkins agent, select **Execute shell** and paste:

``` sh
echo "Starting CI/CD Process"
echo "Building the application"
echo "Testing the application"
echo "Deploying the application"
echo "CI/CD completed successfully"
```

### Step 5 -- Run the job

1.  Click **Save**.
2.  Click **Build Now**.
3.  Open **Console Output**.

### Expected result

Jenkins checks out the GitHub source code and prints the Build, Test,
and Deploy messages. This is a demonstration only. A real CI/CD setup
needs actual build/test commands and a deployment target. To trigger
builds automatically after GitHub pushes, configure a webhook or Jenkins
polling trigger.

------------------------------------------------------------------------

## Experiment 13 -- Hello World Freestyle job and Jenkins environment variables

### Windows code

``` bat
echo Hello World
echo Job Name: %JOB_NAME%
echo Build Number: %BUILD_NUMBER%
echo Workspace: %WORKSPACE%
echo Jenkins Home: %JENKINS_HOME%
```

### Linux code

``` sh
echo "Hello World"
echo "Job Name: $JOB_NAME"
echo "Build Number: $BUILD_NUMBER"
echo "Workspace: $WORKSPACE"
echo "Jenkins Home: $JENKINS_HOME"
```

### Steps

1.  Create a Freestyle project named `HelloWorld`.
2.  Go to **Build Steps**.
3.  Select the correct command type for the Jenkins agent (Windows batch
    or Linux shell).
4.  Paste the matching code.
5.  Click **Save → Build Now**.
6.  Open **Console Output**.

### Expected result

The output displays `Hello World` and the job name, build number,
workspace path, and Jenkins home path.

### Meaning of the variables

-   `JOB_NAME` -- name of the Jenkins job.
-   `BUILD_NUMBER` -- current build number.
-   `WORKSPACE` -- folder used by the job.
-   `JENKINS_HOME` -- Jenkins data folder.

------------------------------------------------------------------------

## Experiment 14 -- Parameterized Freestyle project

### Steps

1.  Create a Freestyle project named `Parameterized-Freestyle`.
2.  In **General**, select **This project is parameterized**.
3.  Click **Add Parameter → String Parameter**.
4.  Set:
    -   Name: `STUDENT_NAME`
    -   Default Value: `Student`
    -   Description: `Enter your name`
5.  Under **Build Steps**, select the correct command type.

### Windows code

``` bat
echo Welcome to Jenkins
echo Student Name: %STUDENT_NAME%
echo Parameterized Build Completed
```

### Linux code

``` sh
echo "Welcome to Jenkins"
echo "Student Name: $STUDENT_NAME"
echo "Parameterized Build Completed"
```

### Run the job

1.  Click **Save**.
2.  Click **Build with Parameters**.
3.  Enter your name.
4.  Click **Build**.
5.  Open **Console Output**.

### Expected result

The Console Output displays the name entered in the parameter.

------------------------------------------------------------------------

## Experiment 15 -- Scheduled Freestyle project

### Steps

1.  Create a Freestyle project named `Scheduled-Freestyle`.
2.  In **Build Triggers**, select **Build periodically**.
3.  Enter this schedule:

``` text
H/5 * * * *
```

4.  Under **Build Steps**, select the correct command type.

### Windows code

``` bat
echo Hello Jenkins
echo This is a scheduled build
echo Scheduled Task Completed
```

### Linux code

``` sh
echo "Hello Jenkins"
echo "This is a scheduled build"
echo "Scheduled Task Completed"
```

### Finish

1.  Click **Save**.
2.  Jenkins runs the job approximately every five minutes.
3.  Check **Build History** and **Console Output**.

### Expected result

A new build is started automatically at the scheduled interval and
displays the three messages.

------------------------------------------------------------------------

# Quick revision -- Where does each code go?

  -----------------------------------------------------------------------
  Job type                            Where to paste the code
  ----------------------------------- -----------------------------------
  Pipeline                            New Item → Pipeline → Pipeline
                                      section → Pipeline script

  Freestyle on Windows                Configure → Build Steps → Execute
                                      Windows batch command

  Freestyle on Linux                  Configure → Build Steps → Execute
                                      shell
  -----------------------------------------------------------------------

# Important notes

-   Each experiment should be created as a separate Jenkins job.
-   A Pipeline script is Groovy-based Jenkins Pipeline code. Do not
    paste it into a Windows batch or Linux shell build step.
-   Windows commands such as `copy`, `dir`, and `%VARIABLE%` are not
    Linux commands.
-   Linux commands such as `cp`, `ls`, and `$VARIABLE` are not Windows
    batch syntax.
-   If a job fails, open **Console Output** and read the first error
    message.
-   Scheduled jobs run only while Jenkins is running and the job is
    enabled.
-   For the CI/CD demonstration, the printed messages represent stages;
    they are not a real build, test, or deployment.
