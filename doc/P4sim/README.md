<!--
SPDX-FileCopyrightText: 2026 Vineet Goel

SPDX-License-Identifier: Apache-2.0
-->

# P4sim: P4 programs in the ns-3 network simulator

[P4sim](https://github.com/RoboNets-Dresden/p4sim) runs P4 programs in the [ns-3 network simulator](https://www.nsnam.org/). Its switches execute their P4 program on [BMv2](https://github.com/p4lang/behavioral-model), the behavioral model that the exercises of this repository use, while ns-3 provides the network, the traffic and the time. Mininet runs BMv2 switches in real time; P4sim runs them in simulated time, so the size of the network and its link rates are not limited by how fast the computer forwards packets.

This page shows how to install P4sim and how to run the exercises of this repository in it. The [P4sim repository](https://github.com/RoboNets-Dresden/p4sim) has the reference documentation.

## What P4sim offers

* **BMv2 behaviour**: P4 programs written for BMv2 run unchanged, for v1model, PSA and PNA, and so do their flow-table files (commands of `simple_switch_CLI`, `psa_switch_CLI` or `bm_CLI`).
* **ns-3 integration**: topology, traffic and timing come from ns-3 (ns-3.39 to ns-3.49), so P4sim combines with ns-3's TCP, applications, traces and other modules.
* **Timing and queues**: links serialise every frame at their data rate. A v1model switch has BMv2's eight priority queues per port, PIFOs, or a traffic manager with virtual output queues, and its P4 program sees the queue depth and the time in the queue, for ECN, AQM such as RED and CoDel, or in-band telemetry. P4sim's [switch documentation](https://github.com/RoboNets-Dresden/p4sim/blob/main/doc/switch.md) has what PSA and PNA switches support.
* **Control plane**: flow-table files at start-up; during the simulation, a controller changes tables, counters, meters and registers, learns from `digest()` records and swaps the P4 program.
* **Debugging in simulated time**: a breakpoint in a debugger stops the whole network, and nothing in it moves on while you look. BMv2's log follows every packet through the pipeline, and pcap files show the frames. The same seed and run number give the same results, except with MPI and for direct meters of a BMv2 without P4sim's meter clock patch.
* **Scale**: large networks and high traffic rates, also in several threads with [Unison for ns-3](https://github.com/NASA-NJU/UNISON-for-ns-3) or in several MPI processes.

## Install

P4sim is an ns-3 module: it lives in `contrib/p4sim` of an ns-3 tree. Its install script sets it up on Ubuntu 24.04 or 26.04, also in WSL2, in about 6 minutes on 16 cores:

```bash
sudo apt update && sudo apt install -y git
mkdir -p ~/workdir && cd ~/workdir
git clone --depth 1 -b ns-3.39 https://github.com/nsnam/ns-3-dev-git.git ns3.39
git clone https://github.com/RoboNets-Dresden/p4sim.git ns3.39/contrib/p4sim
ns3.39/contrib/p4sim/install.sh
```

The script asks for your sudo password, installs the Ubuntu packages and p4c, builds BMv2 1.15.9 into `/usr/local`, and builds and tests ns-3 with P4sim. If a BMv2 is installed in `/usr/local` already, for example by this repository's [install script](../../vm-ubuntu-24.04/README.md), it uses that one, and the script tells what such a BMv2 lacks; `BMV2_REBUILD=1` builds BMv2 1.15.9 instead. These commands use ns-3.39, the oldest supported release; P4sim's CI also tests ns-3.49, the newest. For ns-3.49, replace `ns-3.39` and `ns3.39` by `ns-3.49` and `ns3.49`. P4sim's [installation guide](https://github.com/RoboNets-Dresden/p4sim/blob/main/doc/installation.md) has the details and the other ways, and [Docker](https://github.com/RoboNets-Dresden/p4sim/blob/main/doc/docker.md) runs P4sim without installing anything.

Then run the first example and a test suite:

```bash
cd ~/workdir/ns3.39
./ns3 run p4-hello
./test.py -s p4-packet
```

[Getting started](https://github.com/RoboNets-Dresden/p4sim/blob/main/doc/getting-started.md) continues from there: change the flow table and the P4 program of `p4-hello`, then write your own simulation.

## The exercises in P4sim

Most exercises have an example in P4sim. Every example checks its result: it prints `[PASS]` or `[FAIL]` for each check.

| Exercise | P4sim example | P4 program |
|---|---|---|
| `basic` | `p4-basic-example` | the solution, adapted (\*) |
| `basic_tunnel` | `p4-basic-tunnel` | the solution, adapted (\*); the tunnel EtherType is 0xDC instead of 0x1212 |
| `calc` | `p4-calc` | the solution, unchanged |
| `ecn` | `p4-ecn` | the solution, unchanged, with the exercise's network and table entries |
| `firewall` | `p4-firewall` | the solution, adapted (\*) |
| `flowcache` | – | needs PacketIn/PacketOut and idle timeouts of table entries, which P4sim does not have |
| `link_monitor` | `p4-link-monitoring` | the solution, adapted (\*) |
| `load_balance` | `p4-spine-leaf-topo` | the solution, adapted (\*), in a spine-leaf network |
| `mri` | `p4-mri` | the solution, unchanged, with the exercise's network and table entries |
| `multicast` | `p4-multicast` | the solution, unchanged, with the exercise's network and the table entries of its solution |
| `p4runtime` | `p4-basic-controller` | P4sim has no P4Runtime server: a controller in the simulation changes the tables |
| `qos` | `p4-queue-test`, `p4-voq-fabric-priority` | a program of its own, with priority queues instead of the exercise's DSCP marking |
| `source_routing` | `p4-source-routing` | the solution |

(\*) The program also forwards ARP, and its IPv4 table uses exact instead of longest-prefix matching, in some examples under another name, so the exercise's runtime files do not fit it; the example has flow tables of its own.

```bash
cd ~/workdir/ns3.39
./ns3 run p4-ecn
```

### Your own solution

`p4-ecn`, `p4-mri` and `p4-multicast` run their checks on your own solution of the exercise. Only the P4 program is yours: the network and the table entries are those of the table above, so changes to the exercise's runtime files are not used. Put your program into a folder of `scratch/`; the build compiles it. For example, with this repository in `~/tutorials`:

```bash
cd ~/workdir/ns3.39
mkdir -p scratch/ecn && cp ~/tutorials/exercises/ecn/ecn.p4 scratch/ecn/
./ns3 run "p4-ecn --json=scratch/ecn/ecn.json"
```

The checks show what is missing: the `ecn.p4` of the exercise, which marks nothing, gives `[FAIL] 0 packets were marked with ECN 3 while the queue was long`.

### From Mininet to ns-3

* **Network**: the ns-3 script builds the network, in C++ or from a topology file, instead of `topology.json`.
* **Ports** count from 0, in the order in which the script connects them: if it connects them in the exercise's order, port n of the exercise is port n-1.
* **Table entries**: each switch has a flow-table file of `simple_switch_CLI` commands, which it runs when it starts, instead of `s1-runtime.json`. An entry of a runtime file becomes a line such as `table_add MyIngress.ipv4_lpm MyIngress.ipv4_forward 10.0.2.0/24 => 08:00:00:00:02:00 2`.
* **Hosts** send with ns-3 applications such as `OnOffApplication` and `UdpEchoClient`, or with frames built in the script, instead of `send.py`, `iperf` and `ping`.
* **Time**: the simulation runs in simulated time, so queues, marks and records do not depend on the speed of the computer, and a run with the same seed repeats them. In `ecn` and `mri`, the congestion starts at a fixed time of the simulation.

P4sim's [tutorials page](https://github.com/RoboNets-Dresden/p4sim/blob/main/doc/tutorials.md) has the details.

## More examples

P4sim has more than 40 [examples](https://github.com/RoboNets-Dresden/p4sim/blob/main/doc/examples.md), among them:

| Topic | Examples |
|---|---|
| Architectures | `p4-v1model-ipv4-forwarding`, `p4-psa-ipv4-forwarding`, `p4-pna-ipv4-forwarding`; PSA externs in `p4-psa-meter` and `p4-psa-ecmp` |
| Control plane | `p4-basic-controller` (flow entries changed during the simulation), `p4-l2-learning` (tables filled from digests) |
| Queues and congestion | `p4-priority-queues`, `p4-latency`, `p4-codel`, `p4-red`, `p4-int` |
| Scheduling | `p4-pifo-stfq`, `p4-pifo-hpfq`, `p4-pifo-shaping` and other PIFO examples, where the P4 program computes the ranks |
| Networks and scale | `p4-spine-leaf-topo`, `p4-topo-fattree`, `p4-benchmark`; `p4-multithread` (Unison) and `p4-mpi` (MPI) |

The [artifact of the ICNS3 2025 paper](https://github.com/HapCommSys/p4sim-artifact-icns3) has the parameters, results, plots and pcaps of several examples.

## Publications and credits

- Mingyu Ma, Giang T. Nguyen. **"P4sim: Programming Protocol-independent Packet Processors in ns-3."** 2025. [[ACM DL]](https://dl.acm.org/doi/10.1145/3747204.3747210) [[arXiv]](https://arxiv.org/abs/2503.17554)
- **Maintainer**: [Mingyu Ma](mailto:mingyu.ma@tu-dresden.de)
- **Contributors**: thanks to [GSoC 2025 and 2026](https://summerofcode.withgoogle.com/) and [Davide](mailto:d.scano89@gmail.com) for their support, and to the contributor [Vineet](https://github.com/Vineet1101).

Questions and bug reports go to the [issues of the P4sim repository](https://github.com/RoboNets-Dresden/p4sim/issues).
