[![progress-banner](https://backend.codecrafters.io/progress/kafka/023de96d-7aea-4e93-bd7e-0ca3c637c69c)](https://app.codecrafters.io/users/clovers1111?r=2qF)

This is a starting point for Scala solutions to the
["Build Your Own Kafka" Challenge](https://codecrafters.io/challenges/kafka).

In this challenge, you'll build a toy Kafka clone that's capable of accepting
and responding to ApiVersions & Fetch API requests. You'll also learn about
encoding and decoding messages using the Kafka wire protocol. You'll also learn
about handling the network protocol, event loops, TCP sockets and more.

**Note**: If you're viewing this repo on GitHub, head over to
[codecrafters.io](https://codecrafters.io) to try the challenge.

# Passing the first stage

The entry point for your Kafka implementation is in
`src/main/scala/codecrafters_kafka/App.scala`. Study and uncomment the relevant
code, and then run the command below to execute the tests on our servers:

```sh
codecrafters submit
```

That's all!

# Stage 2 & beyond

Note: This section is for stages 2 and beyond.

1. Ensure you have `scala-cli` installed locally
1. Run `./your_program.sh` to run your Kafka broker, which is implemented in
   `src/main/scala/codecrafters_kafka/App.scala`.
1. Run `codecrafters submit` to submit your solution to CodeCrafters. Test
   output will be streamed to your terminal.
