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

This 11ty template has the following features:

- a markdown specific stylesheet for converting `.md` files to HTML that match the site's design
- a print stylesheet for converting desired pages to readable printout or PDFs
  - site styling, navigation, and page elements are removed for printing
  - links are displayed with the URL in the printout
  - images are displayed with the image source in the printout
  - tables are displayed with the table data in the printout
  - code blocks are displayed with the code in the printout
  - page breaks are inserted before headings
- image optimization for the web, replacing jpg and jpeg files with webp versions
  - creates two version of each image: a high quality version and a thumbnail version
- automatic creation of anchor links for headings
