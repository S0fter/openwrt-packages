# S0fter OpenWrt package feed

Central package feed for IPK packages built by S0fter projects.

## OPKG feed

Feed URL:

`https://s0fter.github.io/openwrt-packages/all`

After the first successful publication, install the feed signing key and add the source on OpenWrt 24.10 and earlier:

```sh
wget https://s0fter.github.io/openwrt-packages/all/key-build.pub -O /tmp/key-build.pub
opkg-key add /tmp/key-build.pub
echo "src/gz s0fter https://s0fter.github.io/openwrt-packages/all" >> /etc/opkg/customfeeds.conf
opkg update
```

Then install packages by their package names, for example:

```sh
opkg install luci-app-tailscale-community
```

## Publishing

Project workflows upload built `.ipk` files to `packages/`. The central workflow regenerates `Packages`, `Packages.gz`, and `Packages.sig`, then publishes the feed through GitHub Pages.

The repository secret `USIGN_KEY` contains the private signing key. Never commit or publish that key.

Additional projects can publish their IPK packages to this repository using a repository-scoped token with Contents read/write permission.
