# Fix networking for kind + MetalLB on macOS

## Goal

If you have a container network like a `kind` cluster running on `macOS`, you may encounter issues if you want to get `MetalLB` to work right. Let's find out how to fix this.

## Prerequisites

A `kind` `k8s` cluster running on `macOS`.

## The problem

When you try to configure an IP pool for `MetalLB` in `kind` running on `macOS`, and then try to use it for an *ingress*, the assigned IP address is often not reachable from the `macOS` host. Let's make this work.

## Solution

`MetalLB` in kind typically allocates IPs from a pool (example: 172.18.255.200-250). These IPs exist inside the `Docker` network, and your *Mac* needs routes to reach them. Without `docker-mac-net-connect`, you cannot reach those IPs from `macOS`.
Since `macOS` generally prefers IPv6 over IPv4, it may attempt IPv6 connections first, which can fail or hang depending on how `Docker`, `kind`, and the local network are configured (for example in dual-stack scenarios). To make host access predictable and stable, we configure `docker-mac-net-connect` to disable IPv6 route handling so that macOS uses IPv4 routes when communicating with services exposed through `MetalLB`.
Let's install `docker-mac-net-connect` first:
```sh
brew install chipmk/tap/docker-mac-net-connect
```
To configure `docker-mac-net-connect` to only use IPv4, we must first create a configuration directory:
```sh
mkdir -p ~/.config/docker-mac-net-connect
```
Now we can create the configuration file to disable IPv6:
```sh
cat > ~/.config/docker-mac-net-connect/config.yaml << EOF
disableIPv6: true
EOF
```
It is time to start `docker-mac-net-connect`. Let's run:
```sh
sudo brew services start chipmk/tap/docker-mac-net-connect
```
, to run it in the background.
Now we can check that it's running by calling:
```sh
sudo brew services list | grep docker-mac-net-connect
```
This should return something like:
```sh
docker-mac-net-connect started         root /Library/LaunchDaemons/homebrew.mxcl.docker-mac-net-connect.plist
```
Since we know that `kind`'s IPv4 subnet is usually 172.18.0.0/16, we can search for the route:
```sh
netstat -rn -f inet | grep 172.18
```
, which should return something like:
```sh
172.18             utun4              USc                 utun4
```

## Why this is macOS-specific

This issue primarily affects `macOS` because `Docker` does not run natively on the host. Instead, `Docker Desktop` runs containers inside a lightweight virtual machine. As a result, container networks (including the kind network) exist inside that VM rather than directly on the `macOS` network stack.
On Linux, `Docker` runs natively and container networks are integrated directly into the host’s networking stack using standard Linux bridge interfaces. When `MetalLB` assigns an IP address from its pool, the Linux host can typically route to that subnet without additional tooling.
On `macOS`, however, the host does not automatically have routes to `Docker`’s internal subnets. Tools like `docker-mac-net-connect` are required to create the necessary routing entries so that the `macOS` host can access IPs allocated by `MetalLB`.
Additionally, `macOS` networking behaviour (such as IPv6 address preference) can introduce connection delays or failures in certain dual-stack configurations. Disabling IPv6 route handling in `docker-mac-net-connect` helps ensure consistent IPv4-based connectivity from the host to services exposed via `MetalLB`.
Because of these architectural differences, this workaround is typically unnecessary on Linux systems.
