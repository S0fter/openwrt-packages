# S0fter OpenWrt package feed

Central package feed for IPK packages built by S0fter projects.

## OPKG feed

Use the feed directory matching the router's package architecture. Find it with:

```sh
opkg print-architecture
```

For example, for `aarch64_cortex-a53`:

```sh
wget https://s0fter.github.io/openwrt-packages/aarch64_cortex-a53/key-build.pub -O /tmp/key-build.pub
opkg-key add /tmp/key-build.pub
echo "src/gz s0fter https://s0fter.github.io/openwrt-packages/aarch64_cortex-a53" >> /etc/opkg/customfeeds.conf
opkg update
```

Replace `aarch64_cortex-a53` with the exact router architecture supported by this feed, such as `mips_24kc` or `mipsel_24kc`.

Each architecture-specific feed contains packages built for that architecture plus architecture-independent packages (`all` and `noarch`). The `all` directory contains only architecture-independent packages.

Then install packages by their package names, for example:

```sh
opkg install luci-app-tailscale-community
```

## Publishing

Project workflows upload built `.ipk` files to `packages/`. The central workflow reads each package's `Architecture` field, skips unsupported architectures (including x86), and regenerates the matching `Packages`, `Packages.gz`, and `Packages.sig` indexes. ARM and MIPS architecture feeds also include architecture-independent packages.

The repository secret `USIGN_KEY` contains the private signing key. Never commit or publish that key.

Additional projects can publish their IPK packages to this repository using a repository-scoped token with Contents read/write permission.
