---
layout: post
title: "Vulnerability Research LLM Observations for December 2026"
date: 2026-12-14
permalink: /vr-llm-observations-2026-dec
---


A couple of days ago I published my LLM observations with a specific emphasis on Vulnerability Research on [Twitter](https://x.com/Shiftreduce/status/2131812586345910581).
The post got a bit of traffic, which was nice but not why I posted it. I wanted to hear where people disagree with me.

LLM and especially LLM with Cyber is moving fast nowadays. Last March I did not believe a local open weight model or a frontier model
can reliably exploit the [epoll uaf I wrote about](/epoll-uaf).
Nine months have passed and I now believe, though I have not tried it on that bug, that GLM 5.4, Opus 5.5 and GPT 6 Astra can solve this problem almost autonomously. In July I [handed a sibling bug in the same file to an agent](/epoll-uaf-agent) and it got to a root shell.
There is a question of cost here, how much it would take to discover, exploit, maintain and deliver this item, but that is a question I do not know how to assess and do not want to.

LLMs [are smarter than me](https://geohot.github.io/blog/jekyll/update/2026/11/30/ai-is-smarter-than-me.html). They don't have my exact knowledge or my experience, and I'm not a skilled researcher to begin with, but a decent open weight model will likely do better work than I do when we work together. They still need a human in the loop.

I'd like to share my observations here in this blog, I will focus on the concrete bullets rather than all the points I provided.


Disclaimer: I don't have any academia experience and most of my knowledge is from talks with friends and reading papers online and ofcourse - experimenting, I love making experiments.

### 1. Phantom gradients are amazing.
I discovered Phantom Gradients as part of reproducing [DoubleAI's research](https://www.doubleai.com/research/can-llms-redesign-themselves-as-they-train) and they are a way to emphasize unmet demand in a LLM. I find this topic as a good signal to see where
the model can easily make mistakes and the ability to train the model in those areas. It does not mean it would be possible, but it's an option.

Personally, I find DoubleAI's research frontier, and I hope to reproduce their work more often.

---

### 2. Frontier models can (likely) do 70% of the work, if not more :')
It takes an experienced researcher to reach 99% reliability, and I don't think frontier models can get there (today), but I'm happy to be wrong.

---

### 3. Looking for bugs is one thing and exploiting them is another, but bug lifetimes are much shorter than they were last year. An item in a chain that used to take months now takes half the time, and it might get burned a day later.

Building an item got faster and losing it got faster too. I'm just quoting [Maor Shwartz](https://medium.com/@maor_s/the-supply-chain-a-new-hope-the-era-of-ai-and-its-impact-8c8f399742cb) calls this capability volatility.

---

### 4. Closed knowledge and methods make a huge difference. Frontier labs haven't managed to extract them yet, but I expect that to change.

What is left is the method, and nobody wrote it down anywhere a model can read it. I don't expect that to hold, every time you run your process through a frontier model you are handing the process over.
Notice the breakthroughs in the Millenium problems and in vulnerability research. 
Closed knowledge is the only thing else and I expect that to change :) 

---

### 5. If you're not adopting RSI in any form or to any degree, you're losing the race.

---

### 6. Which experiment to run used to be a very hard question. Nowadays you can pursue almost any research direction at minimal cost.

Research used to be a question of which experiment was the most effective one to run, and making a mistake cost a lot. Nowadays you can just run all of them in a few days and get concrete results.

The old cost was not compute, it was the weeks you lost on the wrong branch. Now being wrong costs a few days of tokens and the hard part is reading the results honestly.

---

### 7. Neuron activation is pretty amazing but it is still the 1%.

Steering gets at what is already in the model, it does not teach it anything new. [Sauers showed](https://x.com/Sauers_/status/2114469129835217321) that pushing a single neuron grew the J-space by making the residual stream more J-lens-shaped, the workspace capacity itself never grew.

---

### 8. You're not training a foundation model if they already know English.

Some cyber companies announce a foundation model for security and what is underneath is somebody else's open weight checkpoint with some layers stripped, a post training pass, and an SFT set built out of scraped writeups. Some of that is good work and I am not dismissing it, it is just not training a foundation model :') 

---

### 9. All of this is going to change in the next 6 months :')




-----

Full list:
0. Phantom gradients are amazing.
1. Frontier models can (likely) do 70% of the work, if not more :')
It takes an experienced researcher to reach 99% reliability, and I don't think frontier models can get there (today), but I'm happy to be wrong.
2. Looking for bugs is one thing and exploiting them is another, but bug lifetimes are much shorter than they were last year. An item in a chain that used to take months now takes half the time, and it might get burned a day later.
3. Closed knowledge and methods make a huge difference. Frontier labs haven't managed to extract them yet, but I expect that to change.
4. Local models with high VRAM are good enough; a skilled researcher doesn't need Astra or Mythos/Opus.
5. A harness really helps if you want to scale things up, but human feedback and LLM <-> human chat are 20x better.
6. If you're not running a battalion of agents (500 and beyond) on large problems, you're doing it wrong.
7. If you're not adopting RSI in any form or to any degree, you're losing the race.
8. If you don't post-train your own model with GRPO or PPO, you're losing the race.
9. Smarter models really help, although #7 and #8 are the 20%.
10. You might work on an item for months and have it vanish for any number of reasons, guardrails being one of them.
11. If you find an 0day with a frontier model, it won't be an 0day next week.
12. This doesn't mean you shouldn't use frontier models :')
13. End users have to adapt :')
14. I was expecting the bar for finding a vulnerability to go up, but there's just too much code being pushed and generated, too quickly.
15. Good luck to anyone trying to get into the field without a frontier model.
16. Working only with a local model means you're already losing.
17. Your special local harness isn't any different from anyone else's, unless your name is Tarjei.
18. Which experiment to run used to be a very hard question. Nowadays you can pursue almost any research direction at minimal cost.
19. Benchmarking models used to look lucrative but transformed into an AVTest grade (this does not mean they have a point or that they are not successful or a money printing machine).
20. Neuron activation is pretty amazing but it is still the 1%.
21. You're not training a foundation model if they already know English.
22. You have to measure your agents to figure out if they provide any value or not (re 5 and 6)
23. All of this is going to change in the next 6 months :')
https://x.com/Shiftreduce/status/2131812586345910581

