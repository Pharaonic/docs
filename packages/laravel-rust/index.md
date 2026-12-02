---
action:
  label: All Packages
  href: route:packages.index

views: components.packages

breadcrumbs:
  - label: Home
    href: route:home
  - label: Packages
    href: route:packages.index
  - label: "{technology.name} Packages"

seo:
  title: "Laravel Rust Packages | Pharaonic"
  description: "Packages for Laravel Rust, the full-stack Rust framework from Laravel: {packageNames}. Rust crates, not PHP; documented and {stats.licenses}-licensed."
  keywords: "Laravel Rust packages, Laravel Rust crates, Rust web framework, crates.io, Pharaonic"
  author: Pharaonic
  images:
    - url:/assets/og-image.jpg
  openGraph:
    type: website
    siteName: Pharaonic
  twitter:
    card: summary_large_image

schema:
  "@type": CollectionPage
  name: "Laravel Rust Packages | Pharaonic"
  isPartOf:
    "@id": url:/#website
  publisher:
    "@id": url:/#organization
---
