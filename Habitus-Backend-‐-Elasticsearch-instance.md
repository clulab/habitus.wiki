## Introduction

Habitus data is expected to be stored "on the backend" in an [Elasticsearch](https://www.elastic.co/elasticsearch) database.  Both the [middleend](https://github.com/clulab/habitus/wiki/Habitus-Middleend-(editor)) (tools to edit the database) and the [frontend](https://github.com/clulab/habitus/wiki/Habitus-Frontend-(viewer-or-GUI)) (the GUI used to view the database) are presently configured to use Elasticsearch.  Although the database can be installed on a server, run with a Java command, and shared with others, these instructions explain how to install it on a desktop machine or laptop for more personal use.  Here we will avoid installing Java directly, but instead rely on [Docker](https://www.docker.com/) to run Elasticsearch.  Other components of Habitus ([NLP server](https://github.com/clulab/habitus/wiki/Habitus-Backend-%E2%80%90-NLP-server), [editor](https://github.com/clulab/habitus/wiki/Habitus-Middleend-(editor))) run better in Docker containers already, and after Docker is installed, installation of other components is greatly simplified.

## Installation

Although either [Docker Desktop](https://www.docker.com/products/docker-desktop/) or the [Docker Engine](https://docs.docker.com/engine/install/) can be used, the former is more common on personal machines and screenshots below will show it in use.  Users with previous docker engine experience should be able to perform the equivalent operations from the command line.  Make sure that docker is installed and available before continuing.  It may mean that Docker Desktop needs to be started up.  A command like `which docker` (Linux/Mac) or `get-command docker` (Windows PowerShell) should respond positively.

Below is a docker compose file that can be used to run Elasticsearch in a way that is compatible with Habitus.  Port 9200 is being used and containers and volumes are given names that should make their association with Habitus obvious.  Create a file called `docker-compose.yml` with this text as content, and on the command line in the same directory run `docker compose up`.

```
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.17.0
    container_name: elasticsearch_container_for_habitus
    volumes:
      - elasticsearch_volume_for_habitus:/usr/share/elasticsearch/data
    ports:
      - 127.0.0.1:9200:9200
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=true
      - xpack.security.http.ssl.enabled=false

volumes:
  elasticsearch_volume_for_habitus:

```

After a wait for the initial download, you will hopefully observe output without blatant errors.  Furthermore, in the Docker Desktop window, the image, container, and volume should be apparent:

![image](https://github.com/user-attachments/assets/f9b4cd29-89a7-4ac1-bae5-016757327b35)

![image](https://github.com/user-attachments/assets/ba0b86ce-4ee3-43a6-a145-7b65ad490efc)

![image](https://github.com/user-attachments/assets/9869808b-beb5-4dd6-bae5-451eef060ac5)


## Configuration

