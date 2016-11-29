##Features
Without using any costly database, this solution complements
[Amazon Kinesis Streams](http://aws.amazon.com/kinesis/) with the following capabilities:
* Making both current and archived records accessible to SQL-based exploration and analysis.
* Replay of archived records:
  * which supports key-value compaction so only the last record for a key is replayed.
  * which supports bounded replay (one needn’t replay the full archive).
  * which supports filtered replay (only replay records matching some criteria).
  * which supports annotating records as they are replayed in order to alter
consumer behavior, such as to force overwrite.
  * which, with consumer cooperation, provides some definition of eventual
consistency with respect to records that arrive on a stream concurrently with a
replay operation, without requiring this solution to mediate the flow of the stream.

## Project Status
* In active development for use at CommerceHub and elsewhere. Contributions welcome.
* Capable of using SQL to search a stream archive and a live stream.
* Message replay capability is complete via [Pump](How-to-use-Watershed#using-pump-client)
* Refer to the [Issues list](https://github.com/commercehub-oss/watershed/issues) for more details.

## Assumptions and Applicability Constraints
* This is mostly an integration project, light on actual software.
* This will probably be more of an ephemeral tool than a service, but the
archival portion will have to run at least once every 24 hours (the Kinesis
record expiration time) in order to not miss any records.
* The initial implementation might only support full functionality with JSON records, but further
contributions should be able to remove that as a requirement. Avro and Parquet formats are of future interest.
* Data and cluster security is currently left to the user. Users will have varied needs for security around data, networks, authentication, authorization. The goal is to enable users to apply that security out-of-band or via flexible configuration hooks, so the project needn't support every possible combination. Approriate use of restricted IAM Users and Roles is encouraged, as is the use of truly private SSH keys.

## Technical Goals
* Configure [Amazon Kinesis Firehose](https://aws.amazon.com/kinesis/firehose/) or an equivalent process to archive
blocks of Amazon Kinesis records to [Amazon S3](http://aws.amazon.com/s3/).
* Launch an [Amazon EMR](http://aws.amazon.com/elasticmapreduce/) cluster
including the Hive application.
* Deploy [Apache Drill](http://drill.apache.org/) to the cluster.
* Configure Apache Drill to read archived records from Amazon S3.
* Configure [Amazon EMR Hive](http://docs.aws.amazon.com/ElasticMapReduce/latest/DeveloperGuide/emr-hive.html)
to expose an Amazon Kinesis stream as an externally-stored table.
* Configure the Amazon EMR Hive
[Metastore](https://drill.apache.org/docs/hive-storage-plugin/) for consumption
by Apache Drill.
* To the greatest extent possible without storing another copy of the data,
provide a unified and de-duplicated SQL view spanning current and archived Amazon Kinesis records.
* Provide a basic UI or API to initiate search and replay operations, and monitor progress.
 