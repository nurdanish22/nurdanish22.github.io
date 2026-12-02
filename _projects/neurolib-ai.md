---
layout: page
title: NeuroLib AI
description: A library chatbot designed with specialists and librarians to be less intimidating
importance: 1
category: work
---

<!--
SCREENSHOT CHECKLIST (all optional until you add the images)
Put the image files in assets/img/neurolib-ai/ and then, for each screenshot below, delete the
two lines that say "comment" and "endcomment" around its figure so it shows on the page.
  01-home.png                  hero image near the top
  02-framework-diagram.png     concept framework diagram (if you have one)
  03-chat.png                  a conversation with the chatbot
  04-voice-and-read-aloud.png  voice input and text-to-speech
  05-bookshelf-navigation.png  the bookshelf navigation screen
  06-summarizer.png            the article summarizer
  07-librarian-escalation.png  the "talk to a librarian" handoff
-->

**Silver Medalist, myHCI-UX FUSION Student Design Challenge 2026** · Research project at KICT, IIUM · Jul 2025 to Oct 2026 · HTML, CSS, JavaScript

{% comment %}
SCREENSHOT 01: home screen of the prototype (hero image)
{% include figure.liquid loading="eager" path="assets/img/neurolib-ai/01-home.png" class="img-fluid rounded z-depth-1" zoomable=true caption="The NeuroLib AI prototype home screen." %}
{% endcomment %}

## Summary

NeuroLib AI is a prototype library assistant for students who find reading and spelling hard, especially students with dyslexia. As Research Assistant I managed the research and initial design phase, ran the outreach for the interview phase, and built the working prototype in HTML, CSS and JavaScript.

The project taught me the most where it was least comfortable: the specialists were broadly happy with the interface, but the librarians showed me how much deeper the library side of the problem goes.

## The problem

Two barriers stack on top of each other:

- **Library catalogues are intimidating.** The university's default catalogue website sees little use, and a search ends in a call number that is hard to turn into a shelf in a multi-floor building.
- **Open AI chat assumes you can write a good prompt.** If spelling and composing text are the difficulty, a blank text box is a wall.

Adult students with dyslexia also tend to hide it and avoid anything labelled "special needs", so a tool that announces itself as one risks being rejected.

## Research approach

- A literature review, a summary of the design science research approach, and interview protocols to frame the study.
- Interviews with specialists in dyslexia intervention, cognitive neuroscience, neurology and UI/UX, and with frontline librarians.
- Thematic analysis of the interviews, which produced four themes.

I tried hard to recruit dyslexic students, parents and teachers, but could not reach them. Registered dyslexic students at the university are few, and many adults conceal their difficulties. To compensate, I triangulated across the specialists and librarians who work with these students directly. I treat this as the main limitation of the study.

<!-- TODO: add the exact number of specialists and librarians interviewed -->

{% comment %}
SCREENSHOT 02: concept framework diagram (if you made one)
{% include figure.liquid loading="eager" path="assets/img/neurolib-ai/02-framework-diagram.png" class="img-fluid rounded z-depth-1" zoomable=true caption="Concept framework behind the four themes." %}
{% endcomment %}

## What I found: four themes

**1. Reduce cognitive load.** Long blocks of text tire dyslexic readers quickly. Specialists recommended short chunks, one-sentence instructions and wider word spacing, and librarians pointed out that plain sans-serif letters are easier to read than fonts with serifs.

> "Like one paragraph, like two or three sentences, one block... Chunking."
>
> UI/UX specialist

**2. Remove the prompt barrier.** Guided choices and voice can replace typing. A cognitive neuroscientist advised showing no more than two options at a time to avoid choice overload, and the specialists warned that playing audio and text together at the same moment can overwhelm users.

> "If you cannot write, you cannot prompt... the access should be voice activated."
>
> Dyslexia intervention specialist

**3. Design for everyone.** Both the UI/UX specialist and the librarians warned that a chatbot labelled "for dyslexia" would be avoided. Librarians also described students getting lost between a catalogue result and the right shelf.

> "If you basically tell them 'This is for people with dyslexia', perhaps this is over for me."
>
> UI/UX specialist

**4. Build trust and set limits.** Tired readers may trust AI summaries instead of the source. The neurologist asked for accuracy disclaimers, no diagnosis, and an easy route to a human.

> "They follow the AI blindly without actually knowing the consequences... The chatbot cannot diagnose somebody else... you have to have a disclaimer."
>
> Neurologist

