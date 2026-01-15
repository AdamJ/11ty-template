---
layout: "page"
title: "Features"
date: git Last Modified
abbreviation: "features"
description: "Available features of the template."
eleventyNavigation:
  key: Features
  order: 1
---

## Feature List

This 11ty template has the following features:

- a markdown specific stylesheet for converting `.md` files to HTML that match the site's design
  - configurable in `src/sass/markdown.scss`
- a print stylesheet for converting desired pages to readable printout or PDFs
  - site styling, navigation, and page elements are removed for printing
  - links are displayed with the URL in the printout
  - images are displayed with the image source in the printout
  - tables are displayed with the table data in the printout
  - code blocks are displayed with the code in the printout
  - page breaks are inserted before headings
  - configurable in `src/sass/print.scss`
- image optimization for the web, replacing jpg and jpeg files with webp versions
  - creates two version of each image: a high quality version and a thumbnail version
  - configurable in `image-optimizer.js`
- automatic creation of anchor links for headings
  - configurable in `.eleventy.js`
- inclusive language detection based off of key words
  - configurable in `.eleventy.js`
- emoji read time based off of the number of emojis in the content
  - configurable in `.eleventy.js`

### Markdown Stylesheet

The markdown stylesheet is a stylesheet that is used to convert `.md` files to HTML that match the site's design.

### Print Stylesheet

The print stylesheet is a stylesheet that is used to convert desired pages to readable printout or PDFs. It is not applied to all pages by default. You can apply it to a page by adding the `print` class to the page's front matter.

The print stylesheet uses `pt` for measurements instead of `px` to ensure that the content is displayed at the correct size when printed.

### Image Optimizer

The image optimzer is a script that optimizes jpg, jpeg, and png images for the web. It uses the sharp library to optimize the images, creating a webp version and a thumbnail version of each image.
Images are stored in a `src/assets/img-raw` directory and are optimized to `src/assets/img`.

The input and output directories can be configured by updating the following lines:

```javascript
const inputDir = path.join(__dirname, '../src/assets/img-raw');
const outputDir = path.join(__dirname, '../src/assets/img');
```

### Anchor Links

Anchor links are automatically created for headings via the Table of Contents plugin. It can be configured in `.eleventy.js`. By default, anchor links are used on `h2`, `h3`, and `h4` elements.

```javascript
  eleventyConfig.addPlugin(pluginTOC, {
    tags: ["h2", "h3", "h4"],
    wrapper: "div",
    wrapperClass: "toc markdown-toc",
    ul: true,
    flat: true
  });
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
