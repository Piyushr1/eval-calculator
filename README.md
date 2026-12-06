# Eval Sample Size Calculator

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24896007.svg)](https://doi.org/10.5281/zenodo.24896007)

**How many questions does your eval need?** A sample-size calculator for AI evals that accounts for grader mistakes.

**Live tool:** https://piyushr1.github.io/eval-calculator/ (also on [Hugging Face Spaces](https://huggingface.co/spaces/piyush-41/eval-calculator))

[![How many questions does your eval need? 3,323 questions with a grader that's wrong 10% of the time, versus 870 with a perfect grader.](og-image.png)](https://piyushr1.github.io/eval-calculator/)

## Why

Standard sample-size math assumes every answer is graded correctly. Real graders — a golden set, human raters, an LLM judge — make mistakes. Those mistakes shrink the gap you observe between two versions, so you need more questions to detect a real improvement.

Example: to detect 82% → 85% on shared questions, a perfect grader needs about 870 questions. A grader that is wrong 10% of the time in each direction needs about 3,323.

## What you enter

- **The improvement:** current and target accuracy, as a perfect grader would measure it.
- **Your grader:** how often it fails correct answers and passes incorrect ones. Estimate both from a grading audit.
- **The comparison:** same questions for both versions (paired) or separate question sets, how often the versions disagree, and whether grader mistakes on the same question are shared or independent.
- **Power and significance level.**

It reports the questions needed with your grader and with a perfect one, and the smallest improvement you can detect with the questions you already have. Settings can be shared as a link.

## How it's calculated

- The grader's observed pass rate is `f + J × true accuracy`, where `f` is the share of incorrect answers it passes and `J = (share of correct answers passed) + (share of incorrect answers failed) − 1`. The true gap shrinks by a factor of `J`.
- **Separate questions:** two-proportion normal approximation, using the pass rates the grader will report.
- **Same questions:** McNemar's test, using the observed disagreement after grader mistakes.

**Assumptions:** mistakes are random and treat both versions the same (if your grader favours one version, more questions won't fix it — audit the grader first), and error rates are treated as known (estimates from a small audit add uncertainty).

## Background

Companion to the article [Why your eval result is probably wrong: too few questions and a grader that makes mistakes](https://www.inferentia.in/p/eval-sample-size-and-grading-errors) on [Inferentia](https://www.inferentia.in/).

## Run locally

It's a single static page with no build step. Open `index.html` in a browser.

## Citation

If you use this calculator, please cite it: Ranjan, P. *Eval Sample Size Calculator*. Zenodo. https://doi.org/10.5281/zenodo.24896007 (or use "Cite this repository" on GitHub).

## Author

Built by [Piyush Ranjan](https://piyushr1.github.io/). Feedback and issues welcome.

## License

[MIT](LICENSE)
