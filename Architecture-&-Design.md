This document is our evolving architecture and design notes for the Seamaster project. 

# Usecases

The simple high-level uses-cases are shown in the diagram below. We focus a very simple set to support an easy to use and configure CI/CD (Continuous Integration/Continuous Deployment) pipeline.

![Usecase Diagram](https://github.com/alim/seamaster/blob/design/design/usecases.png)

# Architecture

The architecture relies on a single container holding our Seamaster application and a couple of Docker tools. We use the Docker client and Docker-compose tools to communicate with a Docker host or Swarm cluster. These tools are used to build and run Docker containers that represent the different CI/CD pipeline stages. The pipeline containers handle all the environment dependencies and tools for each stage. After execution the containers are removed.

![Architecture](https://github.com/alim/seamaster/blob/design/design/architecture.png)
