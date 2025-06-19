# What is nflux?

Nflux is an [`eBPF`](https://github.com/containerscrew/nflux/wiki/What-is-eBPF)-based tool that monitors `incoming/outgoing` traffic on a Linux system by
attaching a `TC (Traffic Control)` program using eBPF technology. It can be attached to both physical and virtual
interfaces, allowing us to obtain networking data at a very low level.