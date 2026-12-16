---
title: "Essay 2: Title Placeholder"
order: 50
byline: Student Name
part: Essays
---

{% comment %}
  HOW TO USE THIS SCAFFOLD
  - Replace every [bracketed placeholder] with your own writing.
  - Swap any objectid for one from the collection (see _data/418data.csv).
  - Gallery = several objectids separated by semicolons.
  - Delete any feature you don't need. Keep each scrolly block's start + end together.
  - This comment block does not appear on the website.
{% endcomment %}

## Introduction

[Opening paragraph: introduce your object, question, or argument. Write normal Markdown — **bold**, _italics_, and [links](https://example.com) all work.]

[Second paragraph. A side note can sit next to any sentence like this.]{% include essay/feature/aside.html text="[Side note: a short comment, source, or definition that appears in the margin.]" %}

[A paragraph that refers to an object, with the image shown in the margin.]{% include essay/feature/aside.html objectid="artifact002" text="[Caption explaining why this object matters here.]" %}

{% include essay/feature/blockquote.html quote="[A key quotation from a course reading or interview.]" speaker="[Author, Year, p. #]" %}

## [Section Heading]

[Body paragraph introducing a group of objects.]

{% include essay/feature/image-gallery.html objectid="artifact015;artifact016;artifact018;artifact014" %}

[Paragraph discussing what the gallery shows.]

{% include essay/new-section.html %}

## [Scroll Section Heading]

[Short lead-in before the scrolling sequence.]

{% include essay/feature/scrolly-media.html objectid="artifact002" %}

**[First panel.]** [The image stays pinned while this text scrolls over it.]

{% include essay/feature/scrolly-step.html objectid="artifact018" position="right" %}

**[Second panel.]** [The image changes to a new object as this panel scrolls into view.]

{% include essay/feature/scrolly-step.html objectid="artifact017" position="center" text-background="dark" %}

**[Third panel.]** [A centered, dark card — good for a key point.]

{% include essay/feature/scrolly-end.html %}

## [Side-by-Side Section Heading]

{% include essay/feature/scrolly-media.html objectid="artifact015" layout="sidecar" %}

[In the sidecar layout, the image is pinned on the right and your text scrolls on the left.]

{% include essay/feature/scrolly-step.html objectid="artifact014" %}

[The image swaps when this paragraph scrolls into view — like turning a page.]

{% include essay/feature/scrolly-end.html %}

## Conclusion

[Closing paragraph: what does this object or set of objects reveal about media ecology?]
