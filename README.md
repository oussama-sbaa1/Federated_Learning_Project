# Minimal Federated Learning Framework with gRPC

This project is a small federated learning platform built as a service-oriented application. Its components are independent processes that talk to each other only through gRPC, and the services and messages are defined with Protocol Buffers. Flower served as a reference for the design.

There are two implementations: a centralized (monolithic) one, and a distributed one where every component runs as its own process.

## Architecture

![Architecture](docs/architecture_diagram.png)

The coordinator is written in Python. It registers the participants, creates and runs the training jobs, hands out the tasks and aggregates the results with a weighted FedAvg.

The participants are written in Node.js. Each one keeps its data on its own side. When the coordinator has a task for it, the participant trains on its local data and sends the updated weights back. The coordinator never connects to the participants, they always start the calls. There is also a Python participant based on Flower, `participants/participant.py`.

The management client is a Node.js command-line tool used to create and start jobs and to follow their status. It can also register participants.

The project therefore uses two languages, Python and Node.js.

## Repository structure

```
cli/              Management client (Node.js)
coordinator/      Coordinator service (Python): server, job manager, FedAvg, tests
participants/     Participants (Node.js and the Python/Flower one), training code, datasets
proto/            federated.proto, the definition of the gRPC service
monolithic/       Centralized implementation
tests/            Tests for the monolithic implementation
ml-task/          Dataset generator (generate_data.py)
docs/             Diagrams and project documents
pyproject.toml    Python dependencies (managed with uv)
uv.lock           Locked versions of the Python dependencies
```

## gRPC service

The service is defined in `proto/federated.proto` under the name `Coordinator`. It has six calls:

| Call | Used by | What it does |
|---|---|---|
| `RegisterParticipant` | CLI, participants | Registers a participant |
| `CreateJob` | CLI | Creates a job from a `TrainingConfig` and a list of participants |
| `StartTraining` | CLI | Starts a job |
| `GetTrainingStatus` | CLI | Returns the job status with the current round and the global weights |
| `GetTrainingTask` | Participants | Gives the task of the current round, or tells the participant to wait (`WAIT`, `TASK_READY`, `FINISHED`) |
| `SubmitTrainingResult` | Participants | Receives the new weights of a participant with its number of samples and its loss |

A job is one federated training run. It is defined by `num_rounds`, `local_epochs`, `learning_rate` and the list of participant ids. The training itself is done by each participant on its own data.

## The learning task

Each participant fits a linear regression `y = w*x + b` on its own data, so the model is only two numbers, `weights = [w, b]`.

The data follows `y = 3x + 2` plus a little noise. Participant A has 60 samples with x between 0 and 0.5, and participant B has 140 samples with x between 0.5 and 1.

In each round, a participant starts from the global weights and runs `local_epochs` epochs of gradient descent on its data. It then sends back its new weights and its number of samples, together with its loss. The coordinator averages the weights, weighted by the number of samples:

`w_global = sum(n_i * w_i) / sum(n_i)`

With 5 rounds, 100 epochs and a learning rate of 0.5, the global model ends at about w = 3.08 and b = 1.93, while a centralized fit on all the data gives 3.04 and 1.98. No participant shares its data at any point. With a learning rate of about 0.8 or more, the training diverges.

The small example from the assignment also works: local results of 10, 20 and 30 give a global average of 20.

## Requirements

