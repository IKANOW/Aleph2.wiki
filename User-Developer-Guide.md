This guide is to aid a developer into some of the basic usable features of the system rather than the nitty gritty.  This is broken into 3 sections:

1. Basic Bucket (source) Creation/Options
2. Debugging/Logging
3. Deployment/Maintenance


# 1. Basic Bucket (source) Creation/Options
This section will describe some of the basic source creation tasks and options:
Sources can be though of to be in 2 similar camps:

- Harvesting -> Bringing data into the system from external sources (files, web services, etc)
- Analytics -> Manipulating data (enrichment, cleaning, validation, deduplication, etc)

These 2 camps are blurry as we allow you to run whatever code you want in either step so you could user a harvester to generate generic data that you make up in code rather than pull in external code or you could use an analytics engine to pull in external code, but for clarity we break them into these 2 camps although both work by letting you run generic code.

### Harvester -> Processing -> ExternalOutput -> DB

TODO

### Processing -> ExternalOutput -> DB

TODO

### Deduplication

TODO

#2. Debugging/Logging

This section describes the various methods you can use to debug some of your logic and where you can see various logging elements.

/opt/aleph2-home/logs/v1_sync_service.log - This houses some system logs, most have been converted to use the internal ILoggingService described below

ILoggingService - this is configured like all other Aleph2 services (/opt/aleph2-home/etc/v1_sync_service.properties), the default configuration sends log messages to elasticsearch in an index named "aleph2_logging_{full_name}*" the logging messages are per bucket (hence the {full_name}) and are configured on the bucket level for what verbosity to output at (I believe they default to INFO for system messages and everything else is off)

Bucket Logging Configuration - to change the default logging level for a bucket using the internal ILoggingService you need to add 2 cards to your bucket - ManagementService -> LoggingService and then choose a different default logging level in LoggingService.  It can also be configured per service see https://github.com/IKANOW/Aleph2/wiki/(Detailed-Design)-Aleph2-logging-overview

Viewing log messages - Because ILoggingService sends log messages to elasticsearch, it is easiest to view log messages in kibana to gain the filtering/querying capabilities of that platform.  Infinite UI has built in support for managing the query against your bucket (source).  To use it open the V2 Data Viewer widget.  Modify your Infinite query to point to the source you want (Sources -> communities -> select your source) query infinite once to force the source selection to take place, then set the V2 Data Viewer widget settings (typically "Saved" BucketFilter: ON, "Logs")  this widget can also be used to view data or test data or test logs by manipulating the settings.  Streaming data can also be viewed via the "Live" setting.

Debugging Logstash - The default logstash harvester turns off logging for production buckets but shows the logs for test runs.  The logs will be pushed into elasticsearch via the default ILoggingService and can be viewed there easiest.  If you need to turn on the logging for production runs, you can modify /var/init.d/logstash to force the service to start up with logging pointing somewhere (aka override the -l /opt/logstash.log which defaults to /dev/null)

Debugging Javascript - Aleph2 has built in support for passing log messages from JS to the built in ILoggingService.  Simple just use the built in functions:
- _a2.log_error("my message here");
- _a2.log_info("my message here");
- //etc, etc

#3. Deployment/Maintenance