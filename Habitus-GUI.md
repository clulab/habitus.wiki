## Introduction

There are multiple Habitus (or more accurately, [Heuristics](https://github.com/clulab/heuristics)) applications with graphical user interfaces (GUIs) under development.  Some versions and configurations are suitable for end users, especially those willing to be alpha and beta testers.  This document describes how to install one such application, the one which looks like this:

![image](https://github.com/user-attachments/assets/c69aee9b-c439-4f59-a2bb-93191fc95d30)

## Installation

In the end, you will need to have downloaded the application and have a particular version of Java installed and various API keys configured for external services.  The application and templates for the configuration files are available for download from the project's Box account.  Links to pages where API keys can be obtained are included below.  Not all keys are required if the corresponding functionality is not exercised.  Java is a straightforward download and can be configured so as not to interfere with existing installations on your computer.

### Download the Application

There is a file [habitus.zip](https://arizona.box.com/s/wvkkh31f2bygubymxcyx3f1tq926gin0) available at Box.  Download the file and unzip it into a preferably empty directory/folder of your choosing.  You should have the files

* habitus.jar
* chatgpt-credentials.properties
* elasticsearch-credentials.properties
* mapsjsapi-credentials.properties

### Configure the Services

Each of the properties files corresponds to an external service that provides the application with functionality that isn't build in.  To access the services, one needs an API key similar to a password but assigned by the computer.  In each case, the key should replace the placeholder in the files where it says `apikey = placeholder`.  This can be achieved with a simple text editor.

* elasticsearch-credentials.properties - The application accesses data that is stored in an Elasticsearch database.  The data is not intended for the general public and requires an API key for access.  Please contact the UA Habitus team for an Elasticsearch account and a key that will provide read access so that the application can get to the data.  An CLU Lab server is used and there is no cost to users.  When the application starts, it immediately collects some summary information for display in the database tab, so if you see information like that below, your key is working.

    ![image](https://github.com/user-attachments/assets/266dbaeb-4d49-4265-9517-704b9121a42e)

    If there is a problem, you will likely see a stack trace in the console window with `Caused by: org.elasticsearch.client.ResponseException: method [GET], host [https://elasticsearch.habitus.clulab.org:443], URI [/habitus/_search?pretty=true], status line [HTTP/1.1 401 Unauthorized]`.

* chatgpt-credentials.properties - To use the chat tab in the application, one must have an API key.  These are obtained from [OpenAI](https://platform.openai.com/account/api-keys) and can involve costs.  The software is using the `gpt-4` model.  If your key is incorrect, you will probably see a stack trace in the console window that includes the text `Caused by: com.theokanning.openai.OpenAiHttpException: Incorrect API key provided: placeholder. You can find your API key at https://platform.openai.com/account/api-keys.` but otherwise you will see a response from ChatGPT to a valid request in the grid tab:
    
    ![image](https://github.com/user-attachments/assets/8698a3af-f4bd-4939-885d-df2fcdac1da7)

* mapsjsapi-credentials.properties - Google provides mapping for the project.  An account comes with a fairly large allotment of free queries.  The key needed is for the `Maps JavaScript API` and [instructions](https://developers.google.com/maps/documentation/javascript/get-api-key) for it are fairly comprehensive and comprehensible.  With a valid key, so should be able to see maps like this,

    ![image](https://github.com/user-attachments/assets/6116cbf1-1780-4a58-b2e3-744bb16ec85b)

but without one, you will see a "map" that looks more like this:

    ![image](https://github.com/user-attachments/assets/27692ee8-806c-41b9-bdb1-421516cf53ed)

### Install Java


## Execution



