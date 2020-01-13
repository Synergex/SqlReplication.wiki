The replicator process can be configured either via command line options or by setting environment variables. In all cases command line options override the equivalent environment variables.


| Environment Variable                | Command Line Option           | Description |
| ----------------------------------- | ----------------------------- | ----------- |
| REPLICATOR_COMMIT_MODE              | -commitmode \<value\>         | How are changes committed to the database. Possible values are AUTOMATIC, BATCH (default) or MANUAL. Refer to [database commit modes](Database-Commit-Modes) for additional information. |
| REPLICATOR_BULKLOAD_TIMEOUT         | -bulkloadtimeout \<seconds\>  | Changes the timeout period for bulk load and indexing operations. The default value is 900 seconds. |
| REPLICATOR_DATA                     | -datadir \<dir\>              | The location of the replication instruction file (REPLICATOR.ISM) |
| REPLICATOR_DATABASE                 | -database \<connect_string\>  | Connect string identifying the database to connect to. |
| REPLICATOR_DATABASE_TIMEOUT         | -timeout \<seconds\>          | Changes the timeout period for database operations except bulk load and indexing. The default value is 60 seconds. |
| REPLICATOR_ERROR_EMAIL              | -erroremail \<email_address\> | Email address that start, error and stop messages should be sent TO. |
| REPLICATOR_EXPORT_LOCAL             | -localexport \<export_path\>  | Location where bulk export files will be created locally. |
| REPLICATOR_FILESERVICE_HOST         | -fileservicehost \<host\>     | DNS name or TCP/IP address of the database server where an instance of FileService is running to support bulk uploads. On OpenVMS if you use a TCP/IP address you must enclose it in quotes. |
| REPLICATOR_FILESERVICE_PORT         | -fileserviceport \<port\>     | TCP/IP port number that FileService is listening on. If not specified the default port is 8080. |
| REPLICATOR_INSTANCE                 | -instance \<instance_name\>   | Name of this replicator instance (optional). |
| REPLICATOR_INTERVAL                 | -interval \<sleep_seconds\>   | How many seconds should the replicator sleep if it runs out of work? |
| REPLICATOR_LOG_KEYS                 | -keyvalues                    | Should key values ve logged as transactions are processed? Set the environment variable to YES to enable. Avoid doing this in production environments as the performance overhead can be significant. |
| REPLICATOR_LOG_BULK_LOAD_EXCEPTIONS | -loaderrors                   | Log failing records during a bulk load operation to a file. |
| REPLICATOR_LOGDIR                   | -logdir \<log_location\>      | Location where the log file should be created. A full or relative path, or an environment variable followed by a colon. |
| REPLICATOR_EMAIL_SENDER             | -mailfrom \<email_address\>   | Email address that replicator messages should be sent FROM. |
| REPLICATOR_SMTP_SERVER              | -mailserver \<smtp_server\>   | DNS name or IP address of the SMTP mail server that will be used to send messages. |
| REPLICATOR_MAX_COLS                 | -maxcolumns \<max_columns\>   | Maximum number of columns in a database table. Default is 254. |
| REPLICATOR_MAX_CURSORS              | -maxcursors \<max_cursors\>   | Maximum number of database cursors. Allow 4 per table. Default is 128. |
| REPLICATOR_ERROR_STOP               | -stoponerror                  | Should replicator stop if it encounters an error? Set the environment variable to YES to enable. |
| REPLICATOR_SYSTEM_LOG               | -syslog                       | Write log to the system log (SYN_REPORTEVENT) in addition to the replicator log. Set the environment variable to YES to enable. |
| REPLICATOR_FULL_LOG                 | -verbose                      | Enable verbose logging. Set the environment variable to YES to enable. Avoid doing this in production environments as the performance overhead can be significant. |
| REPLICATOR_RECONNECT_ATTEMPTS       | -reconnectattempts \<n\>      | If a database connection fails how many times should replicator attempt to reconnect before giving up? The default value is 5 attempts. |
| REPLICATOR_RECONNECT_DELAY          | -reconnectdelay \<seconds\>   |When attempting to reconnect to the database, how many seconds should replicator wait between attempts? The default value is 60 seconds. |

