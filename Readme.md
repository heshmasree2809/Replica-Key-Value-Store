# Replica Key-Value Store

A Python-based distributed key-value store inspired by Dynamo and Cassandra, featuring replica-based data distribution, configurable consistency levels, read repair, hinted handoff, and Protocol Buffers for remote procedure calls (RPC).

## Overview

Replica Key-Value Store demonstrates core distributed-systems concepts through a key-value database that distributes data across four replica servers. Clients send read and write requests to a coordinator, which communicates with the replicas responsible for the requested key.

The system supports configurable consistency levels, allowing clients to choose between lower-latency operations and stronger read/write coordination.

## Key Features

* **Distributed Key-Value Storage:** Stores integer keys from `0` to `255`, with string values.
* **Four Replica Servers:** Distributes data across four configured replica nodes.
* **Replication Factor of 3:** Stores each key on three of the four replicas.
* **Configurable Consistency:** Supports `ONE` and `QUORUM` consistency levels for read and write requests.
* **Coordinator-Based Requests:** Allows any replica to coordinate client operations.
* **Read Repair:** Detects inconsistent replica values during reads and initiates synchronization.
* **Hinted Handoff:** Records hints for unavailable replicas so missed writes can be delivered after recovery, subject to the implementation's recovery mechanism.
* **Protocol Buffers:** Uses Protocol Buffers for RPC communication between system components.
* **Interactive Client:** Provides a command-line interface for issuing key-value operations.

## Architecture

The system consists of a client and four replica servers.

1. The client sends a `GET` or `PUT` request to its selected coordinator.
2. The coordinator determines which replicas are responsible for the requested key.
3. The coordinator forwards the request to the relevant replicas.
4. The requested consistency level determines how many successful replica responses are required before the coordinator responds to the client.
5. Read repair and hinted handoff mechanisms help reconcile replica data when replicas disagree or become temporarily unavailable.

### Replica Placement

The key space is divided into four ranges. Each key is stored on three consecutive replicas in a logical ring.

| Key Range | Primary Replica | Additional Replicas  |
| --------- | --------------- | -------------------- |
| `0–63`    | Replica 0       | Replica 1, Replica 2 |
| `64–127`  | Replica 1       | Replica 2, Replica 3 |
| `128–191` | Replica 2       | Replica 3, Replica 0 |
| `192–255` | Replica 3       | Replica 0, Replica 1 |

This design uses a replication factor of three, providing multiple copies of each key across the replica group.

### Consistency Levels

| Level    | Required Successful Responses | Purpose                                                                           |
| -------- | ----------------------------: | --------------------------------------------------------------------------------- |
| `ONE`    |                             1 | Allows an operation to complete after one replica responds successfully.          |
| `QUORUM` |                             2 | Requires responses from a majority of the three replicas responsible for the key. |

Using `QUORUM` for both reads and writes can provide strong consistency under appropriate assumptions, including correct version and conflict resolution and successful quorum coordination. It does not guarantee strong consistency in every failure scenario automatically.

## Technologies Used

* **Language:** Python
* **Communication:** Google Protocol Buffers
* **Architecture:** Distributed systems, replica coordination, replication
* **Consistency:** `ONE`, `QUORUM`
* **Synchronization Mechanisms:** Read repair, hinted handoff

## Project Structure

The main application files include:

* `client.py` — Client interface for sending requests to a selected coordinator.
* `replica.py` — Replica server and coordinator logic.
* `replicas.txt` — Replica configuration containing node names, addresses, and ports.
* Protocol Buffer definition and generated files — RPC message and service definitions, if included in the repository.

Other files may include logs or runtime data generated during execution.

## Prerequisites

* Python 3
* The Python dependencies required by the project
* Protocol Buffer compiler and Python runtime, if required to regenerate the RPC code

Install the dependencies using the repository's dependency file if one is provided. For example:

```bash
python -m pip install -r requirements.txt
```

If the repository does not contain `requirements.txt`, install the dependencies specified by the source code and document them before running the application.

## Configuration

Create or update `replicas.txt` using the following format:

```text
replica0 127.0.0.1 9090
replica1 127.0.0.1 9091
replica2 127.0.0.1 9092
replica3 127.0.0.1 9093
```

These addresses are example local-development settings. Ensure that the configured hostnames and ports match the environment where the replica servers run.

Each replica must be configured with the addresses and ports of all replica nodes.

## Running the Application

Run the following commands from the project directory, adjusting the arguments to match the actual implementation.

### 1. Start the Replica Servers

Start each replica in a separate terminal.

For a replica configured to use read repair:

```bash
python replica.py replica0 9090 replicas.txt READ-REPAIR
```

For a replica configured to use hinted handoff:

```bash
python replica.py replica1 9091 replicas.txt HINTED-HANDOFF
```

Repeat for the remaining replicas using their corresponding node names and ports.

**Note:** These commands illustrate the documented command-line interface. Confirm that the implementation supports the selected mode and that the replica servers are configured consistently before running them.

### 2. Start the Client

In another terminal, run:

```bash
python client.py 127.0.0.1 9090
```

Replace the example address and port with those of the replica selected as the coordinator.

### 3. Issue Read and Write Requests

Use the interactive client to issue supported `GET` and `PUT` requests. Specify the consistency level according to the input format implemented by `client.py`.

Consult the client source code for the exact request syntax.

## Distributed Systems Concepts

This project explores several important distributed-systems concepts:

* Replica placement and data distribution
* Coordinator-based request processing
* Read and write consistency levels
* Quorum-based coordination
* Replica synchronization and read repair
* Hinted handoff for temporarily unavailable replicas
* RPC communication using Protocol Buffers

## Potential Improvements

Possible future enhancements include:

* Automated tests for reads, writes, and consistency levels
* Failure-injection tests for replica outages and recovery
* Improved versioning and conflict-resolution mechanisms
* Dynamic replica discovery and configuration
* Metrics for request latency, throughput, and replica availability
* Containerized deployment for reproducible local testing

## Disclaimer

This project is intended for learning and demonstrating distributed key-value storage concepts. Its consistency and fault-tolerance guarantees depend on the actual implementation, configuration, and failure-handling behavior.

Inspired by distributed database designs such as Dynamo and Cassandra.
