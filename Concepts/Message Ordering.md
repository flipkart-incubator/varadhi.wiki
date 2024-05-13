# Message Ordering / Grouping

The messages can be produced and delivered by Varadhi in an `unordered` or  `ordered` (aka `grouped`) manner.

In Varadhi, we often refer to ordering as grouping because, to provide message ordering, Varadhi requires that messages are associated with a **GroupId**. Such messages are said to be "grouped" by their **GroupId**, hence the usage of the term "grouping" or "grouped".

## Relevant Headers
Each message received by Varadhi must have a **MessageID** (header: X_MESSAGE_ID) and an optional **GroupID** (header: X_GROUP_ID) associated with it. The **GroupId** header is mandatory if message ordering is required end-to-end.

Note that the above header names are just examples. Actual names can be configured as part of the deployment, allowing maintainers to choose their own convention.

## Unordered vs Ordered
When the `grouped` is set to `false` (the default value) for a topic and its subscriptions, Varadhi will deliver messages out of order.

If the `grouped` config is `true` for a topic and its subscriptions, then Varadhi will, in essence, make sure to deliver messages with the same GroupId in the same order as they were received from the message producer, even in the case of delivery / api failures.

## Effect of enabling `grouped` on a topic

When `grouped` is enabled for a topic, 2 things happen:

- Varadhi will start making an assertion that each message must now contain a **GroupID** header (= X_GROUP_ID). Without this header, Varadhi will return a BadRequest (400) error.
- Varadhi will use the **GroupID** to hash it to a specific partition within the topic so that messages with the same **GroupId** land in the same partition, helping with the ordering provided by the underlying messaging stack.

## Effect of enabling `grouped` on subscription
When `grouped` is enabled for a subscription, various things happen:

### Behaviour during successful message deliveries
The **consumer** for the subscription, managed by Varadhi and responsible for delivering the messages, will poll messages from the topic's partitions and attempt to deliver messages in the same order as they are present in the partition. It will also try to parallelize the delivery of messages that belong to different **GroupId**s. Note that the ordering across different **GroupId**s is not maintained even if they come from the same partition.

