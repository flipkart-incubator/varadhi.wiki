# Varadhi

Varadhi is a message bus implementation with a REST interface, supporting both P2P (point-to-point) and Publish-Subscribe messaging models.

The idea behind Varadhi, or RESTBus, is to take your HTTP API stack and automatically transform it into service bus-driven, queued, message-oriented endpoints. This means that the communication protocol with Varadhi will utilize HTTP 1.1/2 or even gRPC. Senders are required to include additional headers specifying the target URL and the Method to be used. Varadhi will use these headers to deliver messages to the receiver.

## Why Varadhi

TODO: expand

<img src="https://raw.githubusercontent.com/wiki/flipkart-incubator/varadhi/images/Varadhi-Simple-Block.png" width=80%>

<img src="https://raw.githubusercontent.com/wiki/flipkart-incubator/varadhi/images/Varadhi-Abstraction-Block.png" width=80%>

### Polyglot
- Integration points are flexible. Supports HTTP 1.1/2, gRPC.
- Various messaging stacks can be supported. By default, we are adding Aapache Pulsar & Apache Kafka support.

### Solves complex patterns centrally
- Solves hard problem of scalibilty & consumer management. Throughput is partition count independent.
- Manages correct message ordering in the face of failures. The destination apps, does not have to manage states just to keep ordering.
- Standardized & extensive monitoring & telemetry.