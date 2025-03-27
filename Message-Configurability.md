# Message Configuration Documentation

This document outlines the configuration for message headers and their validations.

### Message Header Configuration

The `messageConfiguration` defines the headers to be used in message production and processing. It also includes properties like maximum header size, request size, and whether to filter non-compliant headers.

### Header Configuration

The following headers are defined for use:

## Common Headers to Queue / Topic

| **Header Name / Config**   | **Description**                                                          | **Example**              |
|----------------------------|--------------------------------------------------------------------------|--------------------------|
| **Allowed Prefix**         | List of valid prefixes for header names.                                 | `["X_", "X-"]`           |
| **Message Id**             | ID for tracking and correlation of messages.                             | `X_MESSAGE_ID`          |
| **Group Id**               | Messages sharing the group id will be delivered in order .               | `X_GROUP_ID`            |
| **Request Timeout**        | Defines timeout for message delivery                                     | `X_REQUEST_TIMEOUT`     |
| **Produce Identity**       | Specifies the identity of the producer.                                  | `X_PRODUCE_IDENTITY`    |
| **Produce Region**         | Specifies the region from which the message is produced.                 | `X_PRODUCE_REGION`      |
| **Produce Timestamp**      | Timestamp indicating when the message was produced.                      | `X_PRODUCE_TIMESTAMP`   |

### Queues
For queues, Varadhi expects few additional headers per message: 

| **Header Name**           | **Description**                                                          | **Example**              |
|---------------------------|--------------------------------------------------------------------------|--------------------------|
| **Http Uri**               | Destination destination URL for the message.                            | `X_HTTP_URI`            |
| **Http Method**            | Specifies the HTTP method (e.g., GET, POST).                            | `X_HTTP_METHOD`         |

### Queue Callbacks
To configure callbacks per message in the queue, below headers can be used:
| **Header Name**           | **Description**                                                          | **Example**              |
|---------------------------|--------------------------------------------------------------------------|--------------------------|
| **Callback Codes**         | JSON format to enable callback based on HTTP response codes.            | `X_CALLBACK_CODES`      |
| **Reply To Http Uri**      | Destination URI for sending callback messages.                          | `X_REPLY_TO_HTTP_URI`   |
| **Reply To Http Method**   | HTTP method for sending callback messages.                              | `X_REPLY_TO_HTTP_METHOD`|
| **Reply To**               | Queue for callback messages based on response codes.                    | `X_REPLY_TO`            |


## Configuration Settings

| **Configuration Name**           | **Description**                                                          | **Example**                  |
|----------------------------------|--------------------------------------------------------------------------|----------------------------|
| **maxIdHeaderSize**              | Maximum allowed size for `msgId` and `groupId` headers.                  | `100` characters           |
| **maxRequestSize**               | Maximum allowed size for requests (payload + headers)                    | `5242880` bytes (5MB)      |
| **filterNonCompliantHeaders**    | Determines whether headers not following the defined rules will be filtered out. | `true`             |

### How to Configure

To configure the message headers in Varadhi, you will need to define the configuration in the `configuration.yml` file. Below is an example configuration:

```yaml
messageConfiguration:
  maxIdHeaderSize: 100
  maxRequestSize: 5242880
  filterNonCompliantHeaders: true
  headers:
    allowedPrefix: [ "X_", "X-" ]
    msgId: "X_MESSAGE_ID"
    groupId: "X_GROUP_ID"
    callbackCodes: "X_CALLBACK_CODES"
    requestTimeout: "X_REQUEST_TIMEOUT"
    replyToHttpUri: "X_REPLY_TO_HTTP_URI"
    replyToHttpMethod: "X_REPLY_TO_HTTP_METHOD"
    replyTo: "X_REPLY_TO"
    httpUri: "X_HTTP_URI"
    httpMethod: "X_HTTP_METHOD"
    httpContentType: "X_CONTENT_TYPE"
    produceIdentity: "X_PRODUCE_IDENTITY"
    produceRegion: "X_PRODUCE_REGION"
    produceTimestamp: "X_PRODUCE_TIMESTAMP"
```