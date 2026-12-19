---
title: "Ahrefs SEO Course for Beginners, Part 2"
date: 2026-12-16
draft: false
tags: ["seo", "ahrefs", "seo-basics", "link-building", "technical-seo"]
summary: "Sam Oh’s process for earning backlinks, writing outreach emails, and keeping a site easy to crawl and index."
description: "Notes from the second half of Ahrefs’ SEO course, covering backlink quality, blogger outreach, and technical SEO for beginners."
---

[Watch on YouTube from 59:39](https://www.youtube.com/watch?v=xsVTqzratPs&t=3579s) · Part 2 covers the rest of the video.

[Part 1]({{< ref "ahrefs-seo-course-part-1.md" >}}) covered keyword research and on-page SEO. In the final two modules, Sam Oh explains why someone would link to the page you’ve built and what to check so search engines can find and index it. [Ahrefs’ course outline](https://ahrefs.com/academy/seo-training-course)

## Quick summary

Give another site a specific reason to cite your page, such as original data, firsthand testing, or a better source for a claim. On your own site, give important pages clear internal links, check that they can be crawled and indexed, and run regular audits to catch issues as the site grows.

## Link building

### Why backlinks matter

A backlink is a link from another website to a page on yours. It can send readers directly to your page and contribute to how Google ranks it. Sam starts with the editor’s point of view. What would the link add to the page they already wrote?

### Three ways to get backlinks

1. **Create them.** Add your own link to a profile or directory listing where it helps people find you. These links are easy to get and often carry little ranking weight.
2. **Buy them.** Paying for links to influence rankings falls under Google’s link spam policy. Mark paid placements with `rel="sponsored"` or `rel="nofollow"`. [Google’s link spam policy](https://developers.google.com/search/docs/essentials/spam-policies#link-spam)
3. **Earn them.** Publish something worth citing and help the right people discover it. An author might find it independently or decide to use it after a pitch.

### What makes a good backlink?

Sam looks at five things when evaluating a link.

| Factor | What to check |
| --- | --- |
| **Relevance** | Does the page cover a topic where your resource would help its readers? |
| **Authority** | How strong is the linking page’s backlink profile? Ahrefs’ URL Rating (UR) measures this at the page level. Domain Rating (DR) measures it at the site level. |
| **Anchor text** | Do the clickable words give readers a natural clue about what they’ll find? |
| **Link attributes** | Check whether the publisher uses `sponsored` for paid placements, `ugc` for user-generated content, or `nofollow` to qualify the link. |
| **Placement** | Would a reader notice the link where it appears? A citation in the main text gives the reader context for clicking. |

[Google’s guide to link attributes](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links)

### Three tactics for beginners

The workflow is to find potential linking pages, vet them for relevance and quality, then contact the people who can make the edit.

1. **Answer journalist requests.** Sam uses Help a Reporter Out (HARO). Reply to a request that fits your expertise, give the reporter a concise answer they can quote, and follow their instructions before the deadline. [Help a Reporter Out](https://www.helpareporter.com/)
2. **Write a guest post.** Find a publication that accepts contributions and pitch a topic its readers would care about. Sam’s golf example pairs a gap in the publication’s coverage with firsthand experience testing golf balls.
3. **Try the Skyscraper Technique.** Find a page that already has backlinks, publish a version with a concrete improvement such as updated data, then show relevant authors who cited the original what your version adds.

### Blogger outreach

Send a short note to the author or editor who can act on it. Write a specific subject line, open with the page that prompted the email, explain why you’re qualified or what your resource adds, make one clear request, and close with an easy question. Sam’s example points out an outdated statistic and offers a newer source the author can check.

## Technical SEO

### Crawling, indexing, and duplicate URLs

Technical SEO helps search engines discover, access, understand, and index pages. Sam covers four areas where a small mistake can affect an important URL.

1. **`noindex`.** This rule asks Google to keep a page out of its index. After a redesign, check that the live pages you want in Search have dropped any `noindex` rule carried over from staging. Google needs to crawl the page to see the rule. [Google’s guide to `noindex`](https://developers.google.com/search/docs/crawling-indexing/block-indexing)
2. **`robots.txt`.** This file controls which URLs crawlers can request. A URL blocked from crawling can still appear in search results if Google discovers it through links. [Google’s guide to `robots.txt`](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
3. **XML sitemaps.** List the preferred URLs you want search engines to discover and submit the sitemap in Google Search Console. Google uses it as a discovery hint. [Google’s sitemap guide](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview)
4. **Redirects and canonicals.** Use a permanent redirect when a page moves. If duplicate versions still need to be accessible, use `rel="canonical"` to signal the preferred URL. [Google’s redirect guide](https://developers.google.com/search/docs/crawling-indexing/301-redirects) · [Google’s canonicalization guide](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)

### A maintenance checklist

1. **Organize pages into a clear hierarchy.** Link from the homepage to main sections and from those sections to related pages. Give each important page at least one relevant internal link.
2. **Make pages load faster.** Cache reusable files and compress large images to reduce the amount visitors download.
3. **Run a site audit regularly.** Look for internal links to broken pages, important pages with no incoming internal links, duplicate pages, and redirect chains. Sam demonstrates this with Ahrefs Site Audit. Use Google Search Console when you want to check whether Google has indexed a particular URL. [My Google Search Console notes]({{< ref "google-search-console.md" >}})
