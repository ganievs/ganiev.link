---
layout: ../../layouts/BlogLayout.astro
title: How I Turned My CV into a LinkedIn Banner
description: I used Codex to turn 24 tools from my CV into laptop stickers for my LinkedIn profile.
tags: ["linkedin", "codex", "platform-engineering"]
time: 8
featured: true
timestamp: 2026-12-22T18:51:58+00:00
filename: linkedin-banner
---

I’d been looking for a way to replace the default banner on my LinkedIn
profile. I could use one of my company’s banners, a photo, or a simple
gradient. But I wanted something more personal.

At tech conferences, I often notice the stickers on people’s laptops.
They’re a fun way for people to show off their personalities and what they’re
into.
Then it hit me: why not put stickers on my LinkedIn banner too?

So, I ended up with 24 stickers from my CV and [a prompt you can use to make
your own banner](#the-prompt).

I asked ChatGPT to create the whole banner at once. I tried a few styles,
from simple drawings to bright colors with thick black lines. Here’s one of my
first results.

<figure>
  <a class="block not-prose" href="/assets/linkedin-banner/linkedin-banner-opening.jpg">
    <img src="/assets/linkedin-banner/linkedin-banner-opening.jpg" width="1584" height="672"
      alt="LinkedIn banner artwork based on the technologies and tools in my CV." />
  </a>
  <figcaption class="dark:text-neutral-400">
    I think words would be redundant here.
  </figcaption>
</figure>

At the time, AI often got the text wrong. I’d ask it to fix one word, then
have to check the whole image to see what else had changed.

I stopped working on the idea for a while. Recently, I decided to try again
with newer AI models. This time, I asked for a style called “sticker bombing.”
I wanted the banner to look like a laptop covered in stickers.

<figure>
  <a class="block not-prose" href="/assets/linkedin-banner/sticker-bombing.png">
    <img src="/assets/linkedin-banner/sticker-bombing.png" width="1584" height="396" loading="lazy"
      alt="A dark banner with the Backstage and Temporal logos on triangles." />
  </a>
  <figcaption class="dark:text-neutral-400">
    I liked this version much more. But why was the Backstage logo on a
    triangle?
  </figcaption>
</figure>

## Three versions of one Backstage sticker

I asked the AI to change just the Backstage sticker. This time I got a light
rectangle with rounded corners. On the third try, I asked for a white border
that followed the shape of the symbol and each letter.

<figure>
  <a class="block not-prose" href="/assets/linkedin-banner/backstage-comparison.png">
    <img src="/assets/linkedin-banner/backstage-comparison.png" width="949" height="207" loading="lazy"
      alt="Three Backstage stickers. The first is a triangle, the second is a rectangle, and the third follows the shape of the logo." />
  </a>
  <figcaption class="dark:text-neutral-400">
    All three images show the same part of the banner. The sticker on the right
    is the one I’d put on my laptop.
  </figcaption>
</figure>

When I ran into the same problem with Temporal, I wondered why I was asking
AI to draw a logo that already existed. I could use the official SVG file
and the logo would stay sharp at any size.

So I added a step to my prompt. I asked Codex to find each logo on the
company’s website, in its brand kit, or in the project’s code repository.
Then it would save the links and show me all the logos together.

Seeing the logos made a difference. I knew I wanted AWS on my banner. But
which AWS logo? Codex had chosen white letters on a dark square. It was an
official AWS icon, but I wanted the logo with the orange smile. I asked Codex
to change it.

After that, I added one rule to the prompt.

> Show me the result after each step. Ask if I want any changes. Wait for my
> approval before you continue.

I used the final Backstage sticker as an example for all the others. A white
border connects the symbol and the name. A thin gray line goes around the
sticker. The area outside it is transparent.

<figure>
  <a class="block not-prose" href="/assets/linkedin-banner/backstage-sticker.png">
    <img src="/assets/linkedin-banner/backstage-sticker.png" width="1400" height="470" loading="lazy"
      alt="The Backstage sticker has a white border and a thin gray line around it." />
  </a>
  <figcaption class="dark:text-neutral-400">
    See how the white border connects the symbol to the letter B?
  </figcaption>
</figure>

## The list of tools was already in my CV

As I typed out the tools I use, I realized I’d already done that work. I
uploaded my CV and asked Codex to group different names for the same tool
and suggest stickers.

Codex suggested 27 stickers. I removed Amazon RDS, Sonatype Nexus, and
TeamCity. That left me with 24 stickers for the banner.

I chose a background that fades from warm pink on the left to light blue on
the right. I asked Codex to vary the sticker sizes, rotate each one a little,
and add soft shadows. I also asked it to shift the whole group to the right
to leave room for my profile photo.

<figure>
  <a class="block not-prose" href="/assets/linkedin-banner/first-banner.png">
    <img src="/assets/linkedin-banner/first-banner.png" width="1584" height="396" loading="lazy"
      alt="The first banner has 24 stickers on a pink and blue background. The bottom left corner is empty." />
  </a>
  <figcaption class="dark:text-neutral-400">
    All 24 stickers fit on the 1584 × 396 banner. I left 330 × 200 pixels free
    for my profile photo.
  </figcaption>
</figure>

## Testing the prompt in a new chat

Could I get a similar result in a new chat? I asked Codex to combine all our
instructions into one prompt. I added a first step called Stage 0.
Codex would start by asking for a CV and a background image.

<figure>
  <a class="block not-prose" href="/assets/linkedin-banner/file-request.png">
    <img src="/assets/linkedin-banner/file-request.png" width="785" height="168" loading="lazy"
      alt="Codex asks for two files, a CV and a background image." />
  </a>
  <figcaption class="dark:text-neutral-400">
    Codex asked for a CV and a background image.
  </figcaption>
</figure>

With the same CV, Codex now suggested 29 stickers. The list included Oracle
Database and Active Directory. I had used both, but I didn’t want them on my
banner.

<figure>
  <a class="block not-prose" href="/assets/linkedin-banner/proposed-stickers.png">
    <img src="/assets/linkedin-banner/proposed-stickers.png" width="785" height="130" loading="lazy"
      alt="Codex suggests 29 stickers, including Backstage, Temporal, and Terraform." />
  </a>
  <a class="block not-prose" href="/assets/linkedin-banner/revised-stickers.png">
    <img src="/assets/linkedin-banner/revised-stickers.png" width="785" height="220" loading="lazy"
      alt="Codex removes Amazon RDS, Sonatype Nexus, Oracle Database, Active Directory, and TeamCity. This leaves 24 stickers." />
  </a>
  <figcaption class="dark:text-neutral-400">
    In one message, I asked Codex to remove five tools. That left the same 24
    stickers as before.
  </figcaption>
</figure>

## The same tools, a different banner

Remember the orange smile on the AWS logo? This time, Codex found another
official version in the AWS Toolkit project. Even the smile was black.

<figure>
  <a class="block not-prose" href="/assets/linkedin-banner/logo-variants.png">
    <img src="/assets/linkedin-banner/logo-variants.png" width="785" height="283" loading="lazy"
      alt="I approve the logos, including the black AWS logo from the AWS Toolkit project." />
  </a>
  <figcaption class="dark:text-neutral-400">
    I liked the black version, so I kept it.
  </figcaption>
</figure>

I approved the stickers. Then Codex showed me the new banner.

<figure>
  <a class="block not-prose" href="/assets/linkedin-banner/final-banner.png">
    <img src="/assets/linkedin-banner/final-banner.png" width="1584" height="396" loading="lazy"
      alt="The new banner has a black AWS logo, Go and OpenTelemetry on the left, and GitLab on the right." />
  </a>
  <figcaption class="dark:text-neutral-400">
    Go and OpenTelemetry now fit in the space above my profile photo.
  </figcaption>
</figure>

<figure>
  <a class="block not-prose" href="/assets/linkedin-banner/final-files.png">
    <img src="/assets/linkedin-banner/final-files.png" width="785" height="203" loading="lazy"
      alt="Codex lists the banner and two ZIP files. It confirms the banner size, the 24 stickers, and the space for my photo." />
  </a>
  <figcaption class="dark:text-neutral-400">
    I got the banner, the original logos with source links, and each sticker
    as an SVG and a PNG.
  </figcaption>
</figure>

Now I have a prompt I can use again. Codex does the work, and I decide what
to keep at each step. The second time around, I asked for just one change.
After that, I kept typing “yes.”

<h2 id="the-prompt" class="scroll-mt-24">The prompt</h2>

To make your own banner, copy the prompt below into a new Codex chat. You’ll
need your CV and a background image. You can also find the prompt in the
[linkedin-header repository](https://github.com/ganievs/linkedin-header/blob/main/prompt.txt).

<a href="https://raw.githubusercontent.com/ganievs/linkedin-header/refs/heads/main/prompt.txt" download="linkedin-banner-prompt.txt">Download the prompt as plain text</a>
