### Hi, I'm Lollygag

I fix bugs and build features in open-source AI tools, and make small apps for people I know.

**Open source.** I've had nearly 100 pull requests merged since the start of December ([see them all](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AXAE-A-Xii+-user%3AXAE-A-Xii&type=pullrequests)). A few I'd show first:

| Project | What changed |
|---|---|
| [Paca](https://github.com/Paca-AI/paca), an open-source alternative to Jira | AI assistants can connect to it over the internet (experimental): the [remote server](https://github.com/Paca-AI/paca/pull/927), the [OAuth 2.1 sign-in](https://github.com/Paca-AI/paca/pull/944) and [ways to revoke access](https://github.com/Paca-AI/paca/pull/963) |
| Paca | [An AI agent's edit is no longer silently overwritten](https://github.com/Paca-AI/paca/pull/988) when a person has the same document open |
| [TransformerLens](https://github.com/TransformerLensOrg/TransformerLens), for looking inside language models | [Attention scores on OPT, XGLM and GPT-Neo](https://github.com/TransformerLensOrg/TransformerLens/pull/2156) were really probabilities, with no warning. Now they're the real scores |
| [SAELens](https://github.com/decoderesearch/SAELens), for training sparse autoencoders | The newer `SAETransformerBridge` can [leave out special tokens](https://github.com/decoderesearch/SAELens/pull/843), as the older class already could |
| [DeepTutor](https://github.com/HKUDS/DeepTutor), an AI tutor | [A reminder that reached nobody is tried again](https://github.com/HKUDS/DeepTutor/pull/3803) instead of being lost |
| [LightRAG](https://github.com/HKUDS/LightRAG), search over your own documents | [RTF files are read as text](https://github.com/HKUDS/LightRAG/pull/5148), so names like 张伟 and München survive |

I have the triage role on Paca.

**Projects**

- [**WA Decryptor**](https://github.com/XAE-A-Xii/whatsapp-listings-extractor): an Android app I built for my father. It turns property messages in WhatsApp groups into a clean spreadsheet, entirely on the phone.
- [**Whittle**](https://github.com/XAE-A-Xii/whittle): a hackathon project I worked on. An agent that tests and fine-tunes open models, and stops at the cheapest one that's good enough for the job.
- [**Gurugram sectors map**](https://github.com/XAE-A-Xii/expressway): an interactive map of the city's sectors, with the data to download, cleaned up from official government maps ([open it](https://expressway-wheat.vercel.app)).

**How I work.** I use AI coding tools, mostly Claude Code, and say so in my pull requests. I test what I change, and describe only what I've actually run.
