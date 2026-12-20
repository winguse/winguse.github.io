---
title: "Thoughts on Using Voice Assistants Recently"
date: 2026-12-19 19:17:00 -0800
---

### The Baby Arrived

As a data-collecting enthusiast, and also because the pediatrician will ask for it, I decided to collect all kinds of baby-care data. On GitHub I found Sprout Track, an open-source baby tracking project that is highly polished, has a clear data structure, covers the full chain of records such as feeding, diaper changes, and sleep, and offers an open API. So I deployed it locally within the first day or two after the baby was born.

### Pain Points Emerge

Recording is often a hassle: usually I only have time to log things after changing the diaper and finishing the feeding. And at 3 a.m., holding the baby with both hands occupied, every step—unlocking the phone, opening the app, filling in a form by hand—is a costly bit of friction.

So I turned to voice assistants. Conveniently, Gemini on the Pixel I bought this year isn't as dumb as Siri, and it actually does a really good job with mixed Chinese-English speech. So I vibe-coded an MCP server and tried to connect it to the Google Pixel (Gemini), hoping for a purely voice-driven, hands-free way to log data. But I ran into the permission moat of big-tech general-purpose assistants:

* **Hands-free doesn't work**: For security and compliance reasons, the Pixel locks down hands-free invocation of third-party MCP from the lock screen or in the background. You must unlock the screen, stay in the foreground, and manually confirm before it executes.  
* **An industry-wide issue**: Apple's Siri goes without saying—it can't even handle mixed Chinese and English, let alone MCP.

In real "high-frequency" and "concurrent" scenarios, what holds things back isn't the LLM's semantic understanding, but ecosystem admission and the security locks at the device entry point.

### A Geek's Breakthrough

Since the general-purpose on-device entry point is a dead end, I turned to Home Assistant (which was also suggested by Gemini) and built a local voice pipeline on the open-source ecosystem: **ASR (speech recognition) + LLM (semantic understanding and tool calling) + TTS (speech synthesis)**.

I also happen to have an idle Android phone. As Gemini pointed out, its microphones (several of them) and speaker are far better than buying an ESP32-like piece of hardware for a few dozen dollars, and it takes much less tinkering. So I had Antigravity deploy it locally for me. This setup calls the local API and toolchain directly, bypassing the phone's lock-screen restrictions, while keeping the baby data and household voice local to protect privacy.

But I have to be honest about its shortcomings compared with commercial end-to-end voice models:

1. **Cascade latency**: ASR, LLM, and TTS are called serially, and combined with local inference and network scheduling, the overall response latency is higher than end-to-end solutions.  
2. **ASR homophone errors**: Chinese speech recognition still misrecognizes homophones or proper nouns. For now I mainly rely on the LLM's strong semantic understanding and contextual constraints as a fallback to correct them.  
3. **TTS flaws**: Local synthesis still drops words, misplaces stress, or breaks sentences awkwardly in long sentences or with polyphonic characters.

### The Scissors Gap and the Future

At its core, this is the era's scissors gap of "big companies hold the bottom line, small teams glue things together."

Tech giants serve billions of users, and every time they open up system permissions, lock-screen wake-ups, or background writes, they amplify security and compliance risks. Big companies must hold the line and proactively subtract features, yet the real needs in vertical scenarios don't disappear.

In the past, connecting speech recognition with heterogeneous toolchains required a full team. Now, with mature open-source projects, complete APIs, and the LLM as semantic glue, individual geeks and small teams can build a closed loop at very low cost. There's no need to compete on foundation models; just target a specific pain point and, in that particular scenario, you can build a tool that feels better than the big companies' general-purpose assistants.

But is this a new startup opportunity? I honestly hardly dare to say. In the past, maybe the answer was: what big companies do poorly, small companies can do better and more finely. But now it's really hard to say, because the cost of building a product keeps dropping, which means industry barriers are very low, so the same idea may be pursued by many people, indirectly turning a blue ocean into a red ocean. But this is also the best of times, because as long as you have ideas and taste, you can build good products.

Written at the tail end of 2026—let's look forward to what 2027 will bring.
