# [Infima](https://infima.dev/) &middot; [![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/facebookincubator/infima/blob/main/LICENSE) [![npm version](https://img.shields.io/npm/v/infima.svg?style=flat)](https://www.npmjs.com/package/infima)

> [!WARNING]
>
> **This repository is archived. It will not receive any update or new npm release.**
>
> Infima was meant to be a general-purpose CSS framework, but it has always been tightly coupled to Docusaurus and never gained traction elsewhere.
>
> It is now an implementation detail of the Docusaurus classic theme, internalized into the [Docusaurus monorepo](https://github.com/meta/docusaurus/tree/main/packages/docusaurus-infima) for Docusaurus v4.
>
> - Documentation: https://docusaurus.io/infima
> - Issues and feature requests: https://github.com/meta/docusaurus/issues

A modern styling framework for content-driven websites 🔥.

## Features

- **Theming** - Create websites with built-in support for theming and dark mode
- **Modern** - Built using modern CSS methodologies - CSS variables, PostCSS and BEM naming
- **Modular** - Import only the CSS for the components which you need

## Background

While building [Docusaurus 2](https://docusaurus.io/), we found that we needed styling for a documentation website as part of the default theme. We could bake the styling into the default theme such that it was only used by Docusaurus websites, but in the usual Facebook fashion, we decided to separate out the CSS layer into a separate project such that websites interested in adopting a documentation-site styling could use it too.

### License

Infima is [MIT licensed](./LICENSE).
