# hugo-fjordapartments.com

## Introduction

Hugo website for Balestrand Fjord Apartments. It presents the apartments to guests looking for information.

## Getting started

Requires Hugo 0.160.1 extended and Node.js 22, as pinned in `netlify.toml` and `config.toml`.

```sh
npm install
hugo server
hugo build --gc --minify
```

`npm install` also installs the theme dependencies through the `install` script in `package.json`. Open http://localhost:1313/ locally; the build output goes to `public/`.

## Configuration

Site settings, languages, and design colours are in `config.toml`, build settings and versions are in `netlify.toml`, and scripts and dependencies are in `package.json`. Content is in `content/`, layouts in `layouts/`, site CSS in `assets/css/custom.css`, and the theme in `themes/balevikit-tailwindcss-hugo-theme/`.
