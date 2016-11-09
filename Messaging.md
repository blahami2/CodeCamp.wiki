# Concept

- REST (Representational State Transfer)
    - Accessing resources
    - CRUD operations
- RPC (Remote Procedure Call)
    - Calling a procedure (with arguments, with return value)
- P/S (Publish/Subscribe)
    - Asynchronous
    - Event-driven

# Serialization

## Text

- XML
    - Too much overhead data
- JSON

## Binary

- BSON
    - Binary JSON
- MessagePack
- ProtocolBuffers (Google)
- Thrift (Facebook)

# Transport

## HTTP

- Simple
- Text
- Single request/response (before 1.1)
- Absence of request cancel

### Thrift
- Facebook

### TCHannel
- Uber

### Stubby
- Google

### ZeroMQ

### HTTP/2

### MQTT (Message Queuing Telemetry Transport)

- Lightweight

### AMQP (Advanced Message Queuing Protocol)

- Message-oriented middleware

#### Elements

- Message
- Producer
- Consumer
- Binding
    - Defines relations (subscriptions)

# Message queues

- Work queues
    - 1 message => 1 consumer
    - if the consumer does not succeed, he returns the message back to the queue

- Publush/Subscribe
    - Producer (published) produces messages
    - Multiple consumers (subscribers) consume the messages

## [RabbitMQ (AMQP)](https://www.rabbitmq.com/)

