## Introduction

The NLP server component that sits on the backend supports the frontend GUI by providing a "namer" for grid clusters and a calculator of embedding vectors that is used in constructing chat requests.  It includes a REST server to handshake requests and forwards them to sentence transformers to perform the calculations.  The software and language models involved have been packaged into a docker image to ease installation.

## Installation

As with the other software, it is expected that Docker is pre-installed.  Copy the code below into a file `docker-compose.yml` and start it from the command line with `docker compose up`.

```
services:
  backend-nlp:
    image: habitus_backend_nlp:latest
    container_name: habitus_backend_nlp_container
    # tty: true
    # stdin_open: true
    # entrypoint: /bin/bash
    # user: root
    ports:
      - 9201:9201
    environment:
      - _JAVA_OPTIONS=-Xmx1g
      - NLP_PORT=9201
      - NLP_HOST=0.0.0.0
```