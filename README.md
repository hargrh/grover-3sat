<picture><source media="(prefers-color-scheme: dark) and (max-width: 640px), (prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 940px)" srcset="docs/banner-narrow-dark.svg"><source media="(max-width: 640px), (min-width: 768px) and (max-width: 940px)" srcset="docs/banner-narrow-light.svg"><source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.svg"><img src="docs/banner-light.svg" alt="Grover's search for a logic puzzle on a real quantum computer. Individual coursework at RPI, fall 2026." width="100%"></picture>

**Can a real quantum computer find the answer to a small logic puzzle?**
I tested it on IBM's ibm_rensselaer machine in fall 2026, using Grover's search on 3-SAT formulas (lists of true/false rules that must all hold at once). The general circuits did no better than guessing, and one hand-simplified circuit for one formula found the answer 91% of the time.

This page is a write-up only. The work was graded coursework, so the code and the written answers are not published. · [Back to my profile](https://github.com/hargrh)

## What I found

| Test | Result |
|---|---|
| Circuit that checks a formula, compared with an ordinary check | Agreed on every possible input, for all four test formulas |
| Grover's search in simulation, no noise | Within 0.5 percentage points of theory |
| General circuit on ibm_rensselaer, one 3-variable formula (326 two-qubit gates) | Right answer in 24.7% of 10,000 shots. Random guessing gives 25% |
| Simplified circuit for the same formula (11 two-qubit gates) | Right answer in 90.7% of 10,000 shots |
| An ordinary solver (CaDiCaL) on random 100-variable formulas | About 6 milliseconds |

<img src="docs/hardware-counts.png" alt="Bar chart of 10,000 shots per circuit. The general circuit gives all eight answers about equally often. The simplified circuit gives the two correct answers, 000 and 111, 4,686 and 4,386 times." width="560">

*The general circuit (grey) returns every answer about equally often, which is noise. The simplified circuit (blue) lands on the two correct answers in 9,072 of 10,000 shots.*

## How it works

1. **Turn the formula into a circuit.** Each rule gets one helper qubit that records whether the rule holds. The circuit marks an answer only when every rule holds.
2. **Search.** Grover's algorithm starts with all answers equally likely. Each round marks the correct ones and raises their odds.
3. **Run it three ways.** Theory, noiseless simulation, and the ibm_rensselaer quantum computer at 10,000 shots per circuit, all compared with random guessing.
4. **Simplify one formula.** This formula is true only when all three variables are equal. Checking that directly needs no helper qubits, so the circuit drops from 10 qubits to 3 and from 326 two-qubit gates to 11. The three physical qubits were chosen from the machine's own error data.

A separate step timed two ordinary solvers (brute force and CaDiCaL) on random formulas and compared them with the projected length of the Grover circuit.

## Limits

- **One formula, one round.** The 91% is one 3-variable formula at one Grover round. That is only 8 possible answers.
- **The shortcut does not carry over.** The simplification used that formula's own structure. It is not a method for other formulas.
- **The general circuits failed on hardware.** All four test formulas (3 to 5 variables, 326 to 2,789 two-qubit gates) stayed at the random-guessing level. Every gate adds a little error, and hundreds of gates add up to noise.
- **No speedup.** Grover's search is faster than brute force on paper, but a modern ordinary solver still wins. My estimate for a 100-variable formula was about 200,000 years of Grover rounds even on a perfect machine at 100 nanoseconds per circuit layer, against about 6 milliseconds for CaDiCaL.
- **AI help.** I designed the circuit and the simplification and ran the experiments. An AI assistant helped write the code.

## What is in this repo

| File | What it is |
|---|---|
| `README.md` | This write-up |
| `docs/hardware-counts.png` | The measured counts from ibm_rensselaer for the general and the simplified circuit |

Tools used: Python, Qiskit, IBM Quantum and the CaDiCaL solver.

Harry Hargreaves. Rensselaer Polytechnic Institute, November to December 2026.
