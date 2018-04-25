# Cluster
The Cluster class contains all the public APIs that users will interact with. It does some light delegation before usually handing off tasks to one of its several Brokers.

# Broker
Each Broker represents a connection to a Kafka broker. Here is where most of the communication through the APIs  occur.

# Connection
Connection handles sending and receiving data at the stream level. It takes in `KafkaRequests` and hands back `KafkaResponses`. It can be figured with SASL authentication.

# API
The API folder contains all the data structures described in the Kafka [protocol](https://kafka.apache.org/protocol.html).
All requests conform to the `KafkaRequest` protocol, and have a corresponding `KafkaResponse` for the message they expect to receive back.

Any other data structures used in-between need to conform to the `KafkaType` protocol which describes methods for converting to and from binary data. The current plan is to replace this with a custom `Encoder`/`Decoder` and have the data structures synthesised instead.

# SASL
The Sasl folder contains mechanisms for authenticating with a broker. Currently the only mechanism is PLAIN, but this should be expanded to include `SCRAM`, etc.