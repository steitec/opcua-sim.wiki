A static page that runs opcua-sim's device code in your browser, without installing anything.

> **The page is not online yet.** Until it is, run it yourself from a clone of the repository:
> `docker build -f web/Dockerfile -t opcua-sim-web . && docker run --rm -p 8080:80 opcua-sim-web`,
> then open <http://localhost:8080>.

![The demo: simulated devices next to a terminal](https://raw.githubusercontent.com/wiki/steitec/opcua-sim/images/demo-tour.png)

## What runs in the browser, and what does not

The devices, their behaviour, the faults and the alarm states are the real opcua-sim code, running
in [Pyodide](https://pyodide.org). **The OPC UA wire protocol is not.** A browser has no TCP sockets,
so your commands reach the devices directly, and the `tx` lines in the terminal name the service, not
the bytes. The page answers by the same rules as the server, but you cannot point a client at it.
To test a client, [install opcua-sim](Getting-started).

## What is on the page

- **Six devices**: a drive, a pressure transmitter, an oven, an energy meter, a PLC with the S7-1500
  layout and a bar code reader with the BCL 300 layout. The first four show their `DeviceHealth`.
- **Three servers** to switch between: the plant, the S7-1500 and the BCL 300, each with its own
  namespaces and node IDs.
- **A terminal**: `read`, `write`, `call`, `browse`, `namespaces`, `alarms`, `ack`, `refresh`,
  `inject`, `clear` and `help`.
- **A list of retained alarms** with an Acknowledge button.
- **A tour** of eight steps and **buttons that break things**.

## Things to try

1. Press **Set 30 Hz and start it**, then **Trip it**: `Start` now answers `BadInvalidState`, and the
   trip stays latched after you clear its cause until you call `Reset`.
2. Press **Broken sensor**: the value reads `null  [BadSensorFailure]`, the health goes to failure and
   the loop current to 3.6 mA.
3. Type `read pump.State`, `inject server drop_connections`, `inject pump overload`, then `refresh`.
   The alarm happened without a session, so you only learn about it through `ConditionRefresh`.
4. Press **Siemens: the quotes belong to the ID**: without the quotes the node does not exist.

The page sends nothing anywhere and loads nothing from other hosts. Its source is in
[`web/`](https://github.com/steitec/opcua-sim/tree/main/web).
