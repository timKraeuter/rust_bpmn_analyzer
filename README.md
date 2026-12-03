[![Core](https://github.com/timKraeuter/rust_bpmn_analyzer/actions/workflows/core.yml/badge.svg)](https://github.com/timKraeuter/rust_bpmn_analyzer/actions/workflows/core.yml)
[![CLI](https://github.com/timKraeuter/rust_bpmn_analyzer/actions/workflows/cli.yml/badge.svg)](https://github.com/timKraeuter/rust_bpmn_analyzer/actions/workflows/cli.yml)
[![Webserver](https://github.com/timKraeuter/rust_bpmn_analyzer/actions/workflows/webserver.yml/badge.svg)](https://github.com/timKraeuter/rust_bpmn_analyzer/actions/workflows/webserver.yml)
[![WASM](https://github.com/timKraeuter/rust_bpmn_analyzer/actions/workflows/wasm.yml/badge.svg)](https://github.com/timKraeuter/rust_bpmn_analyzer/actions/workflows/wasm.yml)
[![Docker Hub](https://img.shields.io/docker/pulls/tkra/rust_bpmn_analyzer)](https://hub.docker.com/r/tkra/rust_bpmn_analyzer)


[Benchmarks using Bencher🐰](https://bencher.dev/console/projects/rust-bpmn-analyzer/perf)

# BPMN Analyzer 2.0

This is an analyzer for BPMN models, i.e., a **BPMN-specific model checker** written in Rust. It can parse BPMN files and analyze them for
specific properties. The analyzer can detect deadlocks, livelocks, and other properties of
BPMN models.

The Analyzer is structured into four crates:
- `core`: The core functionality of the analyzer, i.e., analyzing BPMN models **(library)**.
- `cli`: A CLI application providing BPMN analysis **(binary)**.
- `webserver`: A web server providing BPMN analysis as a service **(binary)**.
- `wasm`: The WebAssembly crate provides bindings to web assembly to analyze BPMN models on the client-side in the browser.

# Core

This crate contains the core functionality of the analyzer.
See a detailed description on [my website](https://timkraeuter.com//rust-bpmn-analyzer/).

# CLI

This binary crate is a CLI application to analyze BPMN models.
The following command lists the available options:
```bash
cargo run -- -h
```
One can run the CLI application for a specific BPMN model and a set of properties like this:
```bash
cargo run -- -f benchmark_input/p10x01.bpmn -p safeness,option-to-complete,proper-completion,no-dead-activities
```

Build an optimized binary that can be used as shown above:
```bash
cargo build --release
```

## Continuous Benchmarking Setup

The Benchmark workflow authenticates with a Bencher project API key:

1. Sign in to the [Bencher Console](https://bencher.dev/console) with an account that has manage permission on the `rust-bpmn-analyzer` project, and create a project API key.
2. To avoid periodic expiry renewals, leave the key's time-to-live (TTL) unset. The [project key API documentation](https://bencher.dev/docs/api/projects/keys/) specifies a lifetime of over 128 years when TTL is omitted.
3. Copy the key immediately; Bencher only returns the plaintext key once.
4. In this GitHub repository, open **Settings > Secrets and variables > Actions > New repository secret**. Name it `BENCHER_API_KEY` and paste the key as its value.
5. Run the **Benchmark** workflow from the Actions tab. After confirming uploads succeed, remove the obsolete `BENCHER_API_TOKEN` secret and revoke the old token in Bencher.

Bencher installation and uploads are skipped when the secret is unavailable, including for pull requests from forks.
See the [Bencher GitHub Actions guide](https://bencher.dev/docs/how-to/github-actions/) for authentication details.

## Partial Order Reduction (POR) (experimental)

The analyzer supports **Partial Order Reduction** using ample sets to dramatically reduce the state space for models with independent parallel activities. This is especially effective for BPMN models with parallel gateways where branches don't communicate.

Enable POR with the `--por` flag:
```bash
cargo run -- -f benchmark_input/p17x01.bpmn -p safeness,option-to-complete,proper-completion,no-dead-activities --por
```

To see detailed reduction statistics, add `--por-stats`:
```bash
cargo run -- -f benchmark_input/p17x01.bpmn -p safeness,option-to-complete,proper-completion,no-dead-activities --por --por-stats
```

### Benchmark Results

Results for `p17x01.bpmn` (17 parallel branches with one task each):

| Metric | Without POR | With POR | Improvement |
|--------|-------------|----------|-------------|
| **Time** | 8.94s | 1.3ms | ~6,800x faster |
| **States** | 131,075 | 21 | ~6,200x fewer |
| **Transitions** | 1,114,115 | 20 | ~55,700x fewer |

The property verification result is identical: **Safeness is fulfilled**.

POR works best when:
- Models have parallel gateways with independent branches
- No message passing between parallel activities
- Branches don't share resources or synchronize until joining

Models containing error end events currently use full exploration, even with `--por`,
so that cancellation of parallel work cannot hide property violations.

### Properties Preserved by POR

| Property | Preserved? | Reason |
|----------|------------|--------|
| **Safeness** | Yes | Token counts are a state property. C1 (independence) ensures all reachable states are still reachable. If a state with unsafe token counts exists, POR will find it. |
| **Option to Complete** | Yes | This is what POR was designed for. C1 + C3 (cycle proviso) guarantee that if a deadlock state exists, it will be reached. |
| **Proper Completion** | Yes | End event execution counts are tracked in the state. Since all reachable states are preserved, any state where an end event executes multiple times will be found. |
| **No Dead Activities** | Yes | C1 guarantees that skipped transitions remain enabled and will be explored in successor states. Every activity that can execute will eventually be explored. The implementation fully expands when messages are involved, avoiding order-dependent enabling. |

# Webserver
This binary crate provides a web server with a web service to analyze BPMN models.
The webserver is available locally by running `main.rs`, using [docker](https://hub.docker.com/r/tkra/rust_bpmn_analyzer), or [online](https://rust-bpmn-analyzer.wittyrock-9d6a3c00.northeurope.azurecontainerapps.io).

The web server serves not only the analyzer but also a custom [BPMN editor](https://github.com/timKraeuter/bpmn-analyzer-js) to create BPMN models and get instantaneous feedback, counter examples, and quick fixes for the checked properties.
See a detailed description on [my website](https://timkraeuter.com//rust-bpmn-analyzer/).

## Docker

The webserver is available using [docker](https://hub.docker.com/r/tkra/rust_bpmn_analyzer).
Building the image is done using GitHub actions (see release.yml).

Pull the application image:
```bash
docker pull tkra/rust_bpmn_analyzer
```

Run the application image:
```bash
docker run -p 8080:8080 tkra/rust_bpmn_analyzer
```

# WASM
This crate provides wasm bindings to run BPMN analysis directly in the browser on the clients' machine.
A demo using the WASM bindings is available [here](https://timkraeuter.com/bpmn-analyzer-js/). 

Install wasm-pack using (see [documentation](https://developer.mozilla.org/en-US/docs/WebAssembly/Rust_to_Wasm)):

```bash
cargo install wasm-pack
```

Run the following command in the `./wasm` directory to cross-compile to WASM:
```bash
wasm-pack build --target web --out-dir ../../bpmn-analyzer-js/src/lib/analysis/wasm/generated
```

The output can be found in `../../bpmn-analyzer-js/src/lib/analysis/wasm/generated`.

# BPMN coverage

The analyzer supports the green BPMN elements. We follow the structure of
the [Camunda 8 documentation](https://docs.camunda.io/docs/components/modeler/bpmn/bpmn-coverage/).

## Participants

Multiple pools are supported. The Analyzer will start one process for each pool and then analyze the
given properties.

![Pool](./documentation/assets/bpmn-symbols/pool.svg)

## Subprocesses

Call Activities are handled as tasks, i.e., we assume they terminate after a certain time.

![Call activity](./documentation/assets/bpmn-symbols/call-activity.svg)
![Embedded subprocess](./documentation/assets/bpmn-symbols/embedded-subprocess.svg)
![Event subprocess](./documentation/assets/bpmn-symbols/event-subprocess.svg)
![Transactional subprocess](./documentation/assets/bpmn-symbols/transactional-subprocess.svg)

## Tasks

All tasks are handled identically except Send/Receive tasks, which send/receive messages.

![Service Task](./documentation/assets/bpmn-symbols/service-task.svg)
![User Task](./documentation/assets/bpmn-symbols/user-task.svg)
![Receive Task](./documentation/assets/bpmn-symbols/receive-task.svg)
![Send Task](./documentation/assets/bpmn-symbols/send-task.svg)
![Business Rule Task](./documentation/assets/bpmn-symbols/business-rule-task.svg)
![Script Task](./documentation/assets/bpmn-symbols/script-task.svg)
![Manual Task](./documentation/assets/bpmn-symbols/manual-task.svg)
![Undefined Task](./documentation/assets/bpmn-symbols/undefined-task.svg)
![Receive Task Instantiated](./documentation/assets/bpmn-symbols/receive-task-instantiated.svg)

## Gateways

![Exclusive Gateway](./documentation/assets/bpmn-symbols/exclusive-gateway.svg)
![Parallel Gateway](./documentation/assets/bpmn-symbols/parallel-gateway.svg)
![Event-based Gateway](./documentation/assets/bpmn-symbols/event-based-gateway.svg)
![Inclusive Gateway](./documentation/assets/bpmn-symbols/inclusive-gateway.svg)
![Complex Gateway](./documentation/assets/bpmn-symbols/complex-gateway.svg)

## Markers, Data & Artifacts

Markers, data, and artifacts are ignored.

## Events

Error end events are supported at the top level of a process.
[BPMN 2.0.2, §10.5.3, Table 10.88](https://www.omg.org/spec/BPMN/2.0.2/PDF#page=276)
leaves unhandled-error behavior to the engine and identifies process-instance termination
as a common policy. The analyzer uses that policy: an uncaught error removes all tokens
in the **throwing instance** and records the end event execution. Other instances of the
same process, other participants, and messages already sent remain unchanged. Termination
is instance-local (§13.5.6); error references/codes do not affect this unhandled-error policy.
The state-space tests cover cancellation of parallel work, non-synchronizing incoming
flows, concurrent instances, and message delivery before and after cancellation, with and
without POR.
Error boundary events, error event subprocesses, and error end events inside subprocesses
remain unsupported and are reported as unsupported BPMN elements.

<table>
  <thead>
      <tr>
        <th>Type</th>
        <th colspan="3">Start</th>
        <th colspan="4">Intermediate</th>
        <th>End</th>
      </tr>
      <tr>
        <th></th>
        <th>Normal</th>
        <th>Event Subprocess</th>
        <th>Event Subprocess non-interrupting</th>
        <th>Catch</th>
        <th>Boundary</th>
        <th>Boundary non-interrupting</th>
        <th>Throw</th>
        <th></th>
      </tr>
  </thead>
  <tbody>
    <tr>
        <td>
            None
        </td>
        <td>
            <img src="./documentation/assets/bpmn-symbols/none-start-event.svg" alt="none start event" />
        </td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td>
            <img src="./documentation/assets/bpmn-symbols/none-throw-event.svg" alt="none throw event"/>
        </td>
        <td>
            <img src="./documentation/assets/bpmn-symbols/none-end-event.svg" alt="none end event"/>
        </td>
    </tr>
    <tr>
        <td>
            Message
        </td>
        <td>
            <img src="./documentation/assets/bpmn-symbols/message-start-event.svg" alt="message start event"/>
        </td>
        <td>
            <img src="./documentation/assets/bpmn-symbols/message-event-subprocess.svg" alt="message event subprocess"/>
        </td>
        <td>
            <img src="./documentation/assets/bpmn-symbols/message-event-subprocess-non-interrupting.svg" alt="message event subprocess non-interrupting"/>
        </td>
        <td>
            <img src="./documentation/assets/bpmn-symbols/message-catch-event.svg" alt="message catch event"/>
        </td>
        <td>
            <img src="./documentation/assets/bpmn-symbols/message-boundary-event.svg" alt="message boundary event"/>
        </td>
        <td>
            <img src="./documentation/assets/bpmn-symbols/message-boundary-event-non-interrupting.svg" alt="message boundary event non-interrupting"/>
        </td>
        <td>
            <img src="./documentation/assets/bpmn-symbols/message-throw-event.svg" alt="message throw event"/>
        </td>
        <td>
            <img src="./documentation/assets/bpmn-symbols/message-end-event.svg" alt="message end event"/>
        </td>
    </tr>
    <tr>
        <td>
            Timer
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/timer-start-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/timer-event-subprocess.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/timer-event-subprocess-non-interrupting.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/timer-catch-event.svg"/>
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/timer-boundary-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/timer-boundary-event-non-interrupting.svg" />
        </td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>
            Error
        </td>
        <td></td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/error-event-subprocess.svg" />
        </td>
        <td></td>
        <td></td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/error-boundary-event.svg" />
        </td>
        <td></td>
        <td></td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/error-end-event.svg" />
        </td>
    </tr>
    <tr>
        <td>
            Signal
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/signal-start-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/signal-event-subprocess.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/signal-event-subprocess-non-interrupting.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/signal-catch-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/signal-boundary-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/signal-boundary-event-non-interrupting.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/signal-throw-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/signal-end-event.svg" />
        </td>
    </tr>
    <tr>
        <td>
            Conditional
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/conditional-start-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/conditional-event-subprocess.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/conditional-event-subprocess-non-interrupting.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/conditional-catch-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/conditional-boundary-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/conditional-boundary-event-non-interrupting.svg" />
        </td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>
            Escalation
        </td>
        <td></td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/escalation-event-subprocess.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/escalation-event-subprocess-non-interrupting.svg" />
        </td>
        <td></td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/escalation-boundary-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/escalation-boundary-event-non-interrupting.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/escalation-throw-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/escalation-end-event.svg" />
        </td>
    </tr>
    <tr>
        <td>
            Compensation
        </td>
        <td></td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/compensation-event-subprocess.svg" />
        </td>
        <td></td>
        <td></td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/compensation-boundary-event.svg" />
        </td>
        <td></td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/compensation-throw-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/compensation-end-event.svg" />
        </td>
    </tr>
    <tr>
        <td>
            Cancel
        </td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/cancel-boundary-event.svg" />
        </td>
        <td></td>
        <td></td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/cancel-end-event.svg" />
        </td>
    </tr>
    <tr>
        <td>
            Terminate
        </td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/termination-end-event.svg" />
        </td>
    </tr>
    <tr>
        <td>
            Link
        </td>
        <td></td>
        <td></td>
        <td></td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/link-catch-event.svg"/>
        </td>
        <td></td>
        <td></td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/link-throw-event.svg"/>
        </td>
        <td></td>
    </tr>
    <tr>
        <td>
            Multiple
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/multiple-start-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/multiple-event-subprocess.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/multiple-boundary-event-non-interrupting.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/multiple-catch-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/multiple-boundary-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/multiple-boundary-event-non-interrupting.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/multiple-throw-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/multiple-end-event.svg" />
        </td>
    </tr>
    <tr>
        <td>
            Multiple Parallel
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/multiple-parallel-start-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/multiple-parallel-event-subprocess.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/multiple-parallel-boundary-event-non-interrupting.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/multiple-parallel-catch-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/multiple-parallel-boundary-event.svg" />
        </td>
        <td>
            <img alt="" src="./documentation/assets/bpmn-symbols/multiple-parallel-boundary-event-non-interrupting.svg" />
        </td>
        <td></td>
        <td></td>
    </tr>

  </tbody>
</table>
