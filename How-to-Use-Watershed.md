Table of Contents
--
* [Configuration File](#configuration-file)
* [Watershed CLI Information](#using-the-watershed-cli-tool)
* [Pump Client](#using-pump-client)

--
###Configuration File
Located in `watershed/conf` is the default configuration file `defaults.json` which looks like this:
```json
{
  "AWS": {
    "CloudWatch":{
      "alarmOnIdle": true,
      "alarmAfter": 120,
      "alarmActions": ["arn:aws:sns:us-east-1:<ACCOUNT>:<SNS_TOPIC>"]
    },
    "S3": {
      "accessKey": "accessKey",
      "secretKey": "secretKey",
      "resourcesBucket": "watershed",
      "resourcesPrefix": "resources"
    },
    "EMR": {
      "clusterName": "watershed",
      "roles": {
        "service": "EMR_DefaultRole",
        "ec2": "EMR_EC2_DefaultRole"
      },
      "ec2KeyName": null,
      "ec2SubnetId": null,
      "additionalMasterSecurityGroups": [],
      "amiVersion": "3.8.0",
      "instanceGroups": [
        {
          "Name": "EMR Master",
          "InstanceRole": "MASTER",
          "InstanceCount": 1,
          "InstanceType": "m3.xlarge"
        },
        {
          "Name": "EMR Core",
          "InstanceRole": "CORE",
          "InstanceCount": 1,
          "InstanceType": "m3.xlarge"
        },
        {
          "Name": "EMR Task",
          "InstanceRole": "TASK",
          "InstanceCount": 1,
          "InstanceType": "m3.xlarge"
        }
      ],
      "tags": [
        {
          "Key": "Name",
          "Value": "watershed"
        }
      ]
    },
    "profile": "default",
    "streams": [
      {
        "table": "app_event",
        "stream": "app_event_stream"
      }
    ],
    "archives": [
      {
        "dfsUrl": "s3://AccessKey:SecretKey@watershed",
        "path": "/stream-archives",
        "name": "app_event"
      }
    ]
  }
}
```
Important sections are as follows:
* `S3`
  * This is where configuration data, scripts, and pump are sent to before being uploaded to the EMR Cluster. Please fill out bucket and access key information 
  * THIS IS NOT THE ARCHIVE LOCATION
* `EMR`
  * This is all configuration data pertaining to the EMR Deployment
  * Important things to modify:
    * `roles` (Make sure the roles defined have access to the archive S3 buckets and the kinesis streams)
    * `ec2KeyName` (EC2 Keypair made in AWS for accessing SSH. Necessary to forward ports later on)
    * `ec2SubnetId` and `additionalMasterSecurityGroups` (Networking configuration which allows you to connect to the cluster)
* `profile`
  * The Access/Secret Keypair you use to access S3 and EMR within your `.aws/credentials` file
* `streams`
  * This is a list of kinesis streams you want to be available to you for querying
    * `table` is the name in Hive the stream will be associated with
    * `stream` is the kinesis stream name
* `archives`
  * This is a list of buckets and paths where archives are located
    * `dfsUrl` is the S3 url to the archive bucket
    * `path` is the path to the archive data within the bucket
    * `name` is utilized by Drill for naming and identification in queries

Once you have a fully customized `config.json`, you're ready to launch a cluster

###Using the Watershed CLI Tool
To create, access, modify, and terminate EMR clusters for watershed, use the python3 watershed tool

```bash
python3 watershed COMMAND [ARGUMENTS ...]
```
####Commands
* [all](#all)
* [upload-resources](#upload-resources)
* [launch-cluster](#launch-cluster)
* [wait-for-cluster](#wait-for-cluster)
* [configure-streams](#configure-streams)
* [forward-local-ports](#forward-local-ports)
* [terminate-clusters](#terminate-clusters)

--
#####all
Launch a cluster, configure streams, forwards ports and (optionally) terminate the cluster

Shortcut alias: NONE

|Argument | Purpose |
|---------|---------|
|-c/--config-file|Location of config.json|
|-k/--private-key|Private key (.pem) file to use to SSH tunnel|
|-l/--logging|Enable logging. Logs will be outputted to resources folder in S3|
|-t/--terminate-at-end|Terminate after forwarding of ports is interrupted|
#####upload-resources
Upload resources for a cluster

Shortcut alias: `u`

|Argument | Purpose |
|---------|---------|
|-c/--config-file|Location of config.json|
|-f/--force-upload|Upload all files no matter what|
#####launch-cluster
Launch a cluster

Shortcut alias: `l`

|Argument | Purpose |
|---------|---------|
|-c/--config-file|Location of config.json|
|-w/--wait-until-ready|Wait until cluster launches (takes five minutes or more)|
|-l/--logging|Enable logging. Logs will be outputted to resources folder in S3|
#####wait-for-cluster
Wait for a cluster to start

Shortcut alias: `w`

|Argument | Purpose |
|---------|---------|
|-i/--cluster-id|Job ID to wait to start|
|-p/--profile|AWS Credentials profile to use to poll cluster|

#####configure-streams
Configure Streams and Stream archives to be query-able by Drill

Shortcut alias: `c`

|Argument | Purpose |
|---------|---------|
|-c/--config-file|Location of config.json|
|-i/--cluster-id|Job ID to configure|
|-w/--wait-until-ready|Wait until cluster launches (takes five minutes or more)|
#####forward-local-ports
Forward the local ports for application access

Shortcut alias: `f`

|Argument | Purpose |
|---------|---------|
|-i/--cluster-id|Job ID to forward ports for|
|-k/--private-key|Private key (.pem) file to use to SSH tunnel|
|-p/--profile|AWS Credentials profile to use to check cluster domain name information|
#####terminate-clusters
Terminate EMR Clusters

Shortcut alias: `t`

|Argument | Purpose |
|---------|---------|
|-i/--cluster-id|Job ID(s) to terminate|
|-p/--profile|AWS Credentials profile to use to terminate clusters|

###Using Pump Client
To preview queries, submit pump jobs, and get job information, use Pump Client.

```bash
python3 pump_client COMMAND [ARGUMENTS ...]
```
####Commands
* [preview-job](#preview-job)
* [create-job](#create-job)
* [get-job](#get-job)
* [get-all-jobs](#get-all-jobs)

#####preview-job
Preview a query

|Argument | Purpose |
|---------|---------|
|-q/--query|SQL query string|
|-n/--num-records|Number of records to return to client|
#####create-job
Create a pump job complete with query and stream information

|Argument | Purpose |
|---------|---------|
|-q/--query|SQL query string|
|-s/--stream|Name of Kinesis stream to write records to|
|-p/--show-progress|Poll pump for job progress|
|-r/--replay|Add replay flag to records|
|-o/--overwrite|Add overwrite flag to records|
#####get-job
Get a pump job's information

|Argument | Purpose |
|---------|---------|
|-id/--job-id|Job ID of pump job|
|-p/--show-progress|Poll pump for job progress|
|-t/--summary-only|Only show summary information|
#####get-all-jobs
Get a pump job's information

|Argument | Purpose |
|---------|---------|
|-t/--summary-only|Only show summary information|