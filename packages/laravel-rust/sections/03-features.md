---
view: components.packages.features
title: Built for How Laravel Rust Works
subtitle: The framework's own conventions, in Rust.
items:
  - icon: bolt
    title: One Provider to Register
    text: Each package exports a service provider you add in `src/app.rs`. Laravel Rust has no auto-discovery, so nothing loads that you didn't ask for.
  - icon: lock
    title: Configured from the Environment
    text: Settings come from environment variables with safe defaults; only values without one, such as credentials, are required.
  - icon: shield-check
    title: Framework Versions Stated
    text: Each package page lists the Laravel Rust versions its latest release supports, read from its Cargo.toml.
  - icon: package
    title: Logic in a Plain Crate
    text: What works without the framework lives in its own Rust crate, which the package depends on, so you can use it in any Rust project.
---
