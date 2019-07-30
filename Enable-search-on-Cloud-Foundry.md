### Goal

Enable the use of search functionality when running the Sagan app on Cloud Foundry.

### Background

Out of the box, an attempt to run searches on Cloud Foundry will fail, resulting in a 500 error. This is because the connection to the Elasticsearch server (which defaults to localhost:9200) is being refused.

### Prerequisites

1. [[Run the site on Cloud Foundry]]

### Steps

> _**Note:** These steps use Cloud Foundry to run Elastic Search as an app. It isn't a great idea tio do that in production unles you have some more control over the persistent storage for the app._

#### Add a service

Run Elastic Search as an app:

    $ cf push elastic --random-route --docker-image quay.io/trackmaven/elasticsearch:1.7

Pick out the route assigned from the console or by running:

	$ cf routes

You can verify that it is working by curling the route from the command line (you should get back JSON and a 200 OK). Now recreate the index using the script in `util` directory (same as when you [[enable search locally]]) using that route. E.g:

    $ cd util
	$ ./recreate-elasticsearch-index.sh https://elastic-random-route.cfapps.io sagan

Create a user provided service called "sagan-search" pointing to the same route and bind it to the app. E.g:

    $ cf cups sagan-search -p '{"connection": {"uri": "https://elastic-random-route.cfapps.io"}}'
    $ cf bind-service $APP_NAME sagan-search

#### Restart the app to pick up new properties

    $ cf restart $APP_NAME

#### Verify

The search page should show errors anymore, but results may be empty because nothing has been indexed so far!
Creating blog posts is a good way to get content indexed easily.

### Next steps

 - [[Run the search indexer on Cloud Foundry]]
