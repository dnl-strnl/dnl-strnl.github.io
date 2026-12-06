---
title: "DALL-E 2 Experimental: The Best Text-to-Image Model Almost Lost to Time"
date: 2026-12-05
categories: blog
tags: [generative-ai, computer-vision]
---

For about five months in 2023, a small number of people had access to a restricted OpenAI image model that was never released, never named properly, never put behind an API, and never given so much as a blog post by the company that created it. I was lucky enough to be one of them. It is already very hard to find any record that it existed.

It was called DALL-E 2 Experimental, and it produced some of my favorite aesthetics in the band of styles that I was exploring. Other testers felt the same: to many of us it was the most expressive and powerful model in the DALL-E family that people ever got to use, however briefly. I can only speculate about why. Maybe it was how it was trained, or the point at which training was stopped, or what it was trained on: it was remarkably strong on artist names and styles, perhaps because it came before training sets were trimmed and sanitized over concerns about how that data was used. Whatever the cause, it straddled the line of imperfection, which is also in part what makes human art beautiful.

<figure style="justify-content: center;">
  <img src="/assets/images/dalle2-experimental.png" alt="A dropdown menu with two options: DALL·E 2.0, and DALL·E 2 Experimental, tagged BETA." style="width: 50%; margin-bottom: 0; border-radius: 0; box-shadow: none;">
  <figcaption style="width: 100%; margin-top: 0.5em; text-align: center;">The DALL-E 2 Experimental model selector</figcaption>
</figure>

This post is that record, as best I can assemble it. It is about the model: what it was, when it lived, and what replaced it. Along the way I show a sample of what I created with it, in the styles that I was most drawn to.

## What it was

