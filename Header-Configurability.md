# Message Header Configuration

This document outlines the configuration of message headers used in the `MessageHeaderConfiguration` class, detailing each header's purpose, usage, and how to configure them for proper message handling, validation, and processing.

## Header Configuration
Each header field serves a specific purpose to maintain the correct flow of metadata in the system. Below are the configuration details:

### Configuring Headers
To configure headers, define them in the `configuration.yml` file, which will bootstrap the Varadhi application. Ensure the following:


### Header Descriptions

| **Header Name**               | **Description**                                                       | **Example**                         |
|-------------------------------|-----------------------------------------------------------------------|-------------------------------------|
| **allowedPrefix**              | List of valid prefixes for header names.                              | `["X_"]`                            |
| **msgIdHeader**                | Unique Message ID for tracking and correlation.                      | `X_MESSAGE_ID`                     |
| **groupIdHeader**              | Groups related messages for orderly processing.                      | `X_GROUP_ID`                       |
| **callbackCodes**              | JSON format to enable callback based on HTTP response codes.         | `X_CALLBACK_CODES`                 |
| **requestTimeout**             | Defines the timeout duration for requests.                           | `X_REQUEST_TIMEOUT`                |
| **replyToHttpUriHeader**       | Specifies the URI for sending callbacks.                             | `X_REPLY_TO_HTTP_URI`              |
| **replyToHttpMethodHeader**    | Specifies the HTTP method for sending callbacks.                     | `X_REPLY_TO_HTTP_METHOD`           |
| **replyToHeader**              | Queue for callback messages based on specified codes.                | `X_REPLY_TO`                       |
| **httpUriHeader**              | The destination URL for the message.                                 | `X_HTTP_URI`                       |
| **httpMethodHeader**           | Specifies the HTTP method (e.g., GET, POST).                         | `X_HTTP_METHOD`                    |
| **httpContentType**            | Specifies the content type (e.g., application/json).                 | `X_CONTENT_TYPE`                   |

### Header Validation
- All header names must start with an allowed prefix.
- Headers such as `msgIdHeader` and `groupIdHeader` must follow the specified format for proper message correlation.
- Headers not following the prefix rule will be dropped; valid headers will be forwarded to the destination.
