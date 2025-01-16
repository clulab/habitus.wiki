## Introduction

Habitus data is expected to be stored "on the backend" in an [Elasticsearch](https://www.elastic.co/elasticsearch) database.  Both the [middleend](https://github.com/clulab/habitus/wiki/Habitus-Middleend-(editor)) (tools to edit the database) and the [frontend](https://github.com/clulab/habitus/wiki/Habitus-Frontend-(viewer-or-GUI)) (the GUI used to view the database) are presently configured to use Elasticsearch.  Although the database can be installed on a server, run with a Java command, and shared with others, these instructions explain how to install it on a desktop machine or laptop for more personal use.  Here we will avoid installing Java directly, but instead rely on [Docker](https://www.docker.com/) to run Elasticsearch.  Other components of Habitus ([NLP server](https://github.com/clulab/habitus/wiki/Habitus-Backend-%E2%80%90-NLP-server), [editor](https://github.com/clulab/habitus/wiki/Habitus-Middleend-(editor))) run better in Docker containers already, and after Docker is installed, installation of other components is greatly simplified.

## Installation

Although either [Docker Desktop](https://www.docker.com/products/docker-desktop/) or the [Docker Engine](https://docs.docker.com/engine/install/) can be used, the former is more common on personal machines and screenshots below will show it in use.  Users with previous Docker Engine experience should be able to perform the equivalent operations from the command line.  Make sure that `docker` is installed and available before continuing.  It may mean that Docker Desktop needs to be started up.  A command like `which docker` (Linux/Mac) or `get-command docker` (Windows PowerShell) should respond positively.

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

The next step is to create some local Elasticsearch accounts so that the Habitus software can use them to access the database.  At this point there is not even a password for the critical elastic account.  That will be arranged first.  Afterword, roles, users, and API keys will be configured for two two types of users: editors and viewers.  Editors are people adding new data to the database with the Habitus middleend components, and views are people using the frontend GUI to investigate the data.

The easiest way to set the elastic password is from a command line within the running container which can be accessed in Docker Desktop by clicking on the word "elasticsearch" next to the line that shows a Container ID as in the screenshot above with the Containers.  On that same line there is also menu icon which will bring up an "Open in terminal" option to click on and achieve the same effect.  The window should change so that there is an "Exec" tab.  In that tab enter the command `./bin/elasticsearch-reset-password -u elastic` and respond to the prompts.

![1-elastic](https://github.com/user-attachments/assets/0ef6a443-0beb-4fea-9b04-c8ab3f3ecf78)

Record the elastic password in a safe place; it will be reused to create two additional accounts for editor and viewer.  Each involves a role, user, and API key, so the set of three commands is repeated.  Both the passwords and the API keys should be recorded.  The latter are needed for configuration of other Habitus components.

For the `habitus_editor_role` enter the command below with your `<elastic_password>` from the step above and check for output `{"role":{"created":true}}`.

```
curl --location 'http://localhost:9200/_security/role/habitus_editor_role' \
--header 'Content-Type: application/json' \
--data '{
  "cluster": [ "all" ],
  "indices": [ {
    "names": [ "habitus" ],
    "privileges": [ "read",  "write", "create_index" ]
  } ]
}
' \
--user elastic:<elastic_password>
```

![2-editorrole](https://github.com/user-attachments/assets/2c147f91-d697-4f87-8a2f-162f859219b1)

For the `habitus_viewer_user` use the command below with the same `<elastic_password>` as above and an additional, new `<habitus_viewer_user_password>` for the new user and expect output `{"created":true}`.

```
curl --location 'http://localhost:9200/_security/user/habitus_editor_user' \
--header 'Content-Type: application/json' \
--data '{
  "password" : "<habitus_editor_user_password>",
  "roles" : [ "habitus_editor_role" ]
}
' \
--user elastic:<elastic_password>
```

![3-editoruser](https://github.com/user-attachments/assets/121e9a21-e7d3-4d0f-b59a-d761c614ce7e)

The editor finally needs an API key, which is produced by the command below after substitution of both the passwords.  In this case the output contains important information, the encoded value of the `habitus_editor_apikey`, which should be recorded: `{"id":"PiWZTZQBzilMZbltdMFq","name":"habitus_editor_apikey","api_key":"nD9zaN8FTOizxb7YfHjFjg","encoded":"UGlXWlRaUUJ6aWxNWmJsdGRNRnE6bkQ5emFOOEZUT2l6eGI3WWZIakZqZw=="}`

```
curl --location 'http://localhost:9200/_security/api_key/grant' \
--header 'Content-Type: application/json' \
--data '{
  "grant_type": "password",
  "username": "habitus_editor_user",
  "password": "<habitus_editor_user_password>",
  "api_key" : {
    "name": "habitus_editor_apikey"
  }
}
' \
--user elastic:<elastic_password>
```

![4-editorapikey](https://github.com/user-attachments/assets/92e4d731-e8bd-4732-82e0-8c65f3eea2a9)

The same three steps need to be performed for the viewer, with slightly different inputs.  Copy, paste, and enter the commands below with the passwords filled in appropriately and be sure to record the last API key.

```
curl --location 'http://localhost:9200/_security/role/habitus_viewer_role' \
--header 'Content-Type: application/json' \
--data '{
  "cluster": [ "all" ],
  "indices": [ {
    "names": [ "habitus" ],
    "privileges": [ "read" ]
  } ]
}
' \
--user elastic:<elastic_password>
```

```
curl --location 'http://localhost:9200/_security/user/habitus_viewer_user' \
--header 'Content-Type: application/json' \
--data '{
  "password" : "<habitus_viewer_user_password>",
  "roles" : [ "habitus_viewer_role" ]
}
' \
--user elastic:<elastic_password>
```

```
curl --location 'http://localhost:9200/_security/api_key/grant' \
--header 'Content-Type: application/json' \
--data '{
  "grant_type": "password",
  "username": "habitus_viewer_user",
  "password": "<habitus_viewer_user_password>",
  "api_key" : {
    "name": "habitus_viewer_apikey"
  }
}
' \
--user elastic:<elastic_password>
```

After this the container can be stopped or even deleted.  The configured values should be saved in the `elasticsearch_volume_for_habitus` and reused if the container is restarted.  When the container is running, you should be able to navigate to [http://localhost:9200/](http://localhost:9200/) and see output from the running Elasticsearch instance after authenticating with the elastic credentials
:
```json
{
    "name": "00fc73575575",
    "cluster_name": "docker-cluster",
    "cluster_uuid": "f7LuNPfwQlqDs2-GQfvdcA",
    "version": {
        "number": "8.17.0",
        "build_flavor": "default",
        "build_type": "docker",
        "build_hash": "2b6a7fed44faa321997703718f07ee0420804b41",
        "build_date": "2024-12-11T12:08:05.663969764Z",
        "build_snapshot": false,
        "lucene_version": "9.12.0",
        "minimum_wire_compatibility_version": "7.17.0",
        "minimum_index_compatibility_version": "7.0.0"
    },
    "tagline": "You Know, for Search"
}
```

