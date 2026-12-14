# hugo-fjordapartments.com

Website using Hugo

https://www.fjordapartments.com/


## Getting started
```
npm install
hugo serve
```

### Watch theme changes
```
npm run watch-tw
```

### Theme

#### Colors
Add `partials/utils/colors.css` to overwrite colors in `tailwind.config.js`

### Homepage hero

The homepage uses the theme's shared `components/hero.html` with the first entry in `images` as its photo. Edit the title, description and button label under `jumbotrone` in each `content/_index.*.md` translation. The button links to the apartments page in the current language.

### Typography

The updated shared theme owns the 112.5% root size and standard Tailwind text tokens. Local templates use `text-4xl font-semibold` for H1, `text-3xl font-semibold` for H2 and `text-lg font-normal` for introductions. Info stays left-aligned and fills the container on mobile; its desktop reading column remains capped at 768px. Local introductions retain their existing 672px or 768px reading-width limits when the root size changes.

### Sections

The updated theme's `components/section.html` supplies the section wrapper, container and default `md` vertical spacing. Page-specific content lives in `layouts/partials/sections/`; backgrounds and the apartment list's container layout are passed to the shared partial.