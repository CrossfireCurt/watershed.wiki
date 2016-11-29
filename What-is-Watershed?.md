![Watershed Flowchart](https://github.com/commercehub-oss/watershed/raw/wiki_media/Watershed.png)

###Watershed is a system of tools designed to:
  1. Launch an EMR Cluster with Apache Drill and Pump
  2. Configure Apache Drill and Hive to recognize S3 Buckets and Kinesis Streams
  3. Expose an HTTP REST service which allows someone to query against Drill
  4. Run SQL Query Results back into a Kinesis Stream

##Watershed CLI Tool
Python3 terminal based tool for EMR Deployment, Configuration of Drill and Pump, Forwarding of Ports, and EMR Termination 

####Watershed Technologies
* Python3
* Boto3
* sshtunnel
* requests
* nose (for testing)

##Pump
Dropwizard REST service designed to query against Drill using JDBC, transform resultant records, and re-emit them to kinesis streams.

####Pump Technologies
* Java 7
* Gradle 2.6
* Groovy 2.4
* Google Guice
* RxJava(JDBC)
* SLF4J
* Java AWS SDK
* Dropwizard 
* Spock (for testing)

##Pump Emission Workflow

When submitting a query to pump, the following workflow occurs:
![Workflow](https://raw.githubusercontent.com/commercehub-oss/watershed/wiki_media/WatershedQueryWorkflow.png)

This is the basis for the EMR Ecosystem watershed deploys and configures.