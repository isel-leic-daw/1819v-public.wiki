## Configure gcloud access

* Obtain access token: `gcloud auth login`
  * The OAuth 2.0 code flow will be used to authenticate the user, ask for consent and obtain an access token
* Check access tokens: `gcloud auth list`  

* List projects: `gcloud projects list`
* Configure `gcloud` to use the project: `gcloud config set project <project-id>` 
* Run `gcloud compute instances list` to list all available instances.

## Creating an instance via the Cloud Console

* Follow the instructions in [Creating and Starting a VM Instance](https://cloud.google.com/compute/docs/instances/create-start-instance)
* Take the following into consideration when creating the instance
  * Select an european region (e.g. `europe-west2`)
  * Select an unexpensive machine type (e.g. `f1-micro`) 
  * Select the `CentOS 7` boot disk with 10Gb
  * On the "Firewall" settings, select "Allow HTTP traffic" and "Allow HTTPS traffic"
* Wait for the instance to be provisioned
* Run `gcloud compute instances list` to check for instance

## SSH keys

* Create an SSH key pair following the instructions in [Creating a new SSH key](https://cloud.google.com/compute/docs/instances/adding-removing-ssh-keys)
* Add the **public** key to the project metada following the instructions in [Adding or removing project-wide public SSH keys](https://cloud.google.com/compute/docs/instances/adding-removing-ssh-keys)
* Follow the instruction in [Connecting to Instances](https://cloud.google.com/compute/docs/instances/connecting-to-instance) to connect to an instance

## Setting up the VM requirements

* Inside the VM run
  * `sudo yum update`
  * `sudo yum install java-1.8.0-openjdk`
* Check that the Java JRE is properly configured by running `java -version`

## Create Spring Boot project

* Create Spring Boot project
* Add a simple "Hello World" controller
* Run `./gradlew bootJar` to create a single JAR with the application and all non-JRE dependencies
* Check the JAR locally by running `java -jar build/libs/gcp-0.0.1-SNAPSHOT.jar`
* Upload the JAR into the VM by running `gcloud compute scp build/libs/gcp-0.0.1-SNAPSHOT.jar instance-1:~`

## Running the Spring Boot project

* Run `sudo java -jar gcp-0.0.1-SNAPSHOT.jar --server.port=80`
* Access `http://<instance IP>/hello` in the browser
