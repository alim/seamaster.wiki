Welcome to the Seamaster project. It is a container centric CI/CD system based on Docker. The content contained within this wiki is geared toward contributors to this project. We will setup a project page on Github pages, when we get closer a functional release. 

# Project Management

We will manage the project using an Agile approach and a scrum board using Github issues and [Zenhub](https://www.zenhub.com). Members of the core development team will story cards into the current sprint before working on them and assign them selves the work. 

# Design Approach

We use a lightweight highlevel class diagramming approach using UML to represent the web resources that need to be implemented in the system. Additional diagrams will be used only as needed. The idea is "just enough" design to communicate the idea.

# Development Tools

The our development platform will consist of:

* Ruby on Rails for the primary CI/CD system
* MongoDB for CI/CD system database, since we will be storing primarily text data.
* UI Library will be Polymer
* Docker and Docker swarm for the build and deployment tools
* Docker Hub or Docker Trusted Registry as the image repository 
* Code Climate will be used for checking code quality. Our project is [here]( https://codeclimate.com/github/alim/seamaster)

