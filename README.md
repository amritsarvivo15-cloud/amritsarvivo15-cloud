# Hi, I’m Nishant Chawla

I work in corporate travel onboarding and build software under **NiXantintel**. I’m interested in how people check an AI answer, especially when the question and the source use different scripts.

[NiXant Search Intelligence](https://www.nixant.in/) · [Open-source work](https://github.com/amritsarvivo15-cloud/indic-source-check) · [Releases](https://github.com/amritsarvivo15-cloud/indic-source-check/releases)

## Can you trust the citation?

Suppose you ask **“गीता २.४७ का अर्थ क्या है?”** and the app links to **Gita 6.26**. Even a fluent answer can send you to the wrong verse.

I maintain [**indic-source-check**](https://github.com/amritsarvivo15-cloud/indic-source-check), an offline JavaScript toolkit that catches this mismatch. It also checks for citations carried over after a topic change and flags unsupported quotations when a source lookup fails.

| Example | What the checker reports |
| --- | --- |
| गीता २.४७ → Gita 2.47 | Same verse across scripts |
| गीता २.४७ → Gita 6.26 | Wrong source |
| A new topic still shows the previous verse | Stale source |

### Try it locally

Use Node.js 22 or 24. The tests use synthetic examples and need no API key.

```sh
git clone https://github.com/amritsarvivo15-cloud/indic-source-check.git
cd indic-source-check
npm test
npm run example
```

[View automated checks](https://github.com/amritsarvivo15-cloud/indic-source-check/actions/workflows/test.yml) · [Read the integration guide](https://github.com/amritsarvivo15-cloud/indic-source-check#use-in-another-app)

## Help improve Hindi and English citation checks

[Try a two-case integration test and share your results](https://github.com/amritsarvivo15-cloud/indic-source-check/issues/1).\n\nIf your app formats a reference differently, [open an issue](https://github.com/amritsarvivo15-cloud/indic-source-check/issues/new) with a short synthetic example, what you expected and what the checker returned. Please leave out private conversations and credentials.
