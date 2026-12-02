---
view: components.packages.hero
badge: "Open Source, {stats.licenses} Licensed"
title: "{technology.name}"
highlight: Crates
buttons:
  - label: Browse Rust Crates
    href: "#catalog"
    style: primary
    icon: arrow-down
  - label: Laravel Rust Packages
    href: url:/packages/laravel-rust
    style: ghost
    icon: arrow-right
tiles:
  - key: packages
    label: Crates
  - value: "{stats.licenses}"
    label: Licenses
  - key: stars
    label: GitHub stars
  - key: downloads
    label: Downloads
---

Framework-free crates on crates.io. Each declares the oldest Rust version it supports (its `rust-version`) and is tested on it and on the current stable release, and all are free under {stats.licenseText}.
