---
title: "Ahrefs AI SEO Course for Beginners"
date: 2026-12-17
draft: false
tags: ["seo", "ahrefs", "aeo", "ai-search"]
summary: "What happens when an AI assistant recommends your product and the customer never clicks a link? Sam Oh shows how to track both mentions and visits."
description: "Notes on Ahrefs’ answer engine optimization course, from finding gaps in AI recommendations to earning citations and tracking sign-ups."
---

[Watch on YouTube](https://www.youtube.com/watch?v=uza9GX0E2mw&t=27s) · [Ahrefs Academy course notes](https://ahrefs.com/academy/aeo-course)

## Quick summary

Someone asks ChatGPT which tool to buy, reads the answer, then searches Google for the product by name. Google may get credit for the visit. How would I know ChatGPT put the product on their shortlist?

That’s the measurement problem behind **answer engine optimization (AEO)**. Sam Oh’s course covers how to get a brand mentioned, cited, or recommended in AI answers and how to tell whether those answers bring in customers.

{{< figure src="/images/ahrefs-aeo-course-overview.png" link="/images/ahrefs-aeo-course-overview.png" alt="Ahrefs’ four AEO course modules cover AI search foundations, strategy, execution, and measurement." width="720" align="center" >}}

Ahrefs looked at more than 31,000 mentions of its own brand. Across six AI platforms, the average share of mentions that included a link to Ahrefs was **28%**. It ranged from **10.7%** in Google AI Overviews to **51.6%** in Perplexity. A traffic report alone would miss much of that exposure. [Ahrefs’ study of mentions and citations](https://ahrefs.com/blog/ai-citations-vs-impressions-study/)

## How AI search works

An assistant can draw on what it learned during training and look up information on the web. When it searches, it can split one question into several smaller searches. Sam calls this **query fan-out**.

{{< figure src="/images/ahrefs-aeo-how-ai-search-works.png" link="/images/ahrefs-aeo-how-ai-search-works.png" alt="AI search can combine training data with web searches, split a question into subqueries, rank the results, and generate an answer that can vary." width="720" align="center" >}}

Take his example of planning five days in Japan in November. The assistant might look up where to stay in Tokyo, what the weather is like in Kyoto, and whether a rail pass is worth buying. A guide comparing train fares could help answer the last question, even if it never mentions a five-day itinerary. [How AI search engines work](https://ahrefs.com/academy/aeo-course/lesson-1-1)

When reviewing the answer, I’d check three things. Did it name the brand? Did it link to the site? What did it actually say? A product can appear in a comparison because the author ruled it out.

## Where do competitors show up?

1. **Map the brand.** List the company, products, features, and terms customers might know. For Ahrefs, someone could ask about Site Explorer or Domain Rating without ever typing “Ahrefs.”
2. **Find gaps in Brand Radar.** Pick one platform and look for answers that mention competitors while leaving your brand out. Then find answers that name your brand but link elsewhere. Read the cited pages to see which sources shaped the answer. [Brand gap analysis](https://ahrefs.com/academy/aeo-course/lesson-2-1)

   {{< figure src="/images/ahrefs-aeo-brand-gap-analysis.png" link="/images/ahrefs-aeo-brand-gap-analysis.png" alt="Six areas to compare with competitors are visibility, how sources describe the brand, topics, content formats, web mentions, and branded search demand." width="640" align="center" >}}
3. **Check the keywords.** Sam’s BID checklist covers business potential, search intent, and ranking difficulty. “Best espresso machine under $500” gives a seller a buyer’s budget and a reason to compare products. [My notes on keyword research]({{< ref "ahrefs-seo-course-part-1.md" >}})
4. **Decide what the searcher needs next.** Someone searching for a word counter needs a tool they can use. Someone comparing espresso machines might get a shortlist directly in the answer. For that second group, check variations of the question and see which models keep coming up and why. [Keyword and prompt research](https://ahrefs.com/academy/aeo-course/lesson-2-2)

## How to earn mentions and citations

In a study of 75,000 brands, Ahrefs found that mentions across the web had the strongest correlation with brand visibility in Google AI Overviews among the factors it tested. That gives me a place to start looking for sources customers already trust. [Ahrefs’ brand visibility study](https://ahrefs.com/blog/ai-overview-brand-correlation/)

{{< figure src="/images/ahrefs-aeo-fix-build-influence.png" link="/images/ahrefs-aeo-fix-build-influence.png" alt="Fix existing pages, build content for missing topics, and influence how other sites describe the brand through outreach." width="720" align="center" >}}

| Where to look | What to do |
| --- | --- |
| Independent reviews and comparisons | Find reviews that AI answers already cite. Give the reviewer a way to test the feature that matters to their readers. |
| Forums and communities | Find recurring questions you can answer from experience. Share the steps, results, and limitations. |
| Your own site | Lead with the answer. Keep the product name, conditions, and supporting data together so the passage makes sense on its own. Update outdated prices and examples. |
| YouTube | Look for searches where videos already appear. Show the task, name it in the title, summarize the steps in the description, and add chapters. |

[Ahrefs’ guide to earning mentions](https://ahrefs.com/academy/aeo-course/lesson-3-2) · [Writing for AI search](https://ahrefs.com/academy/aeo-course/lesson-3-1) · [YouTube SEO](https://ahrefs.com/academy/aeo-course/lesson-3-3)

### Can a crawler read the page?

Check `robots.txt` and inspect the HTML a crawler receives before JavaScript runs. Can it see the answer, the price, and the comparison table? OpenAI lets site owners set separate rules for `OAI-SearchBot` for ChatGPT search and `GPTBot` for model training. [OpenAI’s crawler documentation](https://developers.openai.com/api/docs/bots/)

Sam also suggests checking which AI referrals land on a 404 page. If visitors repeatedly arrive at a made-up URL and a matching page exists, redirect them to that page. [Technical SEO for AI](https://ahrefs.com/academy/aeo-course/lesson-3-4)

## How to measure the results

{{< figure src="/images/ahrefs-aeo-ai-visibility-tracking.png" link="/images/ahrefs-aeo-ai-visibility-tracking.png" alt="Track AI visibility through referral traffic, bot activity, and what customers say about how they found you." width="720" align="center" >}}

- **Crawler activity.** Check server logs to see which pages AI crawlers fetch and whether those requests succeed.
- **Visits and sign-ups.** Group AI referral sources in Google Analytics 4 or use Ahrefs Web Analytics. Check where people land and how many sign up. Some visits arrive without a referrer.
- **Customer feedback.** Ask “How did you first hear about us?” at sign-up. This can uncover the customer who heard about the product in ChatGPT and later came through Google. [Tracking AI traffic](https://ahrefs.com/academy/aeo-course/lesson-4-1)

Sam recommends a monthly check of how often the brand appears relative to competitors, which topics it appears for, which sources get cited, and whether the descriptions are accurate. Repeat the full competitive audit quarterly. [Ahrefs’ action plan](https://ahrefs.com/academy/aeo-course/lesson-4-2)

{{< figure src="/images/ahrefs-aeo-action-plan.png" link="/images/ahrefs-aeo-action-plan.png" alt="Check crawler access, set up analytics, refresh top pages, analyze brand gaps, and identify ten sources to approach for mentions. Review monthly and audit quarterly." width="560" align="center" >}}