<!-- TODO: check each quote against the original transcript or recording before publishing -->

## From findings to features

| What I heard | Theme | What the prototype does | Status |
| --- | --- | --- | --- |
| Users who can't spell can't prompt | Prompt barrier | Voice input | Built |
| Decoding text is tiring | Prompt barrier | Text-to-speech read-aloud | Built |
| Dense journal articles are hard to read | Design for everyone | Article summarizer | Built (basic) |
| Students get lost between a call number and a shelf | Design for everyone | Mock bookshelf navigation | Built (mock) |
| Users may over-trust AI and need a human fallback | Trust and limits | Button to talk to a librarian | Built |
| Dyslexic speech patterns differ from typical speech | Prompt barrier | Speech recognition tuned to dyslexic speech | Recommended |
| Summaries need simpler wording, not only shorter text | Design for everyone | Plain-language simplification in the summarizer | Recommended |
| Student data is sensitive | Trust and limits | Privacy-by-design backend that logs no personal data | Recommended |

<!-- TODO: add more rows (visual design decisions, guided buttons, disclaimer banner) after confirming what the prototype includes -->

## The prototype

The prototype is a single-page app in HTML, CSS and JavaScript. It is a vision of how the chatbot could look and behave, not a finished system.

{% comment %}
SCREENSHOT 03: a conversation with the chatbot
{% include figure.liquid loading="eager" path="assets/img/neurolib-ai/03-chat.png" class="img-fluid rounded z-depth-1" zoomable=true caption="A conversation with the chatbot." %}
{% endcomment %}

{% comment %}
SCREENSHOT 04: voice input and text-to-speech
{% include figure.liquid loading="eager" path="assets/img/neurolib-ai/04-voice-and-read-aloud.png" class="img-fluid rounded z-depth-1" zoomable=true caption="Voice input and read-aloud." %}
{% endcomment %}

{% comment %}
SCREENSHOT 05: bookshelf navigation screen
{% include figure.liquid loading="eager" path="assets/img/neurolib-ai/05-bookshelf-navigation.png" class="img-fluid rounded z-depth-1" zoomable=true caption="Bookshelf navigation helps students find the right shelf." %}
{% endcomment %}

{% comment %}
SCREENSHOT 06: article summarizer
{% include figure.liquid loading="eager" path="assets/img/neurolib-ai/06-summarizer.png" class="img-fluid rounded z-depth-1" zoomable=true caption="The article summarizer." %}
{% endcomment %}

{% comment %}
SCREENSHOT 07: handoff to a librarian
{% include figure.liquid loading="eager" path="assets/img/neurolib-ai/07-librarian-escalation.png" class="img-fluid rounded z-depth-1" zoomable=true caption="Handing over to a librarian." %}
{% endcomment %}

## Evaluation

Eight reviewers evaluated the working prototype: 2 specialists and 6 librarians.

- Across the design-principles section of the evaluation, 84% of responses agreed that the prototype was aligned with them.
- Overall, 1 reviewer approved the prototype as it was, 3 approved it with minor revisions and 4 said major revisions were needed before further use.
- Both specialists were fairly satisfied. They suggested more accessibility settings and some further interface polish.
- Every minor and major revision request came from the librarians, and it was about the library side of the chatbot, not the interface.

<!-- TODO: check the 84% wording against the spreadsheet -->

## What I learned

The automation expert's feedback surprised me most. The chatbot should return the whole catalogue, including journals and books published by lecturers, postgraduates and students when someone searches a name or title, not only book titles. It should also be an easier, less scary front door to the university's catalogue website. The expert mentioned library catalogue crawling, which I had not researched, and time constraints limited what I could do about it.

What I would do differently:

- **Research the domain earlier.** I would learn how library cataloguing works before designing the interface, so the interface sits on top of the right data from the start.
- **Go deeper.** The search and summary features worked as demonstrations but are far from useful in a real library. I would deepen them and polish the rest.
- **Test with dyslexic students.** This would be the natural next step, since the study relied on specialists and librarians.

The prototype is a first version of how the chatbot could look in future development.

## Recognition

The myHCI-UX FUSION Student Design Challenge 2026 asked teams to design responsible digital and AI solutions for cultural heritage and digital wellbeing, under the theme "Heritage in the Loop: Designing AI That Remembers and Cares". NeuroLib AI entered Track C, Mindful by Design, and won the Silver Medal overall across all three tracks, among 18 participating teams.
