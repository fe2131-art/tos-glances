# Glances for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Glances](https://github.com/nicolargo/glances)
— a live system monitor showing CPU, memory, load
and processes in a web dashboard with a REST API —
for TerraMaster NAS devices running TOS 7.0+.

Single container, no external database, stateless.
Packaged from the official Glances container image,
`nicolargo/glances:5.0.0.1` (amd64 + arm64).

## License

Glances is licensed under the **LGPL-3.0**;
see `upstream-LICENSE.txt`.

## First run

No setup and no login: open the app and the
dashboard shows the NAS itself. The package shares
the host PID namespace (`pid: host`, as in
upstream's own web-server example) so the process
list describes the NAS; no privileged mode, host
networking, devices or Docker socket are used, so
the network and filesystem views show the container
only. Nothing is stored. Anyone on your network can
view system information, including the host process
list, over unencrypted HTTP: use it only on a
trusted LAN and never expose it to the internet.
The first download is about 49 MB.

## Package contents

The submitted package
(`glances-fe2131art.tar.gz`, one per architecture)
contains `config.ini`, `docker-compose.yml`,
`glances-fe2131art.lang` and
`glances-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
release assets.
