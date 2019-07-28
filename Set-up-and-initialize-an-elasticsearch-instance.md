### Goal

Install and configure an ElasticSearch instance that will be used by sagan-site. The app uses a really old version of ElasticSearch so we have to take care to get the old binaries. The easiest way to do that is using Docker.

### Prerequisites

 - [Docker](https://docs.docker.com/install/) and [Docker Compose](https://docs.docker.com/compose/)

### Steps

### Create a Docker Compose Configuration

Here is an example `docker-compose.yml`:

    elasticsearch:
      image: quay.io/trackmaven/elasticsearch:1.7
      ports:
       - "9200:9200"
        - "9300:9300"

Notice the old, old version label (`1.7`). These old binaries are no longer supported by Elastic, but are still available in Dockerhub.

#### Run ElasticSearch

    $ docker-compose up

Check that the instance is running:

    $ curl http://localhost:9200
      {
        "ok" : true,
        "status" : 200,
        "name" : "High-Tech",
        "version" : {
          "number" : "0.90.12",
          "build_hash" : "26feed79983063ae83bfa11bd4ce214b1f45c884",
          "build_timestamp" : "2014-02-25T15:38:23Z",
          "build_snapshot" : false,
          "lucene_version" : "4.6"
        },
      "tagline" : "You Know, for Search"
     }

If the head plugin is installed, its UI is available here: <http://localhost:9200/_plugin/head/> 

#### Set up this ElasticSearch instance for Sagan

Now that the instance is running, go to your Sagan workspace and set up the Sagan index, types and mappings.

    $ cd $SAGAN_HOME/util/
    $ ./recreate-elasticsearch-index.sh

      usage: ./recreate-elasticsearch-index.sh ENDPOINT INDEX

      where ENDPOINT is the path to the endpoint (when installed locally, http://localhost:9200)
        and INDEX is the name of the endpoint, e.g. 'sagan'
    $ ./recreate-elasticsearch-index.sh http://localhost:9200 sagan

Remember that you'll have to use both arguments as JVM env variables `ELASTICSEARCH_ENDPOINT` and `ELASTICSEARCH_INDEX` when [[running Sagan locally|Enable-search-locally#run-the-site-locally-with-elasticsearch-properties]].
