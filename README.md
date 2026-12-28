### Hi, I'm Lollygag

I fix bugs and build features in open-source AI tools. I like explaining how things work, so here are four things I've worked on, each as a short lesson.

#### 1. You and an AI edit the same page. Whose change survives?

You open a document. While you're typing, an AI agent changes the same document. Then you save.

Before, your save replaced the whole page, so the agent's change could disappear and nobody was told.

Now **your save says which version it started from.** If the page has changed since, the server says no. The editor tries again if nothing would be lost. If something would, it warns you and keeps your text until you decide.

→ [Paca #988](https://github.com/Paca-AI/paca/pull/988), in an open-source alternative to Jira

#### 2. How do you let an AI into your account without giving it your password?

Think of a hotel key card. It opens your room, it stops working after a while, and reception can cancel it without changing the lock.

OAuth works like that. You sign in yourself and approve the assistant, and it gets **a key of its own**. You can cancel that key whenever you like, and the assistant never sees your password.

→ I built this for Paca in three steps: [the server AI assistants connect to](https://github.com/Paca-AI/paca/pull/927), [the sign-in](https://github.com/Paca-AI/paca/pull/944) and [cancelling a key](https://github.com/Paca-AI/paca/pull/963). It's experimental.

#### 3. When is a score not a score?

As a language model reads, it scores how much each word so far matters right now. Then it squashes the scores into shares that add up to 1.

TransformerLens lets researchers look at both. But on three families of models, it showed the shares where the scores should be, with no warning. Here is one tiny test model, rounded:

| | Word 1 | Word 2 | Word 3 | Word 4 |
|---|---|---|---|---|
| What it showed | 0.00 | 0.00 | 0.00 | 1.00 |
| The real scores | 0.77 | -0.17 | -4.09 | 25.80 |

In the top row, the first three words look the same. **The real scores show they aren't.**

→ [TransformerLens #2156](https://github.com/TransformerLensOrg/TransformerLens/pull/2156), a tool for looking inside language models

#### 4. What happens to a reminder when nobody's home?

You ask an AI tutor to remind you at 3 pm. At 3 pm, the AI model is down.

Before, the reminder was deleted anyway, and you never knew. Now it's tried again after 1, 5 and 15 minutes.

→ [DeepTutor #3803](https://github.com/HKUDS/DeepTutor/pull/3803)

<details>
<summary><b>Your turn:</b> if a reminder fails halfway through, should it always be tried again?</summary>

No. If it had already done something, like sending half the message, a second try could do it twice. So it's only tried again when nothing can be repeated.

</details>

---

**More of my work.** 100 pull requests merged in 13 projects since the start of December ([see them all](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AXAE-A-Xii+-user%3AXAE-A-Xii&type=pullrequests)). I have the triage role on Paca.

**Things I've worked on**

- [**WA Decryptor**](https://github.com/XAE-A-Xii/whatsapp-listings-extractor): the same flat gets posted again and again in WhatsApp groups. How do you find what's really for sale? I built this Android app for my father. It turns those messages into one clean spreadsheet, entirely on the phone.
- [**Whittle**](https://github.com/XAE-A-Xii/whittle): do you always need the biggest AI model? This hackathon project tests and fine-tunes open models, and stops at the cheapest one that's good enough for the job.
- [**Adtopia**](https://github.com/EvaLin2951/Adtopia): a team project. AI agents study which short videos do well and make ads for a brand, and a person approves each one. Parts of the code come from [Nomen](https://github.com/aiden-guan/Nomen).

**How I work.** I use AI coding tools, mostly Claude Code, and say so in my pull requests. I test what I change, and describe only what I've actually run.