- Python 3.11 or newer, with [uv](https://docs.astral.sh/uv/). The Python dependencies are listed in `pyproject.toml` and locked in `uv.lock`.
- Node.js 18 or newer.

## Installation

```bash
git clone https://github.com/oussama-sbaa1/Federated_Learning_Project.git
cd Federated_Learning_Project

uv sync
npm install --prefix cli
npm install --prefix participants
```

`node_modules` is not in the repository, so `npm install` has to be run for both Node.js folders.

Please don't install Flower with `pip install flwr numpy`. Flower asks for protobuf below version 7, so pip downgrades protobuf, and then the generated gRPC code, which needs protobuf 7, no longer loads. `uv sync` installs versions that work together, so start the Python programs with `uv run`.

If you change the `.proto` file, regenerate the Python gRPC code with:

```bash
uv run python -m grpc_tools.protoc -I proto --python_out=coordinator --grpc_python_out=coordinator --pyi_out=coordinator proto/federated.proto
```

The Node.js programs don't need any generated code, they read `proto/federated.proto` when they start.

## Running the monolithic version

From the root of the project:

```bash
uv run python -m monolithic.main
```

It prints the local results of participants A, B and C (10, 20 and 30), then a global model of 20 with the status `COMPLETED`, which is the example from the assignment.

## Running the demo on one machine

Open four terminals at the root of the project.

Terminal 1, the coordinator:

```bash
cd coordinator
uv run python server.py
```

Terminals 2 and 3, the two participants, one in each terminal:

```bash
cd participants
node participant.js participant-A data_A.csv
```

```bash
cd participants
node participant.js participant-B data_B.csv
```

The usage is `node participant.js <participant_id> <data_file_or_values> [coordinator_address]`.

A participant registers itself when it starts. To register the participants with the CLI instead, as in the demo scenario of the assignment, turn off auto-registration before starting them. In PowerShell:

```powershell
$env:AUTO_REGISTER="false"
node participant.js participant-A data_A.csv
```

On Linux or macOS, write `AUTO_REGISTER=false node participant.js participant-A data_A.csv`.

Terminal 4, the management client:

```bash
cd cli
node client.js register participant-A
node client.js register participant-B
node client.js create 5 100 0.5 participant-A,participant-B
node client.js start job1
node client.js watch job1
```

The two `register` commands are only needed when auto-registration is off. `create` prints the job id, which is `job1` for the first job after the coordinator starts.

The status goes from `IN_PROGRESS` to `COMPLETED` and the final global weights are about `[3.08, 1.93]`. The coordinator terminal shows the registrations and one line per round, and each participant terminal shows its training for every round. To see the result again later, run `node client.js status job1`.

## Running the Python participant (Flower)

`participants/participant.py` is a Python participant built on the Flower client in `participants/flower_client.py`. When `participant.js` gets a list of numbers instead of an `x,y` dataset, it uses the same Flower client. These participants work on a vector of numbers, so they need a job of their own, without the `x,y` participants. All the participants of a job have to send the same number of weights, otherwise the coordinator rejects the result.

Open four terminals at the root of the project.

Terminal 1, the coordinator:

```bash
cd coordinator
uv run python server.py
```

Terminal 2, a Node.js participant with the values 10, 10, 10:

```bash
node participants/participant.js flower_node_1 10,10,10
```

Terminal 3, the Python participant with the values 30, 30, 30:

```bash
uv run python participants/participant.py flower_py_2 30,30,30
```

Its usage is `uv run python participants/participant.py <participant_id> <values_or_file> [coordinator_address]`.

Terminal 4, the management client:

```bash
node cli/client.js create 2 1 0.5 flower_node_1,flower_py_2
node cli/client.js start job1
node cli/client.js watch job1
```

The global weights are `[10, 10, 10]` after round 1 and `[15, 15, 15]` after round 2, then the job is `COMPLETED`. With a learning rate of 0.5, each participant moves halfway from the global weights toward its own values, starting from 0 in round 1, and the coordinator averages the two results.

## Integration test

`participants/test_integration.js` runs the Flower scenario above in one command. It starts its own coordinator and the two Flower participants, then creates the job and prints its status until the end. From the root of the project:

```bash
node participants/test_integration.js
```

It ends with `Job status: COMPLETED Round: 2 Weights: [15.0, 15.0, 15.0]` and `Test finished with exit code: 0`. The test uses port 50051, so stop any coordinator that is still running before you start it.

## Management client commands

| Command | gRPC call | What it does |
|---|---|---|
| `register <participant_id>` | `RegisterParticipant` | Registers a participant |
| `create <rounds> <epochs> <lr> <id1,id2,...>` | `CreateJob` | Creates a job and prints its `job_id` |
| `start <job_id>` | `StartTraining` | Starts the job |
| `status <job_id>` | `GetTrainingStatus` | Prints the status once |
| `watch <job_id>` | `GetTrainingStatus` | Repeats the status call until the job is `COMPLETED` or `FAILED`, then prints the final weights |

The CLI reads two environment variables: `COORDINATOR_ADDR` for the coordinator address (default `localhost:50051`) and `PROTO_PATH` for the proto file (default `../proto/federated.proto`).

## Running on several machines

The coordinator listens on port 50051 on all network interfaces, so the participants and the CLI can run on other machines as long as they can reach it. Give the participant the address of the coordinator machine as third argument:

```bash
node participant.js participant-A data_A.csv 192.168.1.20:50051
```

The Python participant takes the address as third argument too. For the CLI, set `COORDINATOR_ADDR`. On Linux or macOS, that gives `COORDINATOR_ADDR=192.168.1.20:50051 node client.js status job1`. In PowerShell, run `$env:COORDINATOR_ADDR="192.168.1.20:50051"` first, then `node client.js status job1`.

The machines must be on the same network, and port 50051 must be allowed in the firewall of the coordinator machine. To check the connection from another machine, run `Test-NetConnection 192.168.1.20 -Port 50051` in PowerShell and look for `TcpTestSucceeded : True`. Some school or public Wi-Fi networks block connections between laptops, and a phone hotspot avoids that.

## Generating the datasets

`data_A.csv` and `data_B.csv` are already in `participants/`. To generate them again, from the root of the project:

```bash
uv run python ml-task/generate_data.py
```

The script writes them into `participants/` unless you give another folder as argument. It always produces the same files.

## Tests

From the root of the project:

```bash
uv run --with pytest python -m pytest coordinator/test_aggregation.py tests
```

This runs 20 tests, 10 for the coordinator (aggregation) and 10 for the monolithic version. pytest is not one of the project dependencies, so `--with pytest` adds it just for this run, and `python -m` puts the root of the project on the import path, which the monolithic tests need. Without uv, run `pip install pytest` and then `python -m pytest coordinator/test_aggregation.py tests`.

`coordinator/test_client.py` is not an automated test. It is a manual client and needs the coordinator to be running.

`coordinator/fake_participant.py` and `coordinator/fake_client.py` are also manual scripts. With the coordinator running, start the two fake participants from the `coordinator` folder, each in its own terminal, then the fake client, which creates and starts a 3-round job for the participants `A` and `B`:

```bash
cd coordinator
uv run python fake_participant.py A 10 1
uv run python fake_participant.py B 30 1
uv run python fake_client.py
```

The arguments of `fake_participant.py` are `<participant_id> <value> <num_samples>`.

## Documentation

The `docs/` folder holds the project deliverables:

- the architecture diagram, [`docs/architecture_diagram.png`](docs/architecture_diagram.png)
- the Phase 1 design and test report, [`docs/phase1_monolithic.md`](docs/phase1_monolithic.md)
- the class diagram, with the mapping to the `.proto` messages
- the development workflow diagram
- the curated list of AI prompts

## Troubleshooting on Windows

If PowerShell refuses to run npm with "running scripts is disabled on this system", use `npm.cmd` instead of `npm`.

`Failed to bind to address [::]:50051` means another coordinator is still running, for example one left behind by `participants/test_integration.js`. Stop it before starting a new one. In PowerShell:

```powershell
Get-NetTCPConnection -LocalPort 50051 -State Listen | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
```

If your environment is already installed and you don't want `uv run` to update it, add `--no-sync`, for example `uv run --no-sync python server.py`. This also helps when Windows blocks a newer version of a package.
