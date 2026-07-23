# pod-to-host-interface

# Capturing Pod Network Traffic on the Correct Host Interface

## Overview

When troubleshooting container networking, validating encrypted communication, or capturing application traffic, it is important to capture packets on the correct network interface.

Each Kubernetes pod is connected to the host through a pair of virtual Ethernet (veth) interfaces:

- **Inside the pod:** `eth0`
- **On the host:** `vethXXXXXXX`

Traffic entering and leaving the pod passes through this host-side veth interface.

This guide explains how to:

1. Identify the worker node hosting a pod.
2. Find the pod's network namespace.
3. Map the pod's network interface to the corresponding host veth interface.
4. Capture packets on that interface.
5. Analyze the captured traffic.

---

# Prerequisites

- SSH access to the Kubernetes worker node
- `kubectl`
- `crictl`
- `nsenter`
- `tcpdump`
- `tshark` (optional but recommended)
- `jq` (recommended)

---

# Step 1 - Find the Worker Node

Identify where the pod is running.

```bash
kubectl get pods -o wide -A
```

Example:

```text
NAMESPACE     NAME                    IP            NODE
default       sample-app-xxxxx        10.42.2.12    worker-node-1
```

SSH into the corresponding worker node.

```bash
ssh user@worker-node-1
```

---

# Step 2 - Find the Pod Sandbox ID

On the worker node:

```bash
sudo crictl pods
```

Locate the desired pod.

Example:

```text
POD ID          NAME
d95ab285d144d   sample-app
```

---

# Step 3 - Get the Pod Network Namespace PID

Retrieve the network namespace PID.

```bash
sudo crictl inspectp <POD_SANDBOX_ID> | jq .info.pid
```

Example:

```text
134645
```

If `jq` is unavailable:

```bash
sudo crictl inspectp <POD_SANDBOX_ID> | grep '"pid":'
```

---

# Step 4 - Enter the Pod Network Namespace

Use the PID obtained above.

```bash
sudo nsenter -t <PID> -n ip a
```

Example:

```text
2: eth0@if15:
```

Notice:

```
eth0@if15
```

The important value is:

```
15
```

This is the interface index of the corresponding host interface.

---

# Step 5 - Find the Host veth Interface

Search for the interface index.

```bash
ip -o link | grep "^15:"
```

Example:

```text
15: vethf79b3f11@if2:
```

The host interface is:

```
vethf79b3f11
```

---

# Step 6 - Capture Traffic

Capture packets on the host-side veth.

```bash
sudo tcpdump -i vethf79b3f11 -nn -s0 -w capture.pcap
```

Options used:

| Option | Description |
|---------|-------------|
| `-i` | Interface |
| `-nn` | Disable hostname and port resolution |
| `-s0` | Capture full packet |
| `-w` | Write to pcap file |

Allow traffic to flow, then stop the capture with:

```
Ctrl+C
```

---

# Step 7 - Inspect the Capture

### Basic inspection

```bash
tcpdump -nn -r capture.pcap
```

---

### Using tshark

```bash
tshark -r capture.pcap
```

---

### Decode a Specific Port as TLS

If the application uses TLS on a non-standard port:

```bash
tshark -r capture.pcap -d tcp.port==<PORT>,tls
```

Example:

```bash
tshark -r capture.pcap -d tcp.port==8080,tls
```

---

# Typical Packet Flow

For a new TCP connection, a capture may look like:

```text
SYN
SYN, ACK
ACK
Client Hello
Server Hello
Application Data
Application Data
FIN
RST
```

This indicates:

1. TCP connection establishment
2. TLS handshake
3. Encrypted application traffic
4. Connection termination

---

# Mapping Summary

```
                 Kubernetes Pod

        +---------------------------+
        |                           |
        |       eth0@if15           |
        |                           |
        +-------------+-------------+
                      |
             Network Namespace
                      |
======================|======================
                      |
                Host Interface
              vethf79b3f11
                      |
                 Linux Bridge
                      |
                 Physical Network
```

---

# Useful Commands

## Find worker node

```bash
kubectl get pod -o wide
```

---

## List pod sandboxes

```bash
sudo crictl pods
```

---

## Get sandbox PID

```bash
sudo crictl inspectp <POD_ID> | jq .info.pid
```

---

## Enter network namespace

```bash
sudo nsenter -t <PID> -n ip a
```

---

## Find host veth

```bash
ip -o link | grep "^<INTERFACE_INDEX>:"
```

---

## Capture traffic

```bash
sudo tcpdump -i <HOST_VETH> -nn -s0 -w capture.pcap
```

---

## Read capture

```bash
tcpdump -nn -r capture.pcap
```

or

```bash
tshark -r capture.pcap
```

---

## Decode a Port as TLS

```bash
tshark -r capture.pcap -d tcp.port==<PORT>,tls
```

---

# Troubleshooting

## I don't know which worker node hosts the pod

```bash
kubectl get pods -o wide
```

---

## I cannot find the pod using crictl

Verify you are connected to the correct worker node.

---

## I don't have jq

Use:

```bash
sudo crictl inspectp <POD_ID> | grep '"pid":'
```

---

## I cannot find the host interface

Verify the interface index obtained from:

```bash
sudo nsenter -t <PID> -n ip a
```

Then search:

```bash
ip -o link | grep "^<INDEX>:"
```

---

## Capture shows no traffic

Verify:

- The application is generating network traffic.
- You are capturing on the correct host veth interface.
- The capture was started before the traffic occurred.

---

# Notes

- Every pod has its own network namespace.
- Every pod interface (`eth0`) is connected to a unique host-side `veth` interface.
- Capturing on the host-side veth provides visibility into all traffic entering and leaving that pod.
- This workflow is independent of any specific Kubernetes CNI plugin, service mesh, or application protocol and is broadly applicable to container networking investigations.
