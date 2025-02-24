## Introduction

There are multiple Habitus (or more accurately, [Heuristics](https://github.com/clulab/heuristics)) applications with graphical user interfaces (GUIs) under development.  Some versions and configurations are suitable for end users, especially those willing to be alpha and beta testers.  This document describes how to install one such application, the one which looks like this:

![image](https://github.com/user-attachments/assets/c69aee9b-c439-4f59-a2bb-93191fc95d30)

## Options

A growing number of options are available, so keep them in mind while reading further:

* [habitus-win.zip](https://arizona.box.com/s/b496zhugygn37xzj6yq25hhzxktb5n8b), specifically for Windows
* [habitus-java.zip](https://arizona.box.com/s/h97mqdu5rsn9zxa7da1hn7mitnj8df4y), the bring your own Java option

Each can be configured to access data either on the local machine or on a server.  The default is to use localhost.


## Installation

In the end, you will need to have downloaded the application and have a particular version of Java installed and various API keys configured for external services.  The application and templates for the configuration files are available for download from the project's Box account.  Links to pages where API keys can be obtained are included below.  Not all keys are required if the corresponding functionality is not exercised.  Java is a straightforward download and can be configured so as not to interfere with existing installations on your computer.

### Download the Application

There are two different zip files available at Box.  The first listed is specific to Windows and is almost the same as the second except that it has combined the jar file of the second with a [Liberica](https://bell-sw.com/pages/downloads/#jdk-11-lts) Java distribution into an executable file built with [launch4j](https://launch4j.sourceforge.net/).  One should be able to double click on the extracted executable and not need to download Java for it.  The second zip file does not include Java and the application is usually started with a simple command from the terminal window.  Download the appropriate file and unzip it into a preferably empty directory/folder of your choosing.  You should have the files

* [habitus-win.zip](https://arizona.box.com/s/b496zhugygn37xzj6yq25hhzxktb5n8b)
  * habitus.exe
  * chatgpt-credentials.properties
  * elasticsearch-viewer-credentials.properties
  * mapsjsapi-credentials.properties
* [habitus-java.zip](https://arizona.box.com/s/h97mqdu5rsn9zxa7da1hn7mitnj8df4y)
  * habitus.jar
  * chatgpt-credentials.properties
  * elasticsearch-viewer-credentials.properties
  * mapsjsapi-credentials.properties


### Configure the Services

Each of the properties files corresponds to an external service that provides the application with functionality that isn't built in.  To access the services, one needs an API key similar to a password but assigned by the computer.  In each case, the key should replace the placeholder in the files where it says `apikey = placeholder`.  This can be achieved with a simple text editor.

* elasticsearch-viewer-credentials.properties - This is the most important of the three.  The application accesses (in this case to view) data that is stored in an Elasticsearch database.  (A similar elasticsearch-editor-credentials.properties file is used for editors of the data.)  The data is not intended for the general public and requires an API key for access.  If you are running a database locally, then this key should have been produced during the [configuration of the database](https://github.com/clulab/habitus/wiki/Habitus-Backend-%E2%80%90-Elasticsearch#configuration).  If you want to access data that was collected as part of the Habitus program, please contact the UA Habitus team for an Elasticsearch account and a key that will provide read access.  A CLU Lab server is used and there is no cost to users.

Several environment variables can be set to control which database server is accessed.  The variables are
* ELASTICSEARCH_PROTOCOL - defaults to http, but use https for Habitus data.
* ELASTICSEARCH_HOST - defaults to localhost, but use elasticsearch.habitus.clulab.org for our server data.
* ELASTICSEARCH_PORT - defaults to 9200, but use 443 to match the https if appropriate.

There is also an NLP (Natural Language Processing) server that may be running either locally or remotely.  It requirea configuration with environment variables if the defaults are not appropriate:
* NLP_PROTOCOL - defaults to http, but use https for access to the clulab server.
* NLP_HOST - defaults to localhost, but use nlp.habitus.clulab.org for our server.
* NLP_PORT - defaults to 9201, but use 443 to match the https if appropriate.

When the application starts, it immediately collects some summary information for display in the database tab, so if you see information like that below, your key is working.

    ![image](https://github.com/user-attachments/assets/266dbaeb-4d49-4265-9517-704b9121a42e)

    If there is a problem, you will likely see a stack trace in the console window with `Caused by: org.elasticsearch.client.ResponseException: method [GET], host [https://elasticsearch.habitus.clulab.org:443], URI [/habitus/_search?pretty=true], status line [HTTP/1.1 401 Unauthorized]`.

* chatgpt-credentials.properties - To use the chat tab in the application, one must have an API key.  These are obtained from [OpenAI](https://platform.openai.com/account/api-keys) and can involve costs.  The software is using the `gpt-4` model.  If your key is incorrect, you will probably see a stack trace in the console window that includes the text `Caused by: com.theokanning.openai.OpenAiHttpException: Incorrect API key provided: placeholder. You can find your API key at https://platform.openai.com/account/api-keys.` but otherwise you will see a response from ChatGPT to a valid request in the grid tab:
    
    ![image](https://github.com/user-attachments/assets/8698a3af-f4bd-4939-885d-df2fcdac1da7)

* mapsjsapi-credentials.properties - Google provides mapping for the project.  An account comes with a fairly large allotment of free queries.  The key needed is for the `Maps JavaScript API` and [instructions](https://developers.google.com/maps/documentation/javascript/get-api-key) for it are fairly comprehensive and comprehensible.  With a valid key, you should be able to see maps like this,

    ![image](https://github.com/user-attachments/assets/6116cbf1-1780-4a58-b2e3-744bb16ec85b)

    but without one, you will see a "map" that looks more like this:

    ![image](https://github.com/user-attachments/assets/a13bd065-c3af-4284-b811-ea866d864929)

### Install Java

The client software currently requires Java 11 or possibly higher with [JavaFx](https://openjfx.io/) included.  If you downloaded the Windows version of this software, you should be good already.  Otherwise, the required version of Java is likely not the version of Java that you have installed.  It is recommended that you download a copy of the [Liberica](https://bell-sw.com/pages/downloads/#jdk-11-lts) Java Runtime Engine (JRE, although the JDK will work as well) package for your platform (Windows, Mac, or Linux).  Pick the "Full JRE" (or "Full JDK") for the right operating system and hardware architecture and prefer the `TAR.GZ` or `ZIP` distribution over anything with an installer, because it will be unzipped into a directory and used "as is" without other complications.

![image](https://github.com/user-attachments/assets/b532af35-e2dd-4c98-a1d3-9fb77e76afbd)

Download it to your habitus directory next to `habitus.jar`or move it there and unzip or un-tar.gz it.  After the Java download file is removed and some containing directories removed, you might be left with these entries in the filesystem:

* habitus.jar
* chatgpt-credentials.properties
* elasticsearch-viewer-credentials.properties
* mapsjsapi-credentials.properties
* jre-11.0.25-full

Make special note of the last one.  Given the name, you would expect to find Java at `jre-11.0.25-full/bin/java`.

## Execution

With the Windows version, just double click, but otherwise to start the habitus program, assuming the directory structure above, type the command

`jre-11.0.25-full/bin/java -jar habitus.jar`

There is a chance that you need to use backslashes instead of forward (depending on command interpreter) or to start the command with "./" or in extreme cases to modify the `PATH` environment variable so that the current directory is used before others.  However, the command should be close to as simple as this one.  Since Java was downloaded from the internet, the operating system, especially MacOS, may warn you with security concerns.  Assuming that is a false alarm (e.g., after running a virus check), one way to get around it is to double click on `jre-11.0.25-full/bin/java` and there OK the program before trying again from the command line.

You should then see some diagnostic output in the console window, but hopefully also a GUI on relative short order.  Be sure to visit tabs that confirm your API keys soon after installation.

```
From properties:
  JavaFX Version: [failed]
  JavaFX Runtime Version: [failed]
From VersionInfo:
  JavaFX Version: 11.0.25+1
  JavaFX Runtime Version: 11.0.25+1+b01

GET /habitus/_search {pretty=true}
{
  "size" : 0,
  "aggs" : {
    "datasets" : {
      "terms" : {
        "size" : 65536,
        "field" : "dataset",
        "order" : {
          "_key" : "asc"
```