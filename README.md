# ngap-proxy

Terminates NGAP/SCTP from a 5G AMF and multiplexes them down a ZMQ bus. Useful for a gNB simulator.

## Deployment Topology

```mermaid
flowchart LR
    AMF ---|NGAP/SCTP| ngap-proxy
    ngap-proxy ---|ZMQ| gNB/simulator
```

## Features TODO

- [ ] SCTP termination:
  - [ ] Uses `free5GC/sctp`
- [ ] NGAP message ASN1 parsing and handling
  - [ ] Uses `free5GC/ngap`
  - [ ] High-level event struct for each NGAP procedure
- [ ] ZMQ Message bus to gNB/simulator:
  - [ ] ZMQ DEALER socket for the server
  - [ ] MessagePack decoding/encoding of events
- [ ] Support for multiplexing multiple gNBs:
  - [ ] gNB ID registry
  - [ ] SCTP association pool
  - [ ] ZMQ envelope with gNB ID

## Project Structure

```
ngap-proxy/
├── cmd/
│   └── ngap-proxy/
│       └── main.go          # wires everything, starts the run loop
│
├── internal/
│   ├── config/
│   │   └── config.go        # AMF host:port, ZMQ bind addr
│   │
│   ├── gnbregistry/
│   │   └── registry.go      # {gnbId -> association handle}. Purely mechanical bookkeeping —
│   │                        # "does a socket exist for this ID," not "is this gNB in service"
│   │
│   ├── sctptransport/
│   │   ├── association.go   # wraps one sctp.SCTPConn: dial, read loop, write, PPID framing
│   │   ├── pool.go          # {gnbId -> *association}, dial/redial on explicit command only
│   │   └── reconnect.go     # reports "association up/down" as an EVENT upward — does not
│   │                        # decide what that means for the gNB, just relays the fact
│   │
│   ├── ngapcodec/
│   │   ├── build.go         # BuildXxx(ies) -> bytes, given fully-formed field values.
│   │   │                    # No defaults, no policy — every field comes from the caller.
│   │   ├── dispatch.go      # message.Parse + type switch -> flat internal event struct
│   │   └── plmn.go          # TS 23.003 BCD helpers
│   │
│   └── zmqbus/
│       ├── router.go        # single DEALER socket for the server, {gnbId,...} envelope
│       ├── envelope.go      # wire format
│       └── handlers.go      # dispatch table: inbound ZMQ command -> proxy action
│                            # (dial, send-procedure-X, close). Every action here is
│                            # something the gNB told it to do, never something it decided.
```

## License

This project is licensed under the GNU Lesser General Public License v3.0 (LGPL-3.0) or later. See the [LICENSE](LICENSE) file for details.
