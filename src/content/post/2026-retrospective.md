---
title: "2026: six SaaS products planned, seven tray apps shipped"
description: "My 2026 in review: helping my family build a home in Brazil, seven Rust tray apps, GPT-2 in plain C#, and Bangkok instead of Europe."
publishDate: "2026-12-24"
tags: ["retrospective", "ai", "saas", "open-source"]
---

In December 2025 I left Seven Peaks Software, where I ran a 60-engineer department, and went back to Brazil to help my family build their home in the Nordeste. After that, the plan was to move to Europe.

I also started building websites and software to solve my own problems. The goal I set for the year was about six SaaS products, using AI for as much of the work as I could.

I didn't move to Europe, and I didn't ship six SaaS products.

## The coding came back

I track my computer time with RescueTime. From January to March it logged 534 hours of software development, more than in all of 2025. February looks inflated, so I don't trust the exact number, but I do trust the direction. My calendar used to be one-on-ones, hiring and planning. This year it was mostly an editor and a few coding agents.

The pace didn't last. From April it dropped to somewhere between 30 and 60 hours a month.

## What I shipped

**Seven tray apps.** Small, free and open source, written in Rust for Windows and macOS:

- [Cota](https://josebarbosa.dev/cota/) shows your Claude usage limits.
- [Sua Vez](https://josebarbosa.dev/suavez/) tells you when a coding agent is waiting for you.
- [Porta](https://josebarbosa.dev/porta/) lists what's listening on your ports and lets you stop it.
- [Cantos](https://josebarbosa.dev/cantos/) gives you hot corners with actions you pick.
- [Cafe](https://josebarbosa.dev/cafe/) keeps the computer awake.
- [Luz](https://josebarbosa.dev/luz/) warms the screen at night.
- [Sonus](https://josebarbosa.dev/sonus/) puts a volume slider on every app.

None of them is a SaaS product, so none of them counts toward the six.

**[Thai Dividends](https://josebarbosa.dev/thaidividends).** A calendar of ex-dividend and payment dates for stocks on the Thai exchange, in English and Thai. I invest for dividends, so this one is close to home.

**[Terna](https://terna.josebarbosa.dev).** Training, food and recovery in one app, because building muscle takes all three. The web version is live. I log my own meals in it, and I still find food logging hard, so making it quicker is high on my list.

## What I didn't finish

[Vera](https://josebarbosa.dev/portfolio/#vera), which enriches company data, and my [.NET SaaS template](https://josebarbosa.dev/portfolio/#dotnet-saas) are both still in progress. [Guilda](https://guilda.josebarbosa.dev), a self-hosted company staffed by AI agents, has a waitlist and no release yet.

With coding agents, starting a product is cheap. With my recent apps I jumped straight into code. I'm changing that: the problem, the solution and the screens come first, and the code after.

## GPT-2 in plain C#

In November I spoke at .NET Conf Thailand, the conference I've helped organize for years. The talk was "No Magic: Building GPT from Scratch in C#".

I use LLMs every day, and for a long time I had no idea what was going on inside them. So I built one in the language I know best: GPT-2 small, 124 million parameters, using `float[]` arrays and `for` loops with no ML framework. It loads OpenAI's real weights, and its output matches the Python version to about four decimal places. On a MacBook M4, CPU only, it writes over 100 tokens per second.

The code is on GitHub: [kidchenko/dotnet-gpt2](https://github.com/kidchenko/dotnet-gpt2). If you can read a `for` loop, you can read it.

## Back to Bangkok

I spent the first months of the year in Pernambuco, with my family and the house. Europe was supposed to come next. Instead, in June I moved back to Bangkok.

Away from the keyboard, I kept lifting, started weekly dance classes, and took up making candles and soap.

## 2027

- Get Terna onto phones, with v1 kept small.
- Take Vera and the .NET SaaS template to paying customers.
- Design first, then code.

If you're building something similar, or want to talk about any of this, [write to me](https://josebarbosa.dev/contact/).
