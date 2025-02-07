# Message Header Configuration

This document outlines the configuration of message headers used in the `MessageHeaderConfiguration` class, detailing each header's purpose, usage, and how to configure them for proper message handling, validation, and processing.

### Configuring Headers
To configure headers, define them in the `configuration.yml` file, which will bootstrap the Varadhi application. Ensure the following:


### Header Descriptions

| **Header Name**               | **Description**                                                       | **Example**                         | **For (Queue or Topic)**  |
|-------------------------------|-----------------------------------------------------------------------|-------------------------------------|------------------|
| **allowedPrefix**              | List of valid prefixes for header names.                              | `["X_"]`                            | -               | Both
| **msgIdHeader**                | Unique Message ID for tracking and correlation.                      | `X_MESSAGE_ID`                     |              | Both
| **groupIdHeader**              | Groups related messages for orderly processing.                      | `X_GROUP_ID`                       | Both            |
| **callbackCodes**              | JSON format to enable callback based on HTTP response codes.         | `X_CALLBACK_CODES`                 | Queue            |
| **requestTimeout**             | Defines the timeout duration for requests.                           | `X_REQUEST_TIMEOUT`                | Both            |
| **replyToHttpUriHeader**       | Specifies the URI for sending callbacks.                             | `X_REPLY_TO_HTTP_URI`              | Queue            |
| **replyToHttpMethodHeader**    | Specifies the HTTP method for sending callbacks.                     | `X_REPLY_TO_HTTP_METHOD`           | Queue            |
| **replyToHeader**              | Queue for callback messages based on specified codes.                | `X_REPLY_TO`                       | Queue            |
| **httpUriHeader**              | The destination URL for the message.                                 | `X_HTTP_URI`                       | Queue            |
| **httpMethodHeader**           | Specifies the HTTP method (e.g., GET, POST).                         | `X_HTTP_METHOD`                    | Queue            |

### Header Validation
- All header names must start with an allowed prefix.
- Headers such as `msgIdHeader` and `groupIdHeader` must follow the specified format for proper message correlation.
- Headers not following the prefix rule will be dropped; valid headers will be forwarded to the destination.
