<div align="center">

<img src="snap/gui/sping.png" alt="Sping logo" width="128" />

# Sping

**Monitor ping latency, loss and connection quality**

[![sping](https://snapcraft.io/sping/badge.svg)](https://snapcraft.io/sping)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Sping](https://github.com/LambdaBytes/sping), a terminal tool for measuring network latency and packet loss.

</div>

---

## Getting Started

<a href="https://snapcraft.io/sping"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install sping
```

Use a TCP probe or connect the read-only network diagnostics interface.

```bash
sping example.com --tcp 443 -c 4
sudo snap connect sping:network-observe
```

## Configure

There are no `snap set` options.

## Limitations

ICMP under an unprivileged account depends on the host's ping group configuration. Use a TCP probe on systems where ICMP is unavailable. The interface connection permits network observation; it does not grant the process host capabilities.

## Build

```bash
git clone https://github.com/sidalit/sping-snap.git
cd sping-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/sping-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/LambdaBytes/sping/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/sping-snap/blob/main/LICENSE).
