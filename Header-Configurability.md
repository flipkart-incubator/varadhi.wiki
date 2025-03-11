# Message Configuration Documentation

This document outlines the configuration for message headers and their validation settings in the Varadhi application.

### Message Header Configuration

The `messageConfiguration` defines the headers used in message processing. It also includes properties like maximum header size, request size, and whether to filter non-compliant headers.

### Header Configuration

The following headers are defined for use:

| **Header Name**                | **Description**                                                          | **Example**                | **For (Queue or Topic)**   | **Max Length**      |
|---------------------------------|--------------------------------------------------------------------------|----------------------------|----------------------------|---------------------|
| **allowedPrefix**               | List of valid prefixes for header names.                                 | `["X_", "X-"]`             | Both                       | N/A                 |
| **msgId**                        | Unique ID for tracking and correlation of messages.                     | `X_MESSAGE_ID`            | Both                       | 100 characters      |
| **groupId**                      | Groups related messages for ordered processing.                         | `X_GROUP_ID`              | Both                       | 100 characters      |
| **callbackCodes**                | JSON format to enable callback based on HTTP response codes.            | `X_CALLBACK_CODES`        | Queue                      | N/A                 |
| **requestTimeout**               | Defines timeout for requests.                                           | `X_REQUEST_TIMEOUT`       | Both                       | N/A                 |
| **replyToHttpUri**               | URI for sending callback messages.                                      | `X_REPLY_TO_HTTP_URI`     | Queue                      | N/A                 |
| **replyToHttpMethod**            | HTTP method for sending callback messages.                              | `X_REPLY_TO_HTTP_METHOD`  | Queue                      | N/A                 |
| **replyTo**                      | Queue for callback messages based on response codes.                    | `X_REPLY_TO`              | Queue                      | N/A                 |
| **httpUri**                      | Destination URL for the message.                                        | `X_HTTP_URI`              | Queue                      | N/A                 |
| **httpMethod**                   | Specifies the HTTP method (e.g., GET, POST).                            | `X_HTTP_METHOD`           | Queue                      | N/A                 |
| **httpContentType**              | Specifies the content type of the message (e.g., application/json).     | `X_CONTENT_TYPE`          | Queue                      | N/A                 |
| **produceIdentity**              | Specifies the identity of the producer.                                 | `X_PRODUCE_IDENTITY`      | Both                       | N/A                 |
| **produceRegion**                | Specifies the region from which the message is produced.                | `X_PRODUCE_REGION`        | Both                       | N/A                 |
| **produceTimestamp**             | Timestamp indicating when the message was produced.                     | `X_PRODUCE_TIMESTAMP`     | Both                       | N/A                 |

### Configuration Settings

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
