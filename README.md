# Random Manhattan walk: AI-generated, unverified proofs

> **AI-generated and unverified.** The text in this repository was written by AI models and has been checked only by other AI models. No person has verified any of the proofs. Ahmed Bou-Rabee ran the AI agents that produced it and released it. The agents started from a ChatGPT text that Yuval Peres shared. They are not the authors of this text and do not take responsibility for its correctness or clarity. Do not cite it as a paper by them: see [How to cite this text](#how-to-cite-this-text).

This repository contains an AI-generated proposed proof that the quenched return exponent of the random Manhattan walk is $4/3$. AI agents run by Ahmed Bou-Rabee produced it on 17 December 2026, from 12:37 PM to 10:50 PM Eastern Time.

## The text

| Text (AI-generated, unverified) | Pages | Source | Checked by a person |
|---|---|---|---|
| [Quenched return probabilities and displacement for the random Manhattan walk](random-manhattan-walk.pdf) | 222 | [LaTeX](random-manhattan-walk.tex) | No |

The PDF lists no authors. Its first page carries the notice above and says how to cite the text. Every page carries the line "AI-generated text, not verified by any person". The section *Provenance of this text* says how and when the text was produced and what has been checked. The *Prompt transcript* after it reproduces the prompts exactly. Phrases such as "we prove" in the text are the models' wording and are claims, not verified results. The LaTeX source compiles on its own with three runs of `pdflatex`.

## Claimed results (AI-generated, unverified)

Orient each row and each column of $\mathbb Z^2$ independently by a fair sign. From each site the walk steps one unit along its row or along its column, with equal probability, in the direction of that line. The text claims the following. No person has verified these claims.

- The quenched return exponent is $4/3$ almost surely: $p_t(0,0)$ is of order $t^{-4/3}$, with matching upper and lower bounds at any prescribed confidence.
- The annealed return probability is also of order $t^{-4/3}$.
- The quenched displacement is of order $t^{2/3}$.
- The rescaled kernels and walks converge jointly to a unique limit, constructed as a measurable function of two Brownian paths. The annealed limit path is self-similar of index $2/3$ with stationary increments.
- An annealed local limit theorem holds, locally uniformly, with leading constants given by explicit formulas in the two Brownian paths. These constants have not been evaluated numerically.

Ledger, Tóth and Valkó ([arXiv:1802.01558](https://arxiv.org/abs/1802.01558)) proved bounds on the Laplace transform of the mean-square displacement and discussed the prediction that it is of order $t^{4/3}$. Bou-Rabee and Peres ([arXiv:2609.07621](https://arxiv.org/abs/2609.07621)) proved that the walk is transient for almost every orientation.

## How the text was produced

All times are Eastern Time.

- **11 December 2026, 6:49 to 8:21 PM.** An agent run by Bou-Rabee (OpenAI GPT-6.3 Astra in persistent mode, through Codex) wrote a manuscript with a proposed proof that the annealed mean-square displacement is of order $t^{4/3}$. Its proofs are the basis of Parts I–III of the text.
- **17 December, 9:54 and 10:45 AM.** Yuval Peres shared a ChatGPT page, *Return probabilities and quenched displacement for the random Manhattan walk*, and sent its LaTeX source. It adds twelve sections on return probabilities and displacement to the 11 December manuscript.
- **17 December, from 12:19 PM.** Bou-Rabee asked a Codex session (GPT-6.3 Astra, reasoning effort xhigh) to describe these results and to set a goal for a persistent agent. The session wrote a research brief.
- **17 December, from 12:37 PM.** One GPT-6.3 Astra agent in persistent mode, with helpers turned off, audited and repaired the 17 December text and extended it to a 243-page version.
- **17 December, 7:12 to 10:50 PM.** Three GPT-6.3 Astra agents ran three rounds of simplification. In each round each agent proposed simplifications on its own, the three exchanged critiques, one of them assembled a new version and the other two checked it. The version accepted at 10:50 PM is the text here.
- **18 December.** An AI agent (Anthropic Claude Opus 5.5) added the notice, the label on every page, the provenance section and the prompt transcript, and rewrote the abstract as a list of claims. It changed nothing else.

The prompts are in the folder [prompts](prompts):

| File | Contents |
|---|---|
| [1-annealed-agent.md](prompts/1-annealed-agent.md) | Opening message of the agent of 11 December |
| [2-codex-session.md](prompts/2-codex-session.md) | Bou-Rabee's messages to the Codex session of 17 December |
| [3-brief.md](prompts/3-brief.md) | The research brief that the persistent agent worked from |
| [4-persistent-agent.md](prompts/4-persistent-agent.md) | The messages sent to the persistent agent |
| [5-simplification-plan.md](prompts/5-simplification-plan.md) | The plan of the three rounds of simplification |
| [simplification](prompts/simplification) | The 27 prompts of the three rounds |

The prompts that Peres gave ChatGPT are not reproduced here.

## How to cite this text

Do not cite this text as a paper by Bou-Rabee or Peres. They are not its authors. Cite it as AI-generated, with the repository and the version date:

> AI-generated text, unverified. *Quenched return probabilities and displacement for the random Manhattan walk.* Produced with AI agents run by A. Bou-Rabee. Version of 17 December 2026. https://github.com/nitromannitol/Random-Manhattan-Walk

```bibtex
@misc{random-manhattan-walk-ai,
  author       = {{AI-generated text, unverified}},
  title        = {Quenched return probabilities and displacement for the random {M}anhattan walk},
  howpublished = {\url{https://github.com/nitromannitol/Random-Manhattan-Walk}},
  note         = {Produced with AI agents run by A. Bou-Rabee. Version of 17 December 2026},
  year         = {2026}
}
```

The double braces around the author make BibTeX print it as a single label.

This text will not be posted to arXiv. If we come to understand the arguments, we will write a human exposition, with its own authors, that cites this text and the people who produced it.

## License

The text is licensed under CC BY 4.0, as [LICENSE.md](LICENSE.md) says.

## Directed by

Ahmed Bou-Rabee chose the problem, wrote the prompts, ran the AI agents and released the text. Yuval Peres shared the ChatGPT text that the agents started from. They have not verified the proofs.
