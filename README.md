### Hi, I'm Yechan (안예찬) 👋

I build **[FlowWork](https://flow-work.io)** in Seoul and ship products end to end, with coding agents (Grok models included) in the loop.

#### FlowWork AI phone agent: my main work

A Korean and English AI receptionist that answers the **phone, KakaoTalk and Naver TalkTalk** from a business's own SOPs, and books, changes and cancels appointments with tools.

- **Apprentice loop:** a senior staff member corrects one real call and approves the rule; the next call follows it. Every rule is versioned, reviewable and can be rolled back in one click.
- **Voice:** realtime speech-to-speech over LiveKit SIP with a provider-independent voice layer. **Grok Voice** completes our full Korean booking flow (book → move → cancel) in about one second per reply → [grok-voice-korean-eval](https://github.com/YechanAhn/grok-voice-korean-eval)
- **Back office:** order lookups, stock checks and cancel/return/exchange requests against the business's shops and CRM.
- Demo call and measured results: [flow-work.io](https://flow-work.io)

#### Open source

- **[grok-voice-korean-eval](https://github.com/YechanAhn/grok-voice-korean-eval)**: replays a Korean caller against Grok Voice in real time and scores the whole booking flow (tool calls, consent, relative dates, spelled names, language, invented promises, latency).
- **[boxtrace](https://github.com/YechanAhn/boxtrace)**: ocean container tracking on the carriers' own free APIs plus Korea customs. CLI, Python library and MCP server.
- **[fablodex](https://github.com/YechanAhn/fablodex)**: a `.handoff/` protocol so a planning agent and a coding agent can pass work back and forth without losing context.
- **[vibeproxy-token-sync](https://github.com/YechanAhn/vibeproxy-token-sync)**: fixes OAuth refresh-token rotation conflicts between Codex CLI, VibeProxy and Hermes.

#### Shipped

- **[복붙 Bokbut](https://bokbut.com)**: send text, links, photos and files between your phone and any PC browser. QR pairing, end-to-end encryption, no sign-up. Flutter (iOS/Android) + Next.js + Chrome extension + a realtime WebSocket relay. Live on the [App Store](https://apps.apple.com/kr/app/id6761185470) and [Google Play](https://play.google.com/store/apps/details?id=com.bokbut.bokbut) with a Pro subscription.
- **[K-Foodies](https://k-foodies.net)**: cooking instructions for Korean packaged foods that import stickers cover up, looked up by barcode through Korea's food-safety open APIs.

#### Also building

- A price radar for Korean public procurement: 나라장터 notices checked against real market prices.
- A two-agent Slack team where one agent plans and the other builds.

On X: [@yechanbro](https://x.com/yechanbro)
