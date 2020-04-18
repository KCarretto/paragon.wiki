<!-- TODO -->
![Work In Progress](https://media0.giphy.com/media/3o7btQ0NH6Kl8CxCfK/giphy.gif)

# Agent Development

## Quick Code Reference
* cmd/agent - Configures and runs an agent
* pkg/agent - Provides agent functionality, could be used to implement a custom agent with minimal effort
* pkg/agent/transport Package - Defines message format and includes protocol buffer definitions for Agent & Server communication
    * Paragon's built-in transports are located in subdirectories of this package
* pkg/agent/c2 - Defines a C2 that interfaces with the Paragon Teamserver to claim tasks and report execution results

## Execution Flow

![AgentExec](https://github.com/KCarretto/paragon/raw/master/.github/images/agent/exec_flow.png)
The above diagram illustrates the control flow for the [Agent's](https://godoc.org/github.com/KCarretto/paragon/pkg/agent#Agent) execution. It begins by [collecting metadata](https://github.com/KCarretto/paragon/blob/master/pkg/agent/metadata.go) about the system it's running on, which will later be included in [AgentMessages](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#AgentMessage) reported to the server. Then, a loop is started that will send an empty [AgentMessage](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#AgentMessage) to the server on an interval (based on the configured `MaxIdleTime`). Each agent is configured with a transport that implements [transport.AgentMessageWriter](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#AgentMessageWriter), which is used to send messages to the server. Most implementations will use a [transport.AgentMessageMultiWriter](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#AgentMessageMultiWriter) to enable failover between multiple transports. [AgentMessages](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#AgentMessage) are dropped if all transport attempts fail. In cases where a transport receives [Tasks](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#Task) from the server (i.e. the [http agent transport](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport/http#AgentTransport.WriteAgentMessage)), it should write the received [ServerMessage](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#ServerMessage) to the provided [transport.ServerMessageWriter](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#ServerMessageWriter). The [Agent](https://godoc.org/github.com/KCarretto/paragon/pkg/agent#Agent) type itself implements this interface, utilizing the configured [transport.TaskExecutor](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#TaskExecutor) to execute tasks. [TaskResults](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#TaskResult) are written to the agent's [transport.AgentMessageWriter](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#AgentMessageWriter), which reports these results to the server.

## Creating a Transport
Paragon's built-in transport mechanisms are included as subdirectories of the [transport package](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport).

1. Define an `AgentTransport` type ([http example](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport/http#AgentTransport))
* Required to implement [transport.AgentMessageWriter](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#AgentMessageWriter) to send [AgentMessages](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#AgentMessage) to the server.
* Embed a [transport.Transport](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#Transport) in your `AgentTransport` struct to use for encoding & decoding messages.
* Any response from the server should be written to the provided [transport.ServerMessageWriter](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#ServerMessageWriter).
* All required configuration & dependencies should be included as fields on your defined `AgentTransport` struct.

2. Define a `ServerTransport` type ([http example](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport/http#ServerTransport))
* Embed a [transport.Transport](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#Transport) in your `ServerTransport` struct to use for encoding & decoding messages.
* Embed a [transport.AgentMessageWriter](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#AgentMessageWriter) ([implemented by the server](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/c2#Server.WriteAgentMessage) to handle incoming [AgentMessages](https://godoc.org/github.com/KCarretto/paragon/pkg/agent/transport#AgentMessage)) Any received messages should be written to this dependency.

# Language Development

## Overview
Renegade is a python-like DSL based on [Google Starlark](https://github.com/google/starlark-go). For language reference, please refer to the [starlark docs](https://github.com/google/starlark-go/blob/master/doc/spec.md). Renegade scripts are not executed in any special environment, instead these scripts are simply parsed and execute golang code. This enables us to expose functionality written in golang to Renegade scripts, providing a simple DSL for operators to control program execution. Renegade scripts are however limited to only be able to execute specially defined golang methods that are provided to it. We provide an abstraction in the pkg/script package to simplify method definition and enable developers to quickly add functionality.

# running the teamserver

```
PG_DISABLE_CORS=1 go run -tags=dev ./cmd/teamserver
```

# running the frontend

run the teamserver and

```
cd www && npm i && npm start
```

