# Transformer Turns and Voltage Problem Solver

A problem-solving study tool for transformer turns and voltage ratios, step-up and step-down checks, with worked steps and practice questions.

## Live page

Open the solver: https://samirhail917-collab.github.io/transformer-turns-voltage-problem-solver/

## What it does

- Finds any one of Vp, Vs, Np or Ns from the other three.
- Shows the rearrangement for the chosen unknown.
- States whether the transformer is step-up or step-down.
- Checks that Vs/Vp equals Ns/Np.
- Includes common mistakes and three practice questions with revealable answers.

## Formula

`Vs / Vp = Ns / Np` for an ideal transformer.

## Why it is built this way

Public GitHub issue feedback shaped the design, and the reporters are credited here with thanks. No code was copied from those projects; this is an original single-file implementation.

- Dfinitski's public issue "Add a Transformer Calculator" in KenLotts' repository (issue #17) asked for a turns-ratio calculator covering primary and secondary voltage and turns, which is the four-unknown design used here.
- Krunal-Koradia's public issue requesting a transformer calculator (issue #5) similarly pointed to primary/secondary confusion, so the page labels input (primary) and output (secondary) and adds a step-up/step-down check.

## Feedback

Please use this repository's Issues page to report unclear steps or practice questions you would like added. Issue reporters who improve the tool will be credited in this README.

## Licence

MIT. See [LICENSE](LICENSE).
