---
title: "Code as Weights and Biases"
date: 2026-12-20T00:00:00+00:00
author: Mark Simpson
layout: single
tags:
  - ai
  - llm
---

## Code is turning into its own flavour of Weights and Biases
Years ago, around the time ChatGPT 3.5 burst onto the scene, I was at a friend's birthday party. I was a bit tipsy, but I do remember explaining to someone that [neural networks are made up of weights and biases that encode "stuff"](https://en.wikipedia.org/wiki/Neural_network_(machine_learning)) and that I felt somewhat incredulous about us leaning more into this way of developing software.

From [BBC News](https://www.bbc.co.uk/news/articles/cr0qjxl5dkwdo) (Dec 2026):
> Anthropic boss Dario Amodei has said the artificial intelligence giant and other technology firms do not know what happens inside AI models.
> 
> "A lot of data is thrown into these AI models, and they sort of learn in this self-organising way, we don't know how they work, right?" he told the BBC's US news partner CBS.
>
> "It's a little bit more like growing a plant than it is like designing a bridge," Amodei said in an interview broadcast on the 60 Minutes programme on Sunday.

## How do you know it works, and how do you fix it?
To me, the idea that you just ship a bunch of opaque, inscrutable 1s and 0s and call it a day seemed ... like a collective shrug. Imagine walking into a meeting on Monday and saying, "Oh, sorry my latest update had some problems and the driverless car software rollout killed 40 pedestrians over the weekend, I guess I'll just fuck about with it a bit, shuffle a few 1s and 0s around and the next version should be great". It's obviously a bit more complicated than that (tm), but still.

If the "code" and the behaviour are inscrutable (and yes, even the frontier AI labs are on record as saying they don't fully understand the inner workings of anything but toy models), all you can really do is test the observable behaviours of the software to make sure it works. It doesn't feel like a great place to be. But here we are.

Even worse, since LLMs themselves are probabilistic (behaviour-wise), [we often must use LLMs to ... test LLMs. It's LLMs all the way down](https://www.anthropic.com/research/demystifying-evals-for-ai-agents).

## Back then it was just neural networks, but now ...
Back in 2023 (and living a comparatively charmed life), I thought, "At least us software engineers working on mainstream software still write and review our code by hand". Fast forward 3 years and ... that didn't age well, did it?

Everywhere I look, SEs are attached to clankers; they write less of "their" code, review less and risk understanding less still. Even the people who tutted under their breath and said "show me the evidence" are giving in, carried along by a tide of "company X does it, we should do it, too". Automation fatigue means even the most well-meaning employee will give up and approve code they didn't read or understand.

## If you don't read the code, it might as well *be* weights and biases
And now here we are: much of traditional software development is drifting inexorably towards being _treated_ like it's a black box. Yes, you can still open the source and read it, understand it and edit it, but if you don't bother and instead rely on testing the observable behaviour of the software, the code might as well be weights and biases.

## Addendum: yes, the models are improving
As the LLMs get better at programming, I'm hearing less and less said about the (previously important) distinction between LLM-assisted software engineering and vibecoding (a term with pejorative connotations if you're a professional software engineer).

In my opinion there's still a chasm between the two things, but I have definitely noticed a shift in attitudes in the latter half of 2026 as the models improve. Things are feeling a lot more vibe-y now, even if people don't use that particular word to describe it.

**Caveat**: I'm still limited to working part-time due to Long COVID woes, so I'm not the best-placed person to judge the march of "progress".

From my perch, the models are certainly improving and the results are more sensible-looking (I judge this mostly based on how much of a face I pull when I open the diff). However, I can still wring noticeably better results out of the latest models by reading the diff and telling them to be less shit.

On the job, we mostly use GitHub Copilot, which allows me to use _America's Next Top Large Language Model_ (or a cheap one). If I allow Copilot to choose the model for me, it tends to use either GPT 6.x Sol or Terra. I recently asked Gemini Neon (medium effort) to make the same changes in its own branch, and the quality was better. It was less hand-wavy and the code was more readable. And yet it was still not what I would write. I cranked the handle a few more times until I was happy.

I just wonder when we'll be ordered to stop bothering because it's Good Enough (tm) and our puny human meddling is getting in the way of Progress.

## Is it going to matter?
Viewing things through a human lens, I kept thinking that -- to be fully relevant -- coding models would need to tackle design / architecture and avoid building technical debt.

My analogy was a daft one: if you asked an LLM to create a representation of a human doing something (e.g. a woman looking off into the distance with a hand raised like a catalogue model), it would create a passable-looking simulacrum of a human. The model would have all of the surface-level detail you expect, but if you looked inside, you'd find that she doesn't have the architecture of a human -- no skeleton, muscles, fat, blood vessels etc. Instead, everything is merged together into some sort of nightmare fusion of kebab meat. She basically has no architecture. If you wished to re-pose her to e.g. shoot a basketball, her limbs would snap like twigs because they aren't designed to articulate! But re-pose her the LLM would. Just put some tokens in the meter.

What I am describing is basically the human equivalent of [Claude Code's own source code](https://techtrenches.dev/p/the-snake-that-ate-itself-what-claude). It's hack upon hack upon hack of complete AI-pilled breathlessness. And yet it (mostly) works. We live in interesting times.
