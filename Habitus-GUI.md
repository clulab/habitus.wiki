## Introduction

There are multiple Habitus (or more accurately, [Heuristics](https://github.com/clulab/heuristics)) applications with graphical user interfaces under development.  Some versions and configurations are suitable for end users, especially those willing to be alpha and beta testers.  This document describes how to install one such application, the one which looks like this:

![image](https://github.com/user-attachments/assets/c69aee9b-c439-4f59-a2bb-93191fc95d30)

## Installation

In the end, you will need to have downloaded the application and have a particular version of Java installed and various API keys configured for external services.  The application and templates for the configuration files are available for download from the project's Box account.  Links to pages where API keys can be obtained are included below.  Not all keys are required if the corresponding functionality is not exercised.  Java is a straightforward download and can be configured so as not to interfere with existing installations on your computer.

### Download the Application

There is a file [habitus.zip]() available at Box.  Download the file and unzip it into a preferably empty directory/folder of your choosing.  You should have the files

* habitus.jar
* chatgpt-credentials.properties
* elasticsearch-credentials.properties
* mapsjsapi-credentials.properties

### Configure the Services

Each of the properties files corresponds to an external service that provides the application with functionality that isn't build in.  To access the services, one needs an API key.  In each case, the key should replace the placeholder in the files: `apikey = placeholder`.  This can be achieved with a simple text editor.

* elasticsearch-credentials.properties - The application accesses data that is stored in an Elasticsearch database.  The data is not intended for the general public and requires an API key for access.  Please contact the UA Habitus team for an Elasticsearch account and a key that will provide read access so that the application can get to the data.  An internal server is used and there is no cost to users.

* chatgpt-credentials.properties - To use the chat tab in the application, one must have an API key.  These are obtained from OpenAI and can involve costs.  The software is using the `gpt-4` model.

* mapsjsapi-credentials.properties - Google provides mapping for the project.  An account comes with a fairly large allotment of free queries (link to page and screen shot of configuration)




### Install Java


## Execution



