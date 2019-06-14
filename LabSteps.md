## Lab Steps:
**Prepared from lab qwiklabs: Hello Cloud Run**
#### Start GCP and open CloudShell:
    - Optional: List the active account: gcloud auth list
    - Optional: Show the currently used ProjectID: gcloud config list project
    - Optional: Set the default compute zone: gcloud config set compute/zone us-central1-f

#### Enable the Cloud Run API by running the command:
```
gcloud services enable run.googleapis.com
```
Alternatively this can also be done by going to 
Navigation Menu > APIs and Services > Enable > Search for Cloud Run > Enable it

#### Build an Express based NodeJS app.

- Create a directory for this app and switch to that directory
```
mkdir helloworld-nodejs

cd hello-world-nodejs
```

- Create a package.json file (using editor of your choice - here: nano)
```
nano package.json
```
- Copy the following content and paste it to the editor. Hit Ctrl X when done and press Y to accept changes to file.
```
{
  "name": "cloudrun-helloworld",
  "version": "1.0.0",
  "description": "Simple hello world sample in Node",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "author": "",
  "license": "Apache-2.0",
  "dependencies": {
    "express": "^4.16.4"
  }
}
```

- Create an index.js file (using editor of your choice, here: nano)
```
nano index.js
```

- Copy the following content and paste it into the editor. Hit CTRL X when done and press Y to accept changes.
```
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  console.log('Hello world received a request.');

  const target = process.env.TARGET || 'World';
  res.send(`Hello ${target}!`);
});

const port = process.env.PORT || 8080;
app.listen(port, () => {
  console.log('Hello world listening on port', port);
});
```
Note: This code creates a basic web server that listens on the port defined by the PORT environment variable.
The app is ready to be containerized and pushed to the container registry.

#### Containerize your App and Upload it to Container Registry:
- Create a file called Dockerfile in the same directory as the source files
(Use the editor of your choice, here: nano)
```
nano Dockerfile
```

- Copy the following content and paste it in the editor. Hit CTRL X when done
```
# Use the official Node.js 10 image.
# https://hub.docker.com/_/node
FROM node:10

# Create and change to the app directory.
WORKDIR /usr/src/app

# Copy application dependency manifests to the container image.
# A wildcard is used to ensure both package.json AND package-lock.json are copied.
# Copying this separately prevents re-running npm install on every code change.
COPY package*.json ./

# Install production dependencies.
RUN npm install --only=production

# Copy local code to the container image.
COPY . .

# Run the web service on container startup.
CMD [ "npm", "start" ]
```

- Get your project id, and copy it as an Environment variable for easy access
```
gcloud config get-value project
```
Note Copy the ProjectID from the output of above command and paste it in the below command
Or simply use the copied value wherever required (i.e. in the below step)
```
export MY_PROJECT_ID=<PROJECT_ID>
```

- Build your container image using Cloud Build by running the following command
(from the directory containing the Dockerfile)
```
gcloud builds submit --tag gcr.io/${MY_PROJECT_ID}/helloworld
```
Note:
Cloud Build is a service that executes your builds on GCP. It executes a series of build steps, where each build step is run in a Docker container, to produce your app container or other artifacts and push it to Cloud Registry all in one command.

    Once pushed to the registry you will see a success message containing the image name (gcr.io/MY_PROJECT_ID/helloworld). The image is stored in container registry and can be reused if desired.

- List all the container images associated with the current project by running:
```
gcloud container images list
```

- Run and Test the application locally from Cloud Shell (standard docker command)
```
docker run -d -p 8080:8080 gcr.io/${MY_PROJECT_ID}/helloworld
```

- Preview your application (shows helloworld in web browser page):

  In the Cloud Shell, click on Web Preview and select Preview on Port 8080 

NOTE: If the docker command cannot pull the remote container image then try running this:
```
gcloud auth configure-docker
```

#### Deploy your containerized application to Cloud Run:
```
gcloud beta run deploy --image gcr.io/MY_PROJECT_ID/helloworld
```
Note: When prompted:
- Select your region: us-central1 (enter the number corresponding to this region)
- Confirm the service name by pressing Enter
- respond y to allow unauthenticated invocations.
(that last step is important and can also be avoided by using the --allow-unauthenticated deploy option)

- On success, the command line displays the service URL:
Example:
```
Service [helloworld] revision [helloworld-00001] has been deployed
and is serving traffic at https://helloworld-wdl7fdwaaa-uc.a.run.app
```

**You can now visit your deployed container by opening the service URL in any browser window**

Notes:
    You have just deployed an application packaged in a container image to Cloud Run. Cloud Run automatically and horizontally scales your container image to handle the received requests, then scales down when demand decreases. In your own environment, you only pay for the CPU, memory, and networking consumed during request handling.

    For this lab you used the gcloud command-line. Cloud Run is also available via Cloud Console.

    From the Navigation menu, in the Compute section, click Cloud Run and you should see your helloworld service listed

#### Tear Down
**Optional, but a good practice!**

You can either decide to delete your GCP project to avoid incurring charges, which will stop billing for all the resources used within that project, or simply delete your helloworld image using this command:
```
gcloud container images delete gcr.io/[PROJECT-ID]/helloworld

```
To delete the Cloud Run service, use this command:
```
gcloud beta run services delete helloworld
```