This page will guide you through with details steps of configuring this pipeline into Jenkins.

### Prerequisite
You need to install following plugin in Jenkins.
- https://plugins.jenkins.io/workflow-aggregator/
- https://plugins.jenkins.io/pipeline-maven/

### Preparation

1. The first step to configure pipeline is to configure the following environment variables in Jenkins -
> JGIT_PIPELINE_DEFAULT_GIT_REPOS - This environment variables will have all the git repositories path on which this pipeline will work. Git repositories have to be configured semicolon (;) separated. 

To configure this environment variable -
* Click on **Manage Jenkins** on the home page and then **Configure System**

[[images/configuring_pipeline/1_configure_system.png]]

* Now under **Global properties ** -> **Environment Variables** defines these 2 variables

[[images/configuring_pipeline/2_environment_variables.png]]


> JGIT_PIPELINE_DEFAULT_NOTIFICATION_EMAIL - Pipeline success/fail notification will be sent to this email id. 
On similar lines configure this environment variable as well.



2. The second step in configuring the pipeline is to define Credentials in Jenkins by the name of **JGIT_PIPELINE_TARGET_REPOS_CREDS**
* Credentials has to be of type _username password_.
* Also these credentials should have developer access on these repositories.
[[images/configuring_pipeline/6_credential_setup.png]]

**Note - in current version all the git repos that you are intended to manage with this pipeline should be accessible by this defined credential.**

To configure the Credentials follow the steps "Adding new global credentials" in the following link https://www.jenkins.io/doc/book/using/using-credentials/


3. The third step is to configure the maven plugin via the name of JGIT_PIPELIE_MAVEN_PLUGIN
* Click on **Manage Jenkins** on the home page and then **Global Tool Configuration**

[[images/configuring_pipeline/3_global_tool_configuration.png]]

* Under the maven section defines add maven with the name 'JGIT_PIPELINE_MAVEN_PLUGIN'

[[images/configuring_pipeline/4_maven_installation.png]]

### Configure Pipeline
To configure pipeline you have the following three options. 
1. If GitHub is directly accessible from your Jenkins you can directly point to this GitHub repo master branch and configure the pipeline.
2. If Github is not directly accessible to your Jenkins then you can try mirroring this repo to your git hosting GitLab etc and then configure the pipeline from there.
3. Clone the code from this repository and upload the code in your Git set up and configure from there. Note: this approach of not suggested reason being with this approach you will loose on all the new features and updates coming in this pipeline. (Use this as a last option)

**Configuring pipeline directly from github**
* To configure pipeline go **New Items** -> Enter the name of the pipeline -> **Select Pipeline** and Click **Ok** 
* In the pipeline section
* * Select pipeline from SCM
* * SCM = GIT
* * Branch Specifier = */master (default value)
* * Script Path = pipeline/1.x/Jenkinsfile_1.0 
* * Uncheck the 'Lightweight checkout'. **Note** this is important
* * Save the changes !!! 

[[images/configuring_pipeline/5_configure_pipeline.png]]