In early March 2023, OpenAI offered a subset of [DALL-E 2](https://openai.com/index/dall-e-2/) users on labs.openai.com an experimental model, reportedly by email.<sup><a href="#source-1">1</a>, <a href="#source-2">2</a></sup> The engine was called `v2.exp`.<sup><a href="#source-3">3</a></sup> Users referred to it as DALL-E 2 Experimental, DALL-E Exp, Experimental V2, or just "exp."<sup><a href="#source-4">4</a></sup>

OpenAI never published anything about it, so everything below comes from the people who used it.

- **Who could access it.** "A select group of Labs users," per the blog that covered both its launch and its removal.<sup><a href="#source-2">2</a></sup> A regular on OpenAI's own developer forum later put the number at "a few thousand people," and noted it was on Labs only, never the API.<sup><a href="#source-4">4</a></sup>
- **How you enabled it.** A dropdown in Labs, pictured above. It offered two choices: "DALL·E 2.0," described as "the standard DALL·E model you know and love," and "DALL·E 2 Experimental," tagged BETA, with the line "Try our experimental model."
- **What it was for.** Feedback on "usefulness, quality of generations, and to determine safety issues & instances of bias." Testers were given an email address for bug reports and invited to a Discord.<sup><a href="#source-1">1</a></sup>
- **What it promised.** Sharper images and more photorealistic faces.<sup><a href="#source-1">1</a></sup>
- **What it cost.** Nothing. The invitation email reportedly granted unlimited credits "to foster exploration,"<sup><a href="#source-2">2</a></sup> at a time when regular DALL-E 2 charged a credit for every four images.<sup><a href="#source-14">14</a></sup>
- **How long it was supposed to last.** Ten days. After that it would be removed and the feedback used to update the public model.<sup><a href="#source-1">1</a></sup>

The ten days turned into about five months, with no announcement or explanation.<sup><a href="#source-2">2</a>, <a href="#source-4">4</a></sup>

## Timeline

| Date | What happened |
|---|---|
| April 2022 | DALL-E 2 is announced.<sup><a href="#source-13">13</a></sup> |
| September 2022 | DALL-E 2 waitlist is removed.<sup><a href="#source-13">13</a></sup> |
| ~March 3–5, 2023 | Experimental model appears for invited Labs users. "Only live for the next 10 days."<sup><a href="#source-1">1</a></sup> |
| March 5, 2023 | The earliest images I saved from it. More than 1,000 of the 2,200 images I later published are dated that month. |
| March 21, 2023 | [Bing Image Creator](https://blogs.microsoft.com/blog/2023/03/21/create-images-with-your-words-bing-image-creator-comes-to-the-new-bing/) launches on "an advanced version of the DALL-E model." Microsoft doesn't say which.<sup><a href="#source-5">5</a>, <a href="#source-12">12</a></sup> |
| March 27, 2023 | First developer forum thread begging for the experimental model on the API. It never gets an official answer.<sup><a href="#source-4">4</a></sup> |
| ~July 23–28, 2023 | The model starts returning `Service engine not found`.<sup><a href="#source-4">4</a></sup> |
| End of July 2023 | Trial closes, according to a forum regular, who said in September that the team was "heads down" on a final version.<sup><a href="#source-4">4</a></sup> |
| September 20, 2023 | DALL-E 3 is announced.<sup><a href="#source-17">17</a></sup> |
| October 2023 | DALL-E 3 ships inside ChatGPT.<sup><a href="#source-15">15</a></sup> |

There was no shutdown notice. One day I went to generate, like everyone else, and got this error:
```json
{ "error": { "code": null, "message": "Service engine not found", "param": null, "type": "invalid_request_error" } }
```

One forum user reported it on July 28. Another said on July 30 that it had been happening "for at least 7 days." By August 1 someone was still posting that the model endpoint was giving them the same response.<sup><a href="#source-4">4</a></sup> That's the whole obituary.

## Where it came from

Nobody outside OpenAI knows.

The popular theory at the time was that the same model was powering Bing. Bing Image Creator launched about two and a half weeks after the experimental model appeared, running on an unspecified "advanced version" of DALL-E,<sup><a href="#source-12">12</a></sup> and people who used both thought they looked alike. The forum threads say so outright: "Bing Image Creator suspiciously using the experimental model," and later, less politely, "Microsoft Bing is already using it…and we're stuck behind?"<sup><a href="#source-4">4</a></sup>

The obvious theory in hindsight is that it was an early version of DALL-E 3. The timing fits: the experimental model went dark at the end of July, and DALL-E 3 was announced seven weeks later. One newsletter's post about it, in the first week of March, was already subtitled "Time for DALL·E 3."<sup><a href="#source-3">3</a></sup>

My own view is that it wasn't DALL-E 3, whatever it fed into. The outputs are too different.

## What it looked like

The one launch review I can find mostly noticed the practical gains: fewer scrambled faces, fewer mangled fingers, more legible text, more vivid color. It also noticed a failure mode that I remember too: certain prompts simply never worked, however many times you resubmitted them.<sup><a href="#source-1">1</a></sup>

I count five strengths: alignment, color, texture, variation, and imperfection. Every row below is four of the images I kept. Where a row comes from a single prompt, the caption is that prompt exactly as I typed it. Rows without a caption mix prompts. Click any image to open it on Hugging Face.

### Alignment

It followed the prompt well enough to steer and loosely enough to surprise, at least on the prompts I cared about. Ask for a subject, a style, a medium and a composition, and all of it arrived, down to the faux details that sell the medium.

{% include dalle2exp-grid.html
  ids="x6d2w4zk,n48owxf7,lnlf4muy,35vlo5h6"
  prompt="jesus in the garden of gethsemane under a starry sky, painting by henri de toulouse-lautrec" %}


### Color

It had taste about color in a way neither its predecessor nor its successor did. Each picture committed to a palette of its own, and no two settled on the same one. Within a picture it could hold a wide palette together, or run a gradient or a rainbow through one region and keep it in key with the rest.

{% include dalle2exp-grid.html
  ids="osnvsp69,rv83j3n0,drepnyrl,11w8cc8n" %}

### Texture

Its images had a gorgeous, painterly look, and the surface changed with the medium the prompt named: thick, swirling strokes for a night street, loose dabs for a dancer on wet ground, the soft printed grain of a 1990s trading card, the dense oils of a fantasy paperback cover. Each one looked soulful and hand-crafted.

{% include dalle2exp-grid.html
  ids="mt7hn0s4,3ya4hg2c,4c3i5lj0,e9ti0l4m" %}

### Variation

Batches of four, free and unlimited. One prompt came back as four different ideas, not four copies of one: typically four distinct compositions, four palettes, four valid alternative imaginings of the same vibe. Loose prompts that tangled several styles together were the most fun, because no two results blended them the same way.

{% include dalle2exp-grid.html
  ids="dsbznvth,bdsc55kc,exgyawlh,7aroi3vp"
  prompt="starscourge juggernaut knight on horseback, 1990s dark future fantasy painting by jeff easley, tim jacobus, h.r. giger, simon bisley, william stout and donato giancola" %}

### Imperfection

Its mistakes were intriguing to look at. Error is a large part of what makes human art beautiful, and this model made errors worth keeping. My own tastes played off them: horror and science fiction thrive on bad anatomy and messy detail, and the jarring incoherence suits both genres.

{% include dalle2exp-grid.html
  ids="txnv79we,ttbysmju,bgoqz5lo,0rs1f31b"
  prompt="dystopian city, 1990s japanese horror illustration by jeff easley and alfred kelsner" %}

## What came after

DALL-E 3 was the better product and, to my eye, the worse painter. The look is easy to spot once you know it. The palette is narrow. Surfaces are smoothed to an airbrushed finish. Compositions are too perfect, and every corner is packed with fine detail. I think that over-polished look is a large part of why images like these earned the name "uninspired slop." I am not the only one who saw it.

On October 2, 2023, a self-described "huge fan" of DALL-E 2 who had tried the new model through Bing opened a thread on OpenAI's own forum titled "DALL-E 3: Opinionated, Boring," and summed it up as getting "the details right and the vibe wrong."<sup><a href="#source-8">8</a></sup> A reply the next day said it "defaults to a very generic glossy version of EVERY prompt I've tried." OpenAI's documentation more or less agreed: the default "vivid" style "causes the model to lean towards generating hyper-real and dramatic images."<sup><a href="#source-9">9</a></sup>

I think there are two underlying reasons for this.

- **The captions.** DALL-E 3's headline technique was training on machine-written captions: OpenAI built a captioner, re-described the training set in long, literal detail, and trained on a mix of 95% synthetic captions to 5% original. Prompt following improved enormously.<sup><a href="#source-6">6</a></sup> But a model trained on exhaustive descriptions learns that every image is the kind of image that can be exhaustively described. I suspect that is where a lot of the look comes from: saturated, busy, high-frequency, everything rendered and nothing left alone. This is a hypothesis, not a finding.
  {: style="margin-bottom: 0.5em;"}

  - The writer Gwern Branwen has offered a different one: "mode collapse from simple preference learning optimization," a model tuned toward what raters reliably like until it settles on a few safe, well-rated looks.<sup><a href="#source-10">10</a></sup> The two are not exclusive. Nor is the narrowing special to DALL-E 3. A NeurIPS 2026 study of 26 image generators released over four years found "a steady cross-family contraction of the aesthetic envelope."<sup><a href="#source-11">11</a></sup>
  {: style="margin-bottom: 1.3em;"}

- **The rewriter.** In ChatGPT, your prompt never reached DALL-E 3. A language model rewrote it first, expanding it and sanitizing it. Researchers at Berkeley found the rewriting measurably hurt the model's performance.<sup><a href="#source-7">7</a></sup> Whatever the reasons for it, that put an editor between you and the dice. With four raw samples from your own words you were looking into a model. With one image from someone else's paraphrase you were looking at a watered-down product.

## What's left

Not much.

- Two short articles on one blog, written at launch and at removal.<sup><a href="#source-1">1</a>, <a href="#source-2">2</a></sup>
- A paywalled newsletter post from launch week.<sup><a href="#source-3">3</a></sup>
- A handful of threads on OpenAI's developer forum, mostly from people asking when they could have it.<sup><a href="#source-4">4</a></sup>
- Whatever other testers saved.

I saved more than thirty thousand images. A first curated set of about 2,200, downscaled to 256px, is publicly available on Hugging Face at [dnl-strnl/dalle2exp-256](https://huggingface.co/datasets/dnl-strnl/dalle2exp-256).

It is less a survey of the model than a record of one corner of it. I found a style space I fell in love with and kept steering the model back into it with a fairly simple prompt template: a subject paired with styles and artist combinations that interacted in weird and interesting ways. That template gave me an enormous range of content and style within the band of expression I cared about.

{% capture favorites -%}
6sxwzmwj,6o1u80bd,nrcnap13,ave87w0u,8uufxj24,knk8b5xv,6307bk7d,v2b89ed6,
ajdgwfht,j45x65hi,x3hfnrmm,e865gf6r,dx5ol0uc,al181yk1,4mpd9dbd,4wcv57gu,
0uz7lgm0,n86in3an,1c6vbjmf,w9lek9lf,ettxm47y,dj4ivng7,zpfv2epo,f75469km,
npkz3rl9,uz268rbn,mqti6jp9,8q23a972,h0qzynui,eibd1e2h,t7nqr0dx,kkw74ouv,
j7cvxlv0,wgp2skc9,mfbwmbf7,f0nqetgm,9nxc6iyl,3ctw85rv,99ubkh0u,ina7c7vb,
q1ukwlan,u86rereo,afyj1dhe,0yx6jazu,67kg7ala,4nvcyvd2,4g2icics,l54mf8q7,
39g8qg7t,z7i4g81w,v0mjoa5s,mh3foc2d,nbn1fqq1,f5geq8jr,knc6nk8r,cj9vag58,
opvoicpy,yr73yx1f,wkhqh0uf,r8svr5qt,m2gjxw57,nhh2ngao,73jhslm7,mc4tc9or
{%- endcapture %}
{% include dalle2exp-grid.html columns=8 shuffle=true ids=favorites
  caption="64 more images from the <a href='https://huggingface.co/datasets/dnl-strnl/dalle2exp-256'>dnl-strnl/dalle2exp-256</a> dataset." %}

DALL-E 2 itself has since been removed from the API.<sup><a href="#source-16">16</a></sup> The weights for `v2.exp` were never anywhere but OpenAI's servers. I wish the model were still available to explore and play with. If you were one of the testers and you still have your images or the invitation email, I'd love to hear from you.

## Sources

1. {:#source-1} Justin Gluska, [OpenAI Announces Experimental DALL-E 2 Facial & Imaging Models](https://goldpenguin.org/blog/dalle-2-facial-photorealism-update/), Gold Penguin, March 5, 2023.
2. {:#source-2} Justin Gluska, [OpenAI's Experimental DALL·E Update Removed After Months of Testing; DALL·E 3 Soon?](https://goldpenguin.org/blog/experimental-dalle-2-engine-removed-after-months-of-testing/), Gold Penguin, August 23, 2023.
3. {:#source-3} Datasculptor, [The secrets of the DALL-E 2 Experimental v2 exp](https://mlearning.substack.com/p/the-secrets-of-the-dall-e-2-experimental-v2-exp), MLearning.ai Art, March 6, 2023 (paywalled).
4. {:#source-4} OpenAI Developer Community: [When will the DALLE2 experimental model be released on the API?](https://community.openai.com/t/when-will-the-dalle2-experimental-model-be-released-on-the-api/122602) (March–June 2023); [GPT4 plugins constant errors and other DALL·E errors](https://community.openai.com/t/gpt4-plugins-constant-errors-and-other-dall-e-errors/311279) (July–October 2023); [What the heck is going on with Dalle-2 and the API?](https://community.openai.com/t/what-the-heck-is-going-on-with-dalle-2-and-the-api/372643) (September 2023).
5. {:#source-5} The Decoder, [How to use an advanced version of OpenAI's DALL-E for free via Bing](https://the-decoder.com/how-to-use-an-advanced-version-of-openais-dall-e-for-free-via-bing/), March 23, 2023.
6. {:#source-6} OpenAI, [Improving Image Generation with Better Captions](https://cdn.openai.com/papers/dall-e-3.pdf), 2023.
7. {:#source-7} The Decoder, [ChatGPT's automatic prompt rewriting reduces DALL-E 3's performance, study finds](https://the-decoder.com/chatgpts-automatic-prompt-rewriting-reduces-dall-e-3s-performance-study-finds/), August 10, 2024.
8. {:#source-8} OpenAI Developer Community, [DALL-E 3: Opinionated, Boring](https://community.openai.com/t/dall-e-3-opinionated-boring/408979), October 2023.
9. {:#source-9} OpenAI Cookbook, [What's new with DALL·E-3?](https://developers.openai.com/cookbook/articles/what_is_new_with_dalle_3), November 2023 (archived).
10. {:#source-10} Gwern, reply in the comments on [Please stop using mediocre AI art in your posts](https://www.greaterwrong.com/posts/zHLbnekuQnYotDhHz/please-stop-using-mediocre-ai-art-in-your-posts/comment/giHnGwG5MMHmeKzkK), LessWrong, August 26, 2024.
11. {:#source-11} Maty Bohacek et al., [Characterizing the Aesthetic Defaults of Generative Image Models](https://neurips.cc/virtual/2026/poster/139666), NeurIPS 2026.
12. {:#source-12} Microsoft, [Create images with your words – Bing Image Creator comes to the new Bing](https://blogs.microsoft.com/blog/2023/03/21/create-images-with-your-words-bing-image-creator-comes-to-the-new-bing/), March 21, 2023.
13. {:#source-13} OpenAI, [DALL·E now available without waitlist](https://openai.com/index/dall-e-now-available-without-waitlist/), September 28, 2022.
14. {:#source-14} OpenAI, [DALL·E now available in beta](https://openai.com/index/dall-e-now-available-in-beta/), July 20, 2022.
15. {:#source-15} OpenAI, [DALL·E 3 is now available in ChatGPT Plus and Enterprise](https://openai.com/index/dall-e-3-is-now-available-in-chatgpt-plus-and-enterprise/), October 19, 2023.
16. {:#source-16} OpenAI Developer Community, [Deprecation Reminder: DALL·E will be shut down on May 12, 2026](https://community.openai.com/t/deprecation-reminder-dall-e-will-be-shut-down-on-may-12-2026/1378754), April 9, 2026.
17. {:#source-17} Kyle Wiggers, [OpenAI unveils DALL-E 3, allows artists to opt out of training](https://techcrunch.com/2023/09/20/openai-unveils-dall-e-3-allows-artists-to-opt-out-of-training/), TechCrunch, September 20, 2023.
