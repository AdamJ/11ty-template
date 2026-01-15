# 11ty Template

A template for 11ty that I use for my personal website.

 [Installation](#installation) - [Usage](#usage) - [Browser Support](#browser-support) - [Features](#features) - [License](#license)

## Installation

Clone the repository and run `pnpm install`.

## Usage

Run 'pnpm dev' to start the development server. Run 'pnpm build' to build the site.

## Browser Support

The site is built to be compatible with the last 2 major versions of all modern browsers.

## Robots

The robots.txt file is configured to block AI crawlers, generated from the `robots.njk` file.

## Features

| Feature | Description |
| --- | --- |
| `meta.js` | Site metadata |
| `image-optimzer.js` | Image optimization |
| Inclusive Language | Plugin to detect and warn about inclusive language |
| Emoji Read Time | Plugin to calculate the reading time of a post |

### Image Optimzer

The image optimzer is a script that optimizes jpg, jpeg, and png images for the web. It uses the sharp library to optimize the images, creating a webp version and a thumbnail version of each image.
Images are stored in a `src/assets/img-raw` directory and are optimized to `src/assets/img`.

The input and output directories can be configured by updating the following lines:

```javascript
const inputDir = path.join(__dirname, '../src/assets/img-raw');
const outputDir = path.join(__dirname, '../src/assets/img');
```

### Inclusive Language

The inclusive language plugin detects and warns about inclusive language in the content.

The plugin can be configured by updating the following lines in `.eleventy.js`:

```javascript
eleventyConfig.addPlugin(inclusiveLangPlugin, {
  templateFormats: ["md, html"], // default, add more file extensions here

  // accepts an array or a comma-delimited string
  words:
    "simply,obviously,basically,of course,clearly,just,everyone knows,however,easy",
});
```

### Emoji Read Time

The emoji read time plugin calculates the reading time of a post based on the number of emojis in the content.

## License

Copyright (c) 2026 Adam J. Jolicoeur

[MIT License](LICENSE.md)
