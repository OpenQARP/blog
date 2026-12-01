---
title: "Grover's algorithm and a quantum shortcut through the code of life"
date: 2026-12-01
summary: "The instructions for life are written in a four-letter code, and the information it encodes is vast. Using OpenQARP and a simple DNA pairing problem, we show how Grover search raises the probability of finding a valid result from 6% to 96%."
authors: [antonio-marquez-romero]
thumb: dna
tags: [use-case, biology, grover-search]
---

The instructions for life are written in a remarkably simple four-letter
code. Yet the information it encodes is extraordinarily complex. The human
genome alone contains around three billion base pairs. Much of modern
genetics relies on deciphering the patterns and combinations within this
vast store of information, unlocking new ways to understand disease and
develop treatments. The challenge lies in the sheer scale and complexity
of genetic information. Can quantum computing offer a different way of
searching for these patterns?

In this post we look at Grover search, a quantum algorithm that increases
the likelihood of finding answers that satisfy a particular condition.
Using OpenQARP and a simple DNA pairing problem, we show how the algorithm
increases the probability of finding a valid result from 6% to 96%. These
are simulations that we can run today, without waiting for fault-tolerant
quantum computers.

Follow along in the
[accompanying notebook](https://github.com/OpenQARP/openqarp/blob/develop/examples/use_cases/biology_dna_search.ipynb),
which includes the complete code and checks.

## DNA: simple rules, overwhelming scale

DNA, short for deoxyribonucleic acid, is the molecule that stores the
genetic instructions living organisms use to grow, function, and reproduce.
Those instructions are written in a four-letter chemical alphabet: A for
adenine, C for cytosine, G for guanine, and T for thymine. These molecules,
called bases, form part of the building blocks that make up the long
strands of DNA found in all living things.

If you can imagine the structure of DNA as a long ladder, twisted from the
ends into a regular, repeating spiral, the pairs of bases form its rungs.
The rules governing these pairings are simple: A always pairs with T and C
with G. It is the sequence of these bases that encodes the genetic
information that distinguishes a fruit fly from an orangutan or a
geranium. While the architecture is simple, the scale is vast. If you were
to represent each base pair in the human genome with a pair of standard
house bricks, the resulting tower would stretch to the moon.

A central challenge for geneticists is identifying complementary regions
within DNA sequences. In applications ranging from genetic testing to gene
therapies, researchers are looking for particular sequences that could
bind to one another. Comparing sequences at different positions gives rise
to both complementary and non-complementary pairings. But even the
shortest DNA sequences give rise to vast numbers of possible combinations.

| Sequence length | Possible sequences |
|---|---|
| 2 bases | 16 |
| 5 bases | 1,024 |
| 10 bases | 1,048,576 |
| 20 bases | 1,099,511,627,776 |

Sophisticated algorithms already exist that can be applied to these
problems. However, where there is no efficient way to narrow down the
large space of possible solutions, searching quickly becomes
computationally overwhelming. This is the kind of problem for which Grover
search offers a fundamentally different approach.

## Grover search: a different approach

Grover search is one of the best-known quantum algorithms, with
applications that extend beyond genetics into cryptology, finance and
more. It addresses the problem of how to find an answer among a large
number of possibilities when you know how to recognise a correct answer
but not where to find it.

It exploits two properties of quantum computing: superposition, which
enables a system of qubits to represent many possible answers
simultaneously, and interference, which allows the algorithm to increase
the likelihood of finding correct answers while reducing the likelihood of
finding incorrect ones.

When searching for a single correct answer, the number of iterations
required by Grover search grows in proportion to the square root of the
number of candidates. For example, when searching for a single solution
among a million candidates, with no information to guide the search, we
would need to check half a million candidates on average. Grover search
could find the answer with high probability in around 785 iterations.

| Possible candidates | Classical checks (average) | Grover iterations (approx.) |
|---|---|---|
| 100 | 50 | 8 |
| 10,000 | 5,000 | 79 |
| 1 million | 500,000 | 785 |
| 1 billion | 500 million | 24,836 |

## Applying Grover search to DNA

The two strands of DNA are connected through a specific pairing rule: A
pairs with T, and C pairs with G. Suppose we choose two bases in order.
There are 16 possible combinations, but only four form complementary
pairs: A-T, T-A, C-G, and G-C. How could we use a quantum circuit to
increase our chances of finding one of these four pairs?

In this OpenQARP example we explore that question using Grover search. We
start with DNA's pairing rule, translate it into a quantum circuit, and
follow how the algorithm makes complementary pairs more likely to appear
when we measure the result.

The example is deliberately simple, with answers we can check using an
ordinary calculation. That lets us focus on the central idea: how a
familiar rule becomes the basis of a quantum search. Although large-scale
applications of Grover search may require fault-tolerant quantum
computers, we can already explore the principles behind the algorithm
using quantum simulation.

## The idea: change the odds before measuring

A qubit is a quantum bit: measuring it gives either 0 or 1. Together,
several qubits can represent a superposition of possible bit strings. In
our example, each string represents a pair of DNA bases. When we measure
the qubits, we obtain one of those pairs.

Grover search starts by giving every candidate the same chance of
appearing. Choosing two DNA bases in order gives us 4² = 16 possible
pairs. Initially, each has probability 1/16, or 6.25%. As only four pairs
satisfy the complementarity rule, our overall chance of finding a valid
pair is 25%.

The goal is to change the odds in our favour before we measure the qubits.
To understand how this works, we need to distinguish between a probability
and an amplitude. An amplitude is a number associated with each possible
outcome. In this example, amplitudes can be positive or negative, and
squaring them gives us the probability of measuring that outcome. Although
the sign of an amplitude makes no difference to its probability, it
matters when amplitudes interact. They can reinforce or cancel one
another, increasing or decreasing the chances of particular outcomes.
Grover search exploits this property.

Each iteration of Grover search uses two operations:

1. **Mark the valid pairs.** A quantum circuit, called an oracle, encodes
   the DNA pairing rule and flips the signs of the amplitudes associated
   with valid pairs. This distinguishes them from invalid pairs without
   measuring the qubits. By itself, the sign change leaves every
   probability unchanged.
2. **Turn that distinction into better odds.** A second operation, called
   diffusion, reflects each amplitude about the average amplitude. In our
   example, this amplifies the amplitudes of the valid pairs while reducing
   those of the invalid pairs to zero. In this simple example, the invalid
   pairs are cancelled out entirely.

Here is the arithmetic. All 16 amplitudes start at 1/4, because squaring
1/4 gives probability 1/16. The oracle changes the four valid amplitudes
to −1/4 and leaves the other twelve at +1/4. Their average is then 1/8.

Reflecting about the average means calculating twice the average minus
the old amplitude:

| Candidate | After marking | After diffusion | Final probability |
|---|---|---|---|
| Each valid pair | −1/4 | 2 × 1/8 − (−1/4) = 1/2 | (1/2)² = 25% |
| Each invalid pair | +1/4 | 2 × 1/8 − 1/4 = 0 | 0% |

{{< figure src="grover-steps.png" alt="Three bar charts of the 16 candidate pairs, one bar per pair. Initial superposition: all sixteen bars equal, 25% success. Step 1, mark the valid candidates: the four complementary pairs AT, CG, GC and TA point downwards, still 25% success. Step 2, amplify the valid candidates: only those four bars remain, twice as tall, 100% success." caption="One Grover iteration on the 16 candidate pairs: the oracle flips the sign of the four complementary pairs, and the reflection about the average then leaves only them." >}}

After just one iteration of Grover search, we have increased our
theoretical chances of finding a complementary pair from 25% to 100%. This
exact result comes from the particular proportions in our example; Grover
search does not always achieve a 100% success probability.

{{< bars title="One iteration changes the odds" note="ideal probability of measuring any complementary pair, four qubits, 4 valid pairs among 16 candidates" unit="%" highlight="After one iteration" >}}
Before amplification | 25
After one iteration | 100
{{< /bars >}}

Measuring the qubits still returns just one pair, chosen randomly among
the valid possibilities. By repeating the experiment we can observe how
frequently each pair appears.

## A minimal example: two bases, four qubits

OpenQARP allows us to construct an oracle, apply Grover search and examine
the resulting probability distributions. In the following examples, we
start with two DNA bases represented by four qubits, before extending the
search to four bases represented by eight qubits. The simplicity of the
DNA pairing rule allows us to verify the results independently and focus
on understanding the quantum search mechanism itself.

We will run an ideal simulation with OpenQARP and collect 20,000
measurements for our two-base example. The accompanying notebook includes
the imports, helper functions, and checks; the excerpts below follow its
main steps.

First, give each DNA base a two-bit encoding and record the complementary
pairs we expect:

```python
BASE_FROM_BITS = {(0, 0): "A", (0, 1): "C", (1, 0): "G", (1, 1): "T"}
COMPLEMENT = {"A": "T", "T": "A", "C": "G", "G": "C"}
EXPECTED = {
    "0011": "A-T",
    "1100": "T-A",
    "0110": "C-G",
    "1001": "G-C",
}
```

Two bits give exactly four encodings. Qubits q0 and q1 hold the first
base; q2 and q3 hold the second. For example, 0011 reads as 00 | 11, or
A-T. Order matters: T-A is a separate candidate.

Throughout this post, strings follow wire order: q0, q1, q2, q3.
OpenQARP's integer state labels give q0 the least significant position,
so 0011 corresponds to integer 12. Internal code uses `bits_to_label` for
that conversion. Reading the displayed string as an ordinary binary
integer would mix up the labels.

The helper `wire_bits` turns a displayed string into a tuple of bits, and
`decode` translates a tuple back into a base pair. The resulting
`good_states` list records the valid integer labels for reporting. It does
not build the oracle or tell the circuit which amplitudes to flip.

## Turn the pairing rule into an oracle

The encoding makes complementarity easy to recognise: complementary bases
differ in both bit positions. A's 00 becomes T's 11; C's 01 becomes G's
10.

We can check that condition with exclusive OR, abbreviated XOR. XOR is 1
when its two inputs differ. The oracle computes two such checks, flips the
phase when both pass, and then reverses the checks:

```python
oracle = SimpleBlock(4, name="DNA_complementarity")
oracle.cx(0, 2)  # Compute b0 XOR b2 in q2.
oracle.cx(1, 3)  # Compute b1 XOR b3 in q3.
oracle.cz(2, 3)  # Phase flip iff both complementarity conditions are true.
oracle.cx(1, 3)  # Uncompute q3.
oracle.cx(0, 2)  # Uncompute q2.
```

`SimpleBlock(4, ...)` holds a four-qubit circuit. A controlled-NOT gate,
written `cx`, flips its target bit when its control bit is 1. Thus the
first two gates temporarily put the comparison results into q2 and q3.

The controlled-Z gate, `cz`, multiplies the amplitude by −1 when both of
those temporary bits are 1. That is exactly the condition for
complementary bases.

The final two gates undo the comparisons. This uncomputation restores the
original base encodings while preserving the phase flip. The next stage
can now act on the candidate pairs without leftover comparison data. No
extra workspace qubits are needed.

## Amplify the valid pairs

With the oracle ready, we can ask OpenQARP to prepare the superposition,
apply Grover search, and sample the result:

```python
search = Grover(
    oracle,
    n_marked=4,
    good_states=good_states,
    primitive=Sampler(n_shots=20_000),
    engine=QarpEngine(seed=7),
).build()
distribution = search.run()
```

`n_marked=4` supplies the known number of valid states. For this
four-qubit search, it makes `Grover` choose one iteration. The notebook
checks that choice and verifies that all four search qubits are measured.

A shot is one measurement trial. `Sampler(n_shots=20_000)` collects
enough trials to estimate the probabilities, while `QarpEngine(seed=7)`
fixes the simulation's random seed for reproducibility. These shots repeat
the experiment; they are separate from the number of Grover iterations
within each trial.

`good_states` lets the result report the total probability assigned to
the labels we expect. The five-gate oracle supplies the actual marking
behaviour. Keeping those roles distinct matters: a correct-looking list of
labels would not rescue an incorrect circuit.

## What happened?

The returned distribution maps tuples of measured bits to sampled
probabilities. We can decode the expected outcomes and check each against
the ideal value of 0.25:

```python
for bit_string, expected_pair in EXPECTED.items():
    bits = wire_bits(bit_string)
    probability = distribution.get(bits, 0.0)
    assert decode(bits) == expected_pair
    assert abs(probability - 0.25) < 0.03
    print(f"{bit_string}  {decode(bits):>3}  {probability:.4f}")
```

The loop prints each wire-order string, its DNA pair, and its sampled
probability. It also checks the decoding and allows a deviation of less
than three percentage points from 0.25.

{{< figure src="two-base.png" width="620" alt="Horizontal bar chart of the sampled probability of the four complementary pairs after one Grover iteration with 20,000 shots and seed 7: A-T 25.175%, T-A 24.615%, C-G 25.025%, G-C 25.185%, and 0% for all twelve invalid pairs combined." caption="Sampled probabilities for the four complementary DNA pairs; all invalid pairs combined have zero sampled probability." >}}

In the executed 20,000-shot run with seed 7, all sampled outcomes were
valid. The four printed probabilities ranged from 0.2462 to 0.2519, close
to the ideal 0.25.

Checking only the four expected outcomes would leave a gap. The notebook
separately sums the sampled probability on every invalid pair and requires
it to be below 1%. It also requires the reported total valid probability
to exceed 99%. These are validation tolerances, not predictions of a
physical device's error rate.

## Extend the rule to four-base strings

The supplied example also searches strings of four bases using eight
qubits. Its rule groups positions into two separate pairs: bases 0 and 1
must complement each other, and bases 2 and 3 must complement each other.
Thus ATCG is allowed because AT and CG both pass. There is no additional
condition between the middle T and C.

There are 256 possible strings and 16 allowed ones. The notebook's
`build_complementarity_oracle` helper repeats the comparison pattern for
each pair, uses a multi-controlled Z gate to flip the phase only when
every comparison passes, and then uncomputes the comparisons.

With that helper and the encoding helpers defined in the notebook, the
extension is:

```python
n_bases = 4  # Change this value to test different numbers of bases (must be even).
valid_chains = valid_complementary_chains(n_bases)
valid_chain_bits = {encode_sequence(chain) for chain in valid_chains}
valid_chain_labels = [
    bits_to_label(encode_sequence(chain)) for chain in valid_chains
]

chain_oracle = build_complementarity_oracle(n_bases)

chain_search = Grover(
    chain_oracle,
    n_marked=len(valid_chain_labels),
    good_states=valid_chain_labels,
    primitive=Sampler(n_shots=20_000),
    engine=QarpEngine(seed=11),
).build()
chain_distribution = chain_search.run()
```

The builder creates an eight-qubit oracle from `n_bases = 4`. The explicit
list of allowed strings supplies the marked count and reporting labels; as
before, the circuit itself implements the condition. This run again uses
20,000 shots, with seed 11.

For this larger search, the algorithm selects three iterations. The ideal
total probability of an allowed string rises from 6.25% to approximately
96.13%. Each of the 16 allowed strings has ideal probability about 6.01%;
the remaining 3.87% is spread across the 240 invalid strings.

{{< figure src="four-base.png" width="620" alt="Horizontal bar chart of the sampled probability of the sixteen allowed four-base strings after three Grover iterations with 20,000 shots and seed 11, each between 5.765% and 6.250%, and one bar for all 240 invalid strings combined at 4.075%." caption="Sampled probabilities for the sixteen allowed four-base strings and all invalid strings combined." >}}

The executed run with seed 11 measured 95.925% total probability on
allowed strings and 4.075% on invalid ones, close to the ideal prediction.

This is a useful contrast with the two-base case: amplification need not
land exactly at 100%. The iteration count matters because Grover's
repeated reflections can carry the state past its best concentration on
the valid answers.

The notebook checks that the 16 most frequent measured strings are
exactly the allowed set. It also requires the sampled total success
probability to be within one percentage point of the predicted value.
That second check compares sampling with the algorithm's prediction; the
explicit pairing rule separately checks which strings qualify.

## Where to go from here

The supplied oracle builder accepts a positive even number of bases. A
natural next experiment is to change `n_bases` to 6 and inspect the
resulting search over three paired groups. The numerical results discussed
here concern the two- and four-base examples.

A different pairing rule would require a corresponding oracle and a
justified marked-state count. The code supplies that count explicitly; it
does not discover how many solutions exist. Its explicit enumeration of
valid strings is useful for checking these small examples, but should also
be counted as work when assessing a larger application.

This example demonstrates a circuit construction and ideal sampling
behaviour. It does not load a genome, model DNA chemistry, or benchmark a
practical speed advantage over a classical search. Those would be separate
problems requiring their own inputs, methods, and evidence.

## Takeaway

The key step is translating a simple biological rule, that two bases
complement each other, into a reversible phase-marking circuit. Amplitude
amplification then increases the chance that a measurement returns a
valid pair.

More generally, suppose a search has *N* candidates and *M* valid answers.
Independent random sampling needs *N/M* trials on average to find a valid
answer. Grover search can reach a high success probability with a number
of oracle calls proportional to √(*N/M*): a **quadratic improvement in
search effort**. This advantage concerns finding a valid outcome;
estimating the full probability distribution remains a separate sampling
task. See the
[analysis of Grover search with multiple solutions](https://arxiv.org/abs/quant-ph/9605034).

For *n* DNA bases, the candidate space contains 4ⁿ strings and therefore
grows exponentially with sequence length. Grover search can substantially
reduce the effort to find a valid sequence, although that effort can still
grow exponentially. Assessing a practical speed advantage would also
require accounting for circuit construction, oracle execution, and the
classical methods available for the same rule.

What this small example reveals, however, is a powerful principle: quantum
computing offers a way to change the odds of finding the right answers,
even when the space of possible solutions grows enormously. The elegance
of DNA lies in its simple rules. The promise of Grover search lies in how
quantum computing can exploit such rules to navigate vast spaces of
possibilities.
