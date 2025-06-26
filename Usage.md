<!-- START OF TOC !DO NOT EDIT THIS CONTENT MANUALLY-->
**Table of Contents**  *generated with [mtoc](https://github.com/containerscrew/mtoc)*
- [Usage](#usage)
  - [Changing default interface](#changing-default-interface)
  - [Sniffing (only) egress traffic](#sniffing-only-egress-traffic)
  - [Sniffing (only) ingress traffic](#sniffing-only-ingress-traffic)
  - [Packet logging](#packet-logging)
  - [Listen specific port](#listen-specific-port)
  - [Exclude ports from the log](#exclude-ports-from-the-log)
  - [Available procotols](#available-procotols)
  - [Enable timestamp in log output](#enable-timestamp-in-log-output)
  - [Redirect nflux log to a file](#redirect-nflux-log-to-a-file)
    - [Sniffing dropped packets](#sniffing-dropped-packets)
  - [Examples](#examples)
<!-- END OF TOC -->

# Usage

Global flags:

```shell
sudo nflux --help
sudo nflux [command] --log-level warn
sudo nflux [command] --log-format json
sudo nflux [command] --with-timer
```

Then:

```shell
sudo nflux [command] --flags
```

By default, everything is enabled. Which means:

- Egress traffic
- Ingress traffic
- UDP/TCP/ICMP protocols
- Full packet logging

Let's see in the following sections how to customize `nflux`.

## Changing default interface

_The program automatically detects your default iface._

```shell
sudo nflux traffic-control -i eth0
```

## Sniffing (only) egress traffic

```shell
sudo nflux traffic-control --disable-ingress
```

## Sniffing (only) ingress traffic

```shell
sudo nflux traffic-control --disable-egress
```

## Packet logging

By default `nflux` will log **all packets** (egress/ingress) entering the NIC (Network Interface or virtual interface (
like tun0)). If you use `--disable-full-log`, you can use `--log-interval` to set the time interval in which the same
`ip->port` connection will be logged.

For example:

```shell
ping 1.1.1.1
```

Every packet of type `icmp` to the ip `1.1.1.1` will be logged in the terminal.

Or:

```shell
curl http://external-ip
```

So, if you don't want to log every packet, you can should run the command:

```shell
sudo nflux traffic-control --disable-full-log # default to 5 seconds
```

Or you can also change the `--log-interval`:

```shell
sudo nflux traffic-control --disable-full-log --log-inveral 3 # every 3 seconds
```

## Listen specific port

Example, only listening port `3306`:

```shell
sudo nflux traffic-control --listen-port 3306
```

## Exclude ports from the log

```shell
sudo nflux traffic-control --exclude-ports 22,443
```

## Available procotols

`UDP/TCP/ICMP` available by default.

To disable protocols like `udp`, `icmp`, `tcp`:

```shell
sudo nflux traffic-control --disable-udp
sudo nflux traffic-control --disable-icmp
sudo nflux traffic-control --disable-tcp
```

## Enable timestamp in log output

```shell
sufo nflux traffic-control --disable-ingress --with-timer
```

> Timestamp is disabled in the logger by default for brevity

## Redirect nflux log to a file

`nflux` doesn't have the ability to redirect logs to a file, because it's designed to work in a container (
stdout/stderr). However, you can do something like this:

```shell
sudo nflux traffic-control --disable-ingress --disable-full-log --log-format json --log-interval 10 > /tmp/nflux.log 2>&1
```

Then, in other terminal:

```shell
tail -f /tmp/nflux.log
```

Parse `dst_ip` using `jq`:

```shell
cat /tmp/nflux.log | jq -r '.dst_ip'
jq -r '.dst_ip' /tmp/nflux.log | sort | uniq
```

Interactive:

```shell
tail -f /tmp/nflux.log | jq -r '.dst_ip'
```

### Sniffing dropped packets

```shell
sudo nflux dropped-pkt
```

## Examples

```shell
sudo nflux traffic-control --disable-full-log --log-interval 10 --exclude-ports 22 --disable-udp --with-timer
sudo nflux traffic-control --disable-egress --with-timer
sudo nflux traffic-control --disable-egress --listen-port 3306
sudo nflux trafic-control --disable-ingress --disable-full-log --log-format json --log-interval 10 > /tmp/nflux.log 2>&1
```
