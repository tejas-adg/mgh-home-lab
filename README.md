# MGH Home Lab

**Project 02 · Violet Relay Studio · Architecture stage**

The MGH Home Lab is a private way to reach files and a workstation at MGH while away from home. A Raspberry Pi 4 provides the private route to storage. For interactive work, Sunshine on the workstation and Moonlight on the travel device add a separate desktop stream over the same private network.

## First milestone

- Reach a dedicated NAS share from a trusted device off the home Wi-Fi.
- Keep the NAS and its administration private. The workstation should not have to stay on just to serve files.
- Pair Moonlight locally, then test an ordinary desktop session over a real outside connection.

## Decisions and limits

Tailscale is the first connectivity trial. Self-hosted WireGuard is the alternative if MGH has a reachable endpoint. No NAS, tunnel, or streamer has been configured or tested by this repository yet.

## Project notes

- [Architecture, rollout, and acceptance tests](docs/Home-Lab-Plan.md)
- [Issues](../../issues) for real work items when implementation begins. The planned board has three statuses: **To Do**, **In Progress**, and **Done**. Create repository issues before adding work to the board, so items have issue numbers and can carry labels.

Use the MGH name in shared notes. Keep device addresses, credentials, pairing PINs, and real network diagrams out of Git.

