# Minimal Federated Learning Framework with gRPC
 
A small federated learning platform built as a service-oriented application. Independent processes communicate **only through gRPC**, with the contract defined in Protocol Buffers. Flower is used as a conceptual reference.
 
The project has two implementations: a centralized (monolithic) one and a distributed one. Every distributed component runs as its own process.
 
## Architecture
 
![Architecture](docs/architecture_diagram.png)
 
```
                    +--------------------------+
   Management       |   Coordinator Service    |       Participant A
   Client (CLI)     |   Python, gRPC server    |       Node.js
   Node.js  ------> |   - job management       | <---- polls tasks,
   create/start/    |   - task distribution    |       trains locally,
   status/watch     |   - weighted aggregation |       submits results
                    +--------------------------+
                                ^                       Participant B
                                |                       Node.js
                                +------------------ same flow
```
 
- **Coordinator (Python):** registers participants, creates and runs jobs, hands out tasks, aggregates results with weighted FedAvg.
- **Participants (Node.js):** keep their data locally. They poll the coordinator for a task, train locally, and submit the updated weights. The coordinator never connects to them. A Python participant based on Flower is also available (`participants/participant.py`, see [`participants/HOW_TO_RUN.md`](participants/HOW_TO_RUN.md)).
- **Management client (Node.js):** a command-line tool to register participants, create and start jobs, and watch the status and final result.
Two programming languages are used (Python and Node.js).
 
## Repository structure
 
```
cli/              Management client (Node.js)
coordinator/      Coordinator service (Python): server, job manager, FedAvg, tests
participants/     Participant service (Node.js, plus a Python/Flower participant),
                  local training code, datasets
proto/            federated.proto (the gRPC contract)
monolithic/       Centralized implementation
tests/            Tests for the monolithic implementation
ml-task/          Dataset generator (generate_data.py)
docs/             Diagrams, workflow, AI prompt list
pyproject.toml    Python dependencies (managed with uv)
uv.lock           Locked Python dependency versions
```
 
## gRPC contract
 
Defined in `proto/federated.proto`, service `Coordinator`:
 
| RPC | Used by | Purpose |
|---|---|---|
| `RegisterParticipant` | CLI, participants | Register a participant |
| `CreateJob` | CLI | Create a job from a `TrainingConfig` and a participant list |
| `StartTraining` | CLI | Start a job |
| `GetTrainingStatus` | CLI | Job status, current round and global weights |
| `GetTrainingTask` | Participants | Fetch the task for the current round (`WAIT`, `TASK_READY`, `FINISHED`) |
| `SubmitTrainingResult` | Participants | Send updated weights, number of samples and loss |
 
A **job** is one federated training run: `num_rounds`, `local_epochs`, `learning_rate` and the list of participant ids. The training task itself is implemented locally by each participant.
 
## The learning task
 
Each participant fits a linear regression `y = w*x + b` on its own private data. The model is two numbers (`weights = [w, b]`).
 
- Data follows `y = 3x + 2 + noise`. Participant A holds 60 samples with x in [0, 0.5], participant B holds 140 samples with x in [0.5, 1].
- Each round, a participant starts from the global weights, runs `local_epochs` gradient descent epochs on its data, and returns the new weights, its sample count and its loss.
- The coordinator averages the weights, **weighted by the number of samples**:
  `w_global = sum(n_i * w_i) / sum(n_i)`
- With `5 rounds, 100 epochs, learning rate 0.5` the global model converges to about `w = 3.08, b = 1.93` (a centralized fit on all data gives `3.04, 1.98`), without any participant sharing its data.
Avoid learning rates of about 0.8 or higher: the training diverges.
 
The simple scenario from the assignment also works: participants with local results 10, 20 and 30 give a global average of 20.
 
## Requirements
 
