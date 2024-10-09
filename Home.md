# Welcome to the fastapi-ml-wrapper kit

## Before you start.
This project is a [FastAPI](https://fastapi.tiangolo.com/) web wrapper designed to create a generic web service API for machine learning models.  

You should have a basic understanding of the following:  
**How to program in Python**. The repo makes heavy use of:  
- classes,
- types,
- common machine learning libraries
- [FastAPI](https://fastapi.tiangolo.com/)
- [Pydantic](https://docs.pydantic.dev/).  
**How to use GIT**. Clone, branch, commit and PR workflows.  
**Docker**. If you want to run the app in a container locally or deploy to a container host.  
  
The repo also contains classes and query builders for interfacing with the awesome [Cube](https://cube.dev 
) open source aggregation server. Full details are available on their site and they have a Docker image which will get you up and running quickly if you want to make use of this interface.  

## This documentation is split into four main parts:
1. [Tutorial](https://github.com/similie/fastapi-ml-wrapper/wiki/1.-Tutorial). Quick start to get this repo producing predictions in your dev environment 
2. [FYI](https://github.com/similie/fastapi-ml-wrapper/wiki/2.-FYI.-How-the-project-is-put-together). A quick explanation of the moving parts of the project.
3. [DIY](https://github.com/similie/fastapi-ml-wrapper/wiki/3.-DIY.-How-to-add-your-own-code). How to add your own machine learning (ML) model 
4. API - Interactive API documentation is published in a running developer environment, normally [http://127.0.0.1:5002/docs](http://127.0.0.1:5002/docs). See the quick start guide in the [tutorial](https://github.com/similie/fastapi-ml-wrapper/wiki/1.-Tutorial).  

## Contributing to the core project

All contributions are welcome, please start by reading the [contributing guidelines](https://github.com/similie/fastapi-ml-wrapper/blob/main/.github/CONTRIBUTING.md), [code of conduct](https://github.com/similie/fastapi-ml-wrapper/blob/main/.github/code_of_conduct.md) and [style guide](https://github.com/similie/fastapi-ml-wrapper/blob/main/.github/STYLEGUIDE.md). If there is something that you think would benefit the project that doesn't already have an open issue, please open one first and create a PR against it. If you think the project would benefit from an updated code of conduct, style guide or contributing guidelines, these suggestions would also be gratefully received. 
The project can only get better when more experience is added.
  

## Prior work
The rainfall prediction models added as example ML/AI models are an evolution of the work in our open source repo [Tabula Rasa](https://github.com/similie/Tabula-Rasa) which is now deprecated in favour of this version. 