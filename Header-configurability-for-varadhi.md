This document outlines the configuration of message headers used in the MessageHeaderConfiguration class. It describes the purpose and usage of each header field, as well as how to configure and apply them in your system. This configuration is essential for ensuring proper message handling, validation, and processing in a standardized format.

Header Configuration Details
Each header field in the configuration serves a specific purpose, ensuring the proper flow of metadata in the system. Below is a detailed description of each field:

## How to Configure These Headers ? 
To configure the headers for your system, define them in the configuration file (e.g., configuration.yml) this config will be used as bootstraping config for starting varadhi application. Ensure the following:

### What are allowedPrefix ?
* **Type**: List<String>
* **Description**: This field defines a list of allowed prefixes that can be applied to header names. All headers specified in the configuration should start with one of the prefixes in this list. This ensures consistency and avoids conflicts between headers.
* **Example**:
  allowedPrefix: ["X_"]

### Detailed explanation on other headers

| **Header Name**               | **Description**                                                       | **Example**                         |
|-------------------------------|-----------------------------------------------------------------------|-------------------------------------|
| **allowedPrefix**              | List of allowed prefixes that can be applied to header names. All headers should start with one of the prefixes in this list to maintain consistency. | `["X_"]`                            |
| **msgIdHeader**                | The header used for the **Message ID**. It is a unique identifier for each message, helping with tracking and correlation within systems. | `X_MESSAGE_ID`                     |
| **groupIdHeader**              | The header used for the **Group ID**. It allows related messages to be grouped together for processing in orderly manner. | `X_GROUP_ID`                       |
| **callbackCodes**              | Used to enable callback on the user response Should be json of the format [{"from": 200, "to": 299}, {"from": 400, "to": 499}, {"from": 502, "to": 502}] indicates when to trigger a callback. | `X_CALLBACK_CODES`                 |
| **requestTimeout**             | The header used for the **Request Timeout**. It specifies how long the system should wait before considering a request as timed out. | `X_REQUEST_TIMEOUT`                |
| **replyToHttpUriHeader**       | The header specifying the **Reply-To HTTP URI**. The url to which the callbacks should be sent to. | `X_REPLY_TO_HTTP_URI`              |
| **replyToHttpMethodHeader**    | The header specifying the **Reply-To HTTP Method**. It indicates the HTTP method (e.g., `GET`, `POST`) to use for sending the response to the `replyToHttpUriHeader`. | `X_REPLY_TO_HTTP_METHOD`           |
| **replyToHeader**              | The queue to which callbacks messages should be sent to based on callback codes mentioned. | `X_REPLY_TO`                       |
| **httpUriHeader**              | The destination url to which the message should be sent. | `X_HTTP_URI`                       |
| **httpMethodHeader**           | The header specifying the **HTTP Method**. It defines the type of HTTP request (e.g., `GET`, `POST`, `PUT`, `DELETE`) for destination endpoint. | `X_HTTP_METHOD`                    |
| **httpContentType**            | The header specifying the **HTTP Content-Type**. It indicates the format of the data being sent or received, such as `application/json` or `application/xml`. | `X_CONTENT_TYPE`                   |


### Validation of Headers
* All header names must begin with one of the allowed prefixes defined in allowedPrefix.
* The validation process ensures that headers such as msgIdHeader, groupIdHeader, and others conform to the specified format.
* The configuration ensures the proper correlation and processing of messages through defined metadata headers, preventing issues during communication.

_Note : All the headers not following the prefix will be dropped, but headers having valid prefix and not following in above will be passed to the destination_

### Conclusion
This configuration enables the standardized handling of message headers, ensuring that each header serves a specific purpose in message processing. By adhering to this structure, you can maintain consistency and facilitate better communication between different components of your system.

