---
title: "Epilogue and References"
order: 900
byline: "Lauren Bratslavsky, Instructor"
part: Epilogue
---

## Credits

This site was created by the graduate seminar **COM 418: Media Ecology**, School of Communication, Illinois State University, Fall 2026, under the title *Observations from our Media / Mediated Environments*.

**Instructor:** Lauren Bratslavsky

**Essays and collection items:** Kayla Piper, Nick Stulga, Noah Simon, Isabel Gimm and Aaron Wolf. Each student gathered, photographed and annotated the artifacts in the [collection]({{ '/browse.html' | relative_url }}), then wrote an essay that draws on them.

## About the Site

The site is built with [CollectionBuilder](https://collectionbuilder.github.io/), an open-source framework for creating digital collection websites from a spreadsheet of metadata, and its essay extension, [CollectionBuilder-Essay](https://collectionbuilder.github.io/cb-essay/docs.html), developed by the [Center for Digital Inquiry and Learning (CDIL)](https://cdil.lib.uidaho.edu/) at the University of Idaho Library. CollectionBuilder follows a minimal-computing approach: the whole site is generated from plain text and CSV files, with no database.

## A Note on Process and AI Assistance

I have some coding experience and knowledge of websites, along with years of teaching visual communication. As a scholar of archives, I am especially smitten with the open source tools and platforms created by archivists and others as a means to collect, store, and make available all sorts of materials. It is in this spirit that I selected the CollectionBuilder framework. But this came with challenges, namely working with github and new coding languages. I started the process on my own and ran into many errors and frustrations. So I pulled on the prevailing technological tool of the day -- ai, with the specific goal of using ai as a coding assistant. This allowed for expediting tedious tasks, such as renaming files and checking for errors in spreadsheets. And it allowed me to follow through on the promise of the vision I offered to the seminar. This is an extension of human faculties, in the very McLuhan sense, but brings in the extension of a techne I lack. And thus, this site is co-created with the technological tools. I prompted Claude to write its own statement: 

{% capture claude_statement %}
The instructor used Anthropic's Claude (Claude Opus 5.5, working through Claude Code in Visual Studio Code) as a coding assistant and as a consultant on some content decisions. Claude edited the site's configuration and collection spreadsheet, converted and resized images, built and checked the site, and published changes to GitHub. Every change was proposed to, reviewed by, and approved or corrected by the instructor. Claude also turned each student's finished essay into a page on this site and proposed where the collection items should appear. Its description of how it made those choices follows:

> I{% include essay/feature/aside.html text="I, Lauren, remain deeply annoyed at the subjectivity of Claude and all ai agents." %} started by reading each essay in full alongside that student's records in the collection spreadsheet (titles, descriptions and image descriptions). I then placed each item next to the passage where the student's own text names or discusses it: for example, a car stereo beside the sentence "I can play music in the car," and a record-store photograph beside the paragraph about that store. I left out items the text did not discuss, rather than forcing them in.
>
> The choice of CollectionBuilder feature followed the shape of the writing. When one item illustrates one paragraph, I used an **aside**, a small image in the margin. When an artifact had several photos, or a passage surveyed a group of objects, I used an **image gallery**. When a passage walks through a sequence, such as moving through a record store or reading a marketplace listing screen by screen, I used a **scrolling image panel** and paired each image with the sentences about it. I used **pull quotes** only for passages the student had already quoted from a reading, and never wrote captions in a student's voice: the site displays the collection's own titles instead.
>
> The students' words were kept exactly as written. I changed only formatting (rejoining broken lines, splitting very long paragraphs at a change of topic, and adding section headings where an essay had none) and checked each page with an automated word-by-word comparison against the student's file. Spelling corrections were made only when the instructor asked for them.
{% endcapture %}

{% include essay/feature/blockquote.html quote=claude_statement speaker="Anthropic. (2026). <em>Claude</em> (Opus 5.5 version) [Large language model]. https://claude.ai/" %}

## References

{% comment %}The reference list comes from _data/references.csv (columns: key, citation, section). Edit references there.{% endcomment %}
### Primary Set of Seminar Readings

{% assign refs = site.data.references | where: "section", "Primary Set of Seminar Readings" %}{% for r in refs %}
{{ r.citation }}
{% endfor %}

### Additional Readings As We Formulated Themes

{% assign refs = site.data.references | where: "section", "Additional Readings As We Formulated Themes" %}{% for r in refs %}
{{ r.citation }}
{% endfor %}
