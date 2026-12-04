# CICD1_MicroServicesDeployment

## Reflection

* Why does the workflow run Maven before building the Docker image?

Maven runs to build & test the jars before building an image. The jars are needed to build the image.
  
* Why can the deployment repository run the application without source code?

Takes packages from the repositories that already contain everything needed to create the containers, no need to take source code from anywhere
  
* Why does Order use catalog rather than localhost?

This is a port exposed in the container that is then connected to another container, so the order connects to catalog, which is translated to 8082 in the other container.
  
