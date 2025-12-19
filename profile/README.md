![OffsetWP Hook](https://raw.githubusercontent.com/offsetwp/offsetwp.github.io/refs/heads/main/public/common/cover/cover-offsetwp-light.png#gh-light-mode-only)
![OffsetWP Hook](https://raw.githubusercontent.com/offsetwp/offsetwp.github.io/refs/heads/main/public/common/cover/cover-offsetwp-dark.png#gh-dark-mode-only)

<h2 align="center">
    <strong>A modern PHP foundation for WordPress</strong>
</h2>
<br/>

OffsetWP is an open‑source initiative that brings modern PHP development practices to WordPress.

WordPress is a powerful and flexible platform, used by millions of projects worldwide. However, its historical architecture was not designed for today’s requirements: typed codebases, testable architectures, dependency injection, modularity, or long‑term maintainability.

OffsetWP exists to bridge that gap — without replacing WordPress, and without locking developers into a monolithic framework.

## Why OffsetWP exists

WordPress is often criticized for reasons that are not inherent to the platform itself, but rather to how it is commonly used:

- Global state and tightly coupled code
- Limited support for modern PHP patterns
- Difficult testability
- Hard dependency management
- Monolithic tools that evolve slowly

As a result, many CTOs and engineering teams avoid WordPress for complex or long‑living products.

OffsetWP takes a different approach.

Instead of rewriting WordPress or abstracting it away, OffsetWP **adds a modern, optional foundation on top of it**, allowing teams to:

- Keep WordPress as the CMS
- Adopt modern PHP tooling
- Scale architecture progressively
- Stay in control of their dependencies

## The OffsetWP philosophy

OffsetWP is built on a few strong principles:

### Modular by design

OffsetWP is not a single framework. It is a collection of independent, decoupled packages.

You can use one package, several, or all of them — and replace any part when needed.

### Composer‑first

Everything is installed and managed via Composer:

- WordPress core
- Plugins and themes (via WPackagist or custom repositories)
- OffsetWP packages
- Third‑party PHP libraries

This enables reproducible builds, proper versioning, and clean dependency management.

### No lock‑in

OffsetWP does not force:

- a specific templating engine
- a fixed project structure
- a closed ecosystem

Rendering engines (like Twig), containers, and services can evolve independently.
You decide when to upgrade.

### Aligned with the PHP ecosystem

OffsetWP embraces proven tools and ideas from the PHP ecosystem, including inspirations from:

- Laravel
- Symfony
- PHP‑FIG standards
- Modern DevOps workflows (Docker, CI, etc.)

## Getting started

Documentation and installation guides will be provided in each package repository.

For now, start by exploring the available packages and the project philosophy.

## License

OffsetWP packages are released under open‑source licenses. See individual repositories for details.
