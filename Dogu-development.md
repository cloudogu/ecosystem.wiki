## How to create a dogu
#### 1. Create a new directory (/ecosystem/containers/'newDoguName') and place these essential files into it:
 * `Dockerfile` --> Creation of the Docker image of your new dogu
 * `dogu.json` --> important dogu configuration information
 * `startup.sh` --> commands executed at every start of the dogu

For additional resources of the new dogu, a `resources` folder can be created.
#### 2. Fill those files with content
 * Dockerfile
 * dogu.json
 * startup.sh

#### 3. Test your dogu
 * Start up ecosystem
 * Go to /vagrant/containers/'newDoguName'
 * Type `cesapp build 'newDoguName'`