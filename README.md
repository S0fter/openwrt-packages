# S0fter OpenWrt package feed

Central OPKG feed for packages built by S0fter projects.

## Feed layout

The `all/` directory contains the feed index and IPK packages. Architecture-specific feeds can be added later if needed.

## Client setup

The feed URL and signing-key installation instructions will be added after the first successful publication.

## Publishing

Project workflows upload IPK packages to this repository. The central publishing workflow regenerates `Packages`, `Packages.gz`, and `Packages.sig` and publishes the feed through GitHub Pages.

Do not commit private signing keys or other secrets to this repository.
