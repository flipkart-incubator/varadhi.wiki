# Message Configuration Documentation

This document outlines the configuration for message headers and their validation settings in the Varadhi application.

### Message Header Configuration

The `messageConfiguration` defines the headers used in message processing. It also includes properties like maximum header size, request size, and whether to filter non-compliant headers.

### Header Configuration

The following headers are defined for use:

## Common Headers to Queue / Topic

| **Header Name**           | **Description**                                                          | **Example**              |
|---------------------------|--------------------------------------------------------------------------|--------------------------|
| **Allowed Prefix**         | List of valid prefixes for header names.                                 | `["X_", "X-"]`           |
| **Msg Id**                 | Unique ID for tracking and correlation of messages.                     | `X_MESSAGE_ID`          |
| **Group Id**               | Groups related messages for ordered processing.                         | `X_GROUP_ID`            |
| **Request Timeout**        | Defines timeout for requests.                                           | `X_REQUEST_TIMEOUT`     |
| **Http Content Type**      | Specifies the content type of the message (e.g., application/json).     | `X_CONTENT_TYPE`        |
| **Produce Identity**       | Specifies the identity of the producer.                                 | `X_PRODUCE_IDENTITY`    |
| **Produce Region**         | Specifies the region from which the message is produced.                | `X_PRODUCE_REGION`      |
| **Produce Timestamp**      | Timestamp indicating when the message was produced.                     | `X_PRODUCE_TIMESTAMP`   |

### Queue Specific
For queue we need to relay additional information like uri and method to use to deliver message

| **Header Name**           | **Description**                                                          | **Example**              |
|---------------------------|--------------------------------------------------------------------------|--------------------------|
| **Http Uri**               | Destination URL for the message.                                        | `X_HTTP_URI`            |
| **Http Method**            | Specifies the HTTP method (e.g., GET, POST).                            | `X_HTTP_METHOD`         |

### Callback specific
We support callbacks on response code received by endpoint and there are headers associated with this feature
| **Header Name**           | **Description**                                                          | **Example**              |
|---------------------------|--------------------------------------------------------------------------|--------------------------|
| **Callback Codes**         | JSON format to enable callback based on HTTP response codes.            | `X_CALLBACK_CODES`      |
| **Reply To Http Uri**      | URI for sending callback messages.                                      | `X_REPLY_TO_HTTP_URI`   |
| **Reply To Http Method**   | HTTP method for sending callback messages.                              | `X_REPLY_TO_HTTP_METHOD`|
| **Reply To**               | Queue for callback messages based on response codes.                    | `X_REPLY_TO`            |



## Configuration Settings

| **Configuration Name**           | **Description**                                                          | **Example**                  |
|----------------------------------|--------------------------------------------------------------------------|----------------------------|
| **maxIdHeaderSize**              | Maximum allowed size for `msgId` and `groupId` headers.                  | `100` characters           |
| **maxRequestSize**               | Maximum allowed size for requests.                                       | `5242880` bytes (5MB)      |
| **filterNonCompliantHeaders**    | Determines whether headers not following the defined rules will be filtered out. | `true`                     |

### How to Configure

To configure the message headers in your Varadhi application, you will need to define the configuration in the `configuration.yml` file. Below is an example configuration structure:

```yaml
messageConfiguration:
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
  maxIdHeaderSize: 100
  maxRequestSize: 5242880
  filterNonCompliantHeaders: true
