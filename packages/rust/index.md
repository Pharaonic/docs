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
  title: "Rust Crates | Pharaonic"
  description: "Free, open-source Rust crates by Pharaonic: {packageNames}. Documented, {stats.licenses}-licensed, and added with one cargo add."
  keywords: "Rust crates, Rust libraries, crates.io, Cargo, Pharaonic"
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
  name: "Rust Crates | Pharaonic"
  isPartOf:
    "@id": url:/#website
  publisher:
    "@id": url:/#organization
---
