---
view: components.packages.quick-start
title: Add a Package
subtitle: Add the crate, then register its service provider.
label: Terminal
code: |
  # 1. Add the package
  cargo add pharaonic-laravel-<name>

  # 2. Register its service provider in src/app.rs
  #    providers.add(pharaonic_laravel_<name>::<Name>ServiceProvider)

  # 3. Set its environment variables (see the package's docs)
---
