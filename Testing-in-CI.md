Two ways to get simulated devices into automated tests: the **pytest plugin**, or **`opcua-sim serve`
as a background process** for any language and test runner.

## pytest plugin

`pip install opcua-sim` registers two fixtures. They start a new bench on free ports for every test and
stop it afterwards, so tests cannot leak device state into each other. Starting a server takes about a
second, because asyncua loads the whole standard address space.

```python
import asyncio

import pytest
from asyncua import Client, ua


def read_speed(url):                      # stands for your code
    async def go():
        async with Client(url, timeout=2) as client:
            idx = await client.get_namespace_index("urn:steitec:opcua-sim")
            return await client.get_node(ua.NodeId("drive.Speed", idx)).read_value()
    return asyncio.run(go())


def test_reads_the_speed(opcua_bench):
    assert read_speed(opcua_bench.url) == 0


def test_notices_a_device_failure(opcua_bench):
    opcua_bench.inject("drive", "bad_status", variable="Speed", status="BadDeviceFailure")
    with pytest.raises(ua.uaerrors.BadDeviceFailure):
        read_speed(opcua_bench.url)
```

`opcua_bench` is one `drive` unless you choose a bench with `--opcua-bench FILE` or the ini key
`opcua_bench`. For several servers or a specific profile, use the factory:

```python
def test_two_servers(opcua_bench_factory):
    plc = opcua_bench_factory("siemens-s7-1500")                 # a bundled profile
    plant = opcua_bench_factory({"devices": [                    # or a dict, or a bench file
        {"name": "oven", "profile": "temperature-controller"}]})
    assert plc.url != plant.url
```

The bench API is `url`, `port`, `control_port`, `inject`, `clear`, `set`, `get`, `status` and `wait_restarted`.

## GitHub Actions

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.13"
      - run: pip install opcua-sim pytest
      - run: pytest
```

## As a service container

For a client that is not written in Python, run the Docker image as a service. It serves the
demo plant (`oven`, `pump`, `tank_pressure`, `meter`) on an endpoint without security and one with
Basic256Sha256 SignAndEncrypt:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      opcua:
        image: ghcr.io/steitec/opcua-sim:0.2.1
        ports:
          - 4840:4840
          - 127.0.0.1:4841:4841
    steps:
      - uses: actions/checkout@v7
      - run: ./run-my-system-tests                  # connects to opc.tcp://localhost:4840
```

The image has a health check, so the first step only starts once the server answers; no waiting
loop needed. A service container cannot get other arguments or files from the checkout, because it
starts before the first step. Configure it with `env:` instead:

| Variable | Default in the image | |
|---|---|---|
| `OPCUA_SIM_ENDPOINT_HOST` | `localhost` | host name in the endpoint URL and the certificate; set it to `opcua` when the job itself runs in a container |
| `OPCUA_SIM_CERTIFICATE_DIR` | `/certs` | where the server keeps its certificate; new for every container |

Many clients connect to the endpoint URL the server reports, not to the one you configured, so
publish port 4840 as 4840. Both ways, on the runner and in a container, run after every release in
[`service-container.yml`](https://github.com/steitec/opcua-sim/blob/main/.github/workflows/service-container.yml).
Faults go through the control channel on port 4841, with the JSON line
below or with `pip install opcua-sim` and `opcua-sim inject pump trip`.

## As a background process

For tests in another language, or a system test against a built application:

```bash
pip install opcua-sim
opcua-sim serve --bench plant.yaml --port 4840 --control-port 4841 &
sleep 3                                          # the server takes about a second to start
./run-my-system-tests                            # connects to opc.tcp://127.0.0.1:4840
opcua-sim inject pump trip code=4                # from a script, or the JSON below
```

The control channel is one JSON object per line on the control port, so any language can inject faults:

```bash
echo '{"target": "pump", "inject": "trip", "params": {"code": 4}}' | nc -q1 127.0.0.1 4841
```

```json
{"ok": true}
```

The control channel has no authentication. It listens on loopback unless the bench binds to all interfaces.

## On Windows

A client's connection may still be closing when an event loop ends, and asyncio's proactor then warns
about it. If your pytest turns warnings into errors, this fails tests that passed. opcua-sim's own CI
runs on Windows with `-p no:unraisableexception` for that reason. Linux and macOS are not affected.
