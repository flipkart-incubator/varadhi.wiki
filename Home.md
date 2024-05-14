# Varadhi

Varadhi is a message bus implementation with a REST interface, supporting both P2P (point-to-point) and Publish-Subscribe messaging models.

The idea behind Varadhi, or RESTBus, is to take your HTTP API stack and automatically transform it into service bus-driven, queued, message-oriented endpoints. This means that the communication protocol with Varadhi will utilize HTTP 1.1/2 or even gRPC. Senders are required to include additional headers specifying the target URL and the Method to be used. Varadhi will use these headers to deliver messages to the receiver.

## Why Varadhi

Varadhi provides a standard abstraction over the messaging stack which is easy to integrate with.

<img src="https://raw.githubusercontent.com/wiki/flipkart-incubator/varadhi/images/Varadhi-Simple-Block.png" width=80%>

A correct integration with a message stack is not easy when each stack has its own conventions, nuances, and libraries. Developers also end up facing common and recurring patterns of failure management, as well as the challenge of maintaining message ordering. Varadhi tries to solve such common patterns centrally.

<img src="https://raw.githubusercontent.com/wiki/flipkart-incubator/varadhi/images/Varadhi-Abstraction-Block.png" width=80%>

### Polyglot
- Integration points are flexible. Supports HTTP 1.1/2, gRPC.
- Various messaging stacks can be supported. By default, we are adding Apache Pulsar & Apache Kafka support.

### Solves complex patterns centrally
- Solves the hard problem of scalability & consumer management. Throughput is partition count independent.
- Manages correct message ordering in the face of failures. The destination apps do not have to manage states just to keep ordering.
- Standardized & extensive monitoring and telemetry.

## Use cases

## Features
Please refer to [Roadmap](https://github.com/flipkart-incubator/varadhi/wiki/Roadmap).

## Architecture

## Contributing
- For new contributors, start by searching for any open [issues](https://github.com/flipkart-incubator/varadhi/issues) / [backlog](https://github.com/orgs/flipkart-incubator/projects/3/views/5). You can also search for [good-first-issues](https://github.com/flipkart-incubator/varadhi/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).
- Start a discussion on the issue, once you choose to work on it and we will help you in all the ways we can.
- You can also start a [discussion](https://github.com/flipkart-incubator/varadhi/discussions) or a new issue.
- Refer to [contribution guidelines](https://github.com/flipkart-incubator/varadhi/blob/master/CONTRIBUTING.md).





