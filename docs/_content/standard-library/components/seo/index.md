---
layout: $
caption: SEO
title: Search Engine Optimization (SEO) component for Docify
description: Component to automatically generate SEO attributes based on the page metadata
repo-link: Components/Lib/seo
---
This component allows to automatically add required metadata into the head of HTML page to improve Search Engine Optimization (SEO). Component will automatically generate *title* and *meta description* nodes based on the page [metadata](/metadata/).

This component will also optionally generate [Open Graph](https://ogp.me/), LinkedIn metadata and [Twitter cards](https://developer.twitter.com/en/docs/tweets/optimize-with-cards/guides/getting-started).

## Parameters

* og - true (default value) to generate [Open Graph](https://ogp.me/)
* twitter - true (default value) to enable [Twitter cards](https://developer.twitter.com/en/docs/tweets/optimize-with-cards/guides/getting-started)
* linkedin - true (default value) to enable LinkedIn metadata
* twitter-card - type of the Twitter card. If not specified, *summary_large_image* is used for pages with an image and *summary* otherwise
* twitter-handle - Twitter handle of the site (e.g. *@xarial*). The *twitter:site* tag is only generated when this value is specified
* locale - Open Graph locale in the *language_TERRITORY* format (e.g. *en_AU*). If not specified, the locale is resolved from the *lang* attribute of the page or the site
* site-name - name of the site for the *og:site_name* tag. If not specified, the caption or the title of the main page is used

## Usage

Parameters can be set globally in the configuration file

~~~ yml
$seo:
  twitter-handle: xarial
  locale: en_AU
~~~

Add include into the HTML head

~~~ html jagged
<head>
    \{% seo %}
</head>
~~~

This component is included into the [base theme](/standard-library/themes/base/)