- Python 3 and [uv](https://docs.astral.sh/uv/) (Python dependencies are declared in `pyproject.toml` and locked in `uv.lock`)
- Node.js 18+
## Installation
 
```bash
git clone https://github.com/oussama-sbaa1/Federated_Learning_Project.git
cd Federated_Learning_Project
 
uv sync
cd cli && npm install && cd ..
cd participants && npm install && cd ..
```
 
`node_modules` is not committed, so run `npm install` in each Node.js folder.
 
> **Do not run `pip install flwr numpy`.** Flower requires protobuf below version 7, so pip downgrades protobuf, and the generated gRPC code (which needs protobuf 7) then refuses to load. `uv sync` installs a compatible set of versions. Start the Python programs with `uv run ...`.
 
To regenerate the Python gRPC code after changing the proto:
 
```bash
uv run python -m grpc_tools.protoc -I proto --python_out=coordinator --grpc_python_out=coordinator proto/federated.proto
```
 
## Running the monolithic version
 
From the repository root:
 
```bash
uv run python -m monolithic.main
```
 
It prints the local results of participants A, B and C (10, 20 and 30), then a global model of 20 with status `COMPLETED`, which is the example from the assignment.
 
## Running the demo (distributed, single machine)
 
Open four terminals from the project root.
 
**1. Coordinator**
 
```bash
cd coordinator
uv run python server.py
```
 
**2. Participant A and 3. Participant B** (two separate terminals)
 
```bash
cd participants
node participant.js participant-A data_A.csv
node participant.js participant-B data_B.csv
```
 
Usage: `node participant.js <participant_id> <data_file_or_values> [coordinator_address]`
 
A participant registers itself when it starts. To register through the CLI instead (as in the demo scenario), start the participants with auto-registration disabled:
 
```powershell
$env:AUTO_REGISTER="false"        # PowerShell
# AUTO_REGISTER=false node ...    # Linux / macOS
node participant.js participant-A data_A.csv
```
 
To run the Python (Flower-based) participant instead, see [`participants/HOW_TO_RUN.md`](participants/HOW_TO_RUN.md).
 
**4. Management client**
 
```bash
cd cli
node client.js register participant-A      # only if AUTO_REGISTER=false
node client.js register participant-B
node client.js create 5 100 0.5 participant-A,participant-B
node client.js start job1
node client.js watch job1
```
 
Expected result: the status goes from `IN_PROGRESS` to `COMPLETED` and the final global weights are about `[3.08, 1.93]`. The coordinator terminal logs registrations and job events, and each participant terminal logs the tasks it received, its local training and the result it submitted.
 
## Management client reference
 
| Command | gRPC call | Description |
|---|---|---|
| `register <participant_id>` | `RegisterParticipant` | Register a participant |
| `create <rounds> <epochs> <lr> <id1,id2,...>` | `CreateJob` | Create a job, prints the `job_id` |
| `start <job_id>` | `StartTraining` | Start the job |
| `status <job_id>` | `GetTrainingStatus` | Print the status once |
| `watch <job_id>` | `GetTrainingStatus` | Poll until `COMPLETED` or `FAILED`, print final weights |
 
Environment variables for the CLI:
 
- `COORDINATOR_ADDR` coordinator address, default `localhost:50051`
- `PROTO_PATH` path to the proto file, default `../proto/federated.proto`
## Running on several machines
 
The coordinator listens on port `50051` on all interfaces. Participants and the CLI only need to reach it:
 
```bash
node participant.js participant-A data_A.csv 192.168.1.20:50051
```
 
Open TCP port 50051 in the firewall of the coordinator machine. For the CLI, set `COORDINATOR_ADDR`, for example `COORDINATOR_ADDR=192.168.1.20:50051 node client.js status job1`.
 
## Generating the datasets
 
The datasets `data_A.csv` and `data_B.csv` are included in `participants/`. To regenerate them, from the repository root:
 
```bash
uv run python ml-task/generate_data.py
```
 
By default it writes `data_A.csv` and `data_B.csv` into `participants/`.
 
## Tests
 
From the repository root:
 
```bash
uv run pytest coordinator/test_aggregation.py tests
```
 
This runs 20 tests: 10 for the coordinator (aggregation) and 10 for the monolithic version. If you do not use uv: `pip install pytest` then `python -m pytest coordinator/test_aggregation.py tests`.
 
`coordinator/test_client.py` is not an automated test: it is a manual client and needs the coordinator to be running.
 
## Documentation
 
The `docs/` folder contains the project deliverables:
 
- Architecture diagram: [`docs/architecture_diagram.png`](docs/architecture_diagram.png)
- Class diagram and mapping to the `.proto` messages
- Development workflow diagram
- Curated list of AI prompts
## Troubleshooting (Windows)
 
- If PowerShell refuses to run npm ("running scripts is disabled on this system"), use `npm.cmd` instead of `npm`.
- `Failed to bind to address [::]:50051` means another coordinator is still running, for example one left behind by `participants/test_integration.js`. Stop it before starting a new one.
 
