---
title: "OpenQARP 0.2.1: iterative phase estimation, a first remote engine and room for extensions"
date: 2026-12-21
summary: "OpenQARP 0.2.1 is on PyPI, just in time for the holidays. Iterative phase estimation reads an eigenphase on one ancilla, OqtopusEngine sends circuits to a remote device, and an extension contract lets packages outside the repository build their own engines and test them against it."
authors: [stefano-scali]
thumb: tree
math: true
tags: [news, release, phase-estimation, extensions]
---

The last OpenQARP release of the year is here, and it comes with our best
wishes for the holidays.

```shell
pip install -U openqarp
```

Version 0.2.1 brings a new phase estimation algorithm, the first engine that
runs circuits outside the simulator, and the rules and tools for building on
OpenQARP from a package of your own. It is a patch release: nothing public
is removed, and `openqarp~=0.2.0` still admits it.

Thank you to everyone who opened an issue, tried a feature or sent a fix
this year. OpenQARP is better for it.

In this post we go through the new features, show how they work with code
examples, and explain what existing users need to know when upgrading from
0.2.0.

## What's new in OpenQARP 0.2.1

- **A new algorithm, IQPE.** Iterative quantum phase estimation reads the
  bits of an eigenphase on a single ancilla, one bit per round, either as a
  classical loop of one circuit per round or as one dynamic circuit that
  measures, resets and reuses the ancilla.
- **A first remote engine.** `OqtopusEngine` compiles circuits for an
  OQTOPUS device and submits them as sampling jobs. `Sampler`,
  `PauliAveraging`, VQE and the shot-based gradients run on it unchanged,
  and a local transport runs the same programs on the simulator for a dry
  run.
- **An extension contract.** A package outside the repository can now build
  its own engine on a documented set of hooks, test it with
  `qarp.testing.check_engine`, and start from a template that ships in the
  repository.
- **Per-instruction Pauli noise.** `qx.PauliChannelTable` attaches a Pauli
  channel after individual commands, on any qubit, including ones the
  command does not touch, so spectator and crosstalk errors are expressible.
- **Faster planning on wide circuits.** Structured execution plans the
  pieces of a wide span before the span itself, and derives permutation
  tables in parallel: a lattice Boltzmann step that took seconds to plan now
  takes a fraction of one.
- **Circuit plots of hybrid programs.** A measurement, a reset or a
  conditional gate is drawn where it happens, on a classical wire that names
  the condition.

These come with fixes across the framework, among them fixes to the
normalisation of large controlled powers, to the QASM 3 reader and to the PySCF
integrals. The full list is in the
[changelog](https://github.com/OpenQARP/openqarp/blob/main/CHANGELOG.md).
The outputs below were produced by running the code on the 0.2.1 wheel on a
laptop.

## A new algorithm: IQPE

Textbook quantum phase estimation (QPE) reads \(m\) bits of an eigenphase
with \(m\) ancillas and an inverse quantum Fourier transform (QFT).
Iterative quantum phase estimation (IQPE;
[Kitaev, 1995](https://arxiv.org/abs/quant-ph/9511026);
[Dobšíček et al., 2007](https://doi.org/10.1103/PhysRevA.76.030306)) reads
the same bits on one ancilla, least significant first, and replaces the
inverse QFT by a phase correction computed from the bits already read. An
\(n\)-qubit unitary needs \(n + 1\) qubits where QPE needs \(n + m\).

`qarp.algorithms.IQPE` runs it in two ways. The classical loop, the
default, runs one circuit per round and takes each bit as the majority vote
over that round's shots. It runs on every engine, under `n_shots=qarp.EXACT`
too. The dynamic circuit, `dynamic=True`, is one circuit that measures,
resets and reuses the ancilla, with the corrections conditioned on the
classical register. Every shot is a complete run, and the distribution over
labels is the one textbook QPE would give.

```python
import numpy as np
from qarp.algorithms import IQPE, Sampler
from qarp.blocks import ComputationalBasisStateBlock, SimpleBlock
from qarp.engines import QarpEngine

phi = 0.3
unitary = SimpleBlock(1, name="U")
unitary.p(0, 2 * np.pi * phi)
eigenstate = ComputationalBasisStateBlock([1])

loop = IQPE(
    eigenstate, unitary, n_bits=4,
    primitive=Sampler(n_shots=201), engine=QarpEngine(seed=0),
).build()
print(loop.run(), loop.bits)
print(np.round(loop.round_probabilities, 3))

dynamic = IQPE(
    eigenstate, unitary, n_bits=4, dynamic=True,
    primitive=Sampler(n_shots=2000), engine=QarpEngine(seed=0),
).build()
print(dynamic.run(), dynamic.result_probability)
```

```
0.3125 (1, 0, 1, 0)
[0.92 0.03 1.   0.  ]
0.3125 0.873
```

Both land on 5/16, the grid point nearest 0.3, and the dynamic circuit's
probability of 0.873 is, up to shot noise, the 0.876 that textbook QPE
on four ancillas gives for this phase. The dynamic circuit is a `qarp.blocks.IQPEBlock`, and the new circuit
plotting draws it as the hybrid program it is.

{{< figure src="iqpe-circuit.png" alt="A two-qubit circuit in time order: the ancilla is put in superposition, controls two applications of U, is measured into c0 and reset, then controls one more application, receives a phase gate conditioned on c0, and is measured again." caption="The dynamic IQPE circuit for two bits. The ancilla on the top wire is measured, reset and reused, and the correction before the second measurement is conditioned on the first bit." >}}

Where the classical loop shines is in the number of bits. Each round
applies the controlled unitary \(2^{m-1-r}\) times, and on a `QarpEngine`
without a device the round block declares that power, so for a unitary
of up to 12 qubits structured execution runs it as one controlled-powers
kernel whatever the exponent. Twenty bits of the phase above take under a tenth of a second and come
back as 0.3000002.

The example notebook does this for the ground state of H<sub>2</sub> in the
STO-3G basis on four qubits, with the spectrum mapped onto phases between
0.3 and 0.9 and a five-step Trotter evolution as the unitary. We ran the
same recipe on LiH and H<sub>2</sub>O in small active spaces, eight qubits
each, with the Hartree-Fock state as the probe. Every molecule reads its
phase on one ancilla more than its own register, where QPE would need 24,
28 and 28 qubits at 20 bits. All three cross chemical accuracy between 8
and 10 bits, and then two of them keep halving the error with every bit
while H<sub>2</sub> stops at the Trotter error of its evolution: more
accuracy there needs more Trotter steps, not more bits. The dip at 12 bits
is the grid rounding happening to cancel part of that error. Every run
took under seven seconds on the laptop.

{{< figure src="iqpe.png" width="700" alt="Ground-state energy error of the IQPE classical loop against the number of phase bits, 4 to 20, on a logarithmic axis, for H2 on 4 qubits, LiH on 8 and H2O on 8. All three fall below the dashed chemical-accuracy line at 1.6 mHa by 10 bits. H2 settles on the dotted Trotter-error line at 0.57 mHa from 14 bits, while LiH reaches 0.002 mHa and H2O 0.02 mHa at 20 bits." caption="IQPE on three molecules with 201 shots per round and a five-step Trotter evolution. The dashed line is chemical accuracy and the dotted line the Trotter error of the H<sub>2</sub> evolution; for LiH and H<sub>2</sub>O that error is below 0.03 mHa." >}}

The two modes differ on a probe that is not an eigenstate. The dynamic
circuit collapses the register as it reads, so each shot picks one
eigenphase with its overlap weight, as QPE does. The classical loop
prepares the probe afresh every round, so each bit is a vote over the
weighted eigenphases and the estimate can land away from all of them. The
notebook,
[`mwe_iqpe.ipynb`](https://github.com/OpenQARP/openqarp/blob/main/examples/algorithms/composite/mwe_iqpe.ipynb),
shows that case and ends with a table of which mode to use when.

Two smaller additions came with it. `Sampler(measured_cbits=...)` reads the
end-of-shot classical register instead of the qubits, which is how a
measured-then-reset qubit is read; `Engine.supports_cbit_readout` says
whether an engine records it. And `IQPERoundBlock` is one round of the
classical loop, for anyone who wants to build the loop by hand.

## A first remote engine: OqtopusEngine

Until now every OpenQARP engine was a simulator. `qarp.engines.OqtopusEngine`
runs counts-consuming primitives on an [OQTOPUS](https://github.com/oqtopus-team)
device through its sampling jobs. OpenQARP compiles every circuit for the
device itself, to the `x, sx, rz, cx` basis and the directed coupling map
the service publishes, and submits one OpenQASM 3 program per circuit with
server-side transpilation switched off. The counts come back in logical
qubit order.

The engine talks to the service through a transport. `RemoteOqtopusTransport`,
the default, uses the `oqtopus-client` SDK that the new `oqtopus` extra
installs. `LocalOqtopusTransport` runs the same programs on the local
simulator with no extra and no credential, which is what the example below
uses: a three-qubit line in which qubits 0 and 2 are not coupled. The
dictionary has the shape the OQTOPUS gateway publishes, and the couplings
name the `id` of each qubit, not its `physical_id`.

```python
from qarp.algorithms import Sampler
from qarp.blocks import SimpleBlock
from qarp.engines import LocalOqtopusTransport, OqtopusEngine

device_info = {
    "device_id": "line3",
    "qubits": [
        {"id": 0, "physical_id": 0},
        {"id": 1, "physical_id": 2},
        {"id": 2, "physical_id": 3},
    ],
    "couplings": [
        {"control": 0, "target": 1}, {"control": 1, "target": 0},
        {"control": 1, "target": 2}, {"control": 2, "target": 1},
    ],
}
transport = LocalOqtopusTransport(device_info=device_info, seed=1)
engine = OqtopusEngine("line3", transport=transport, n_shots=4000)

ghz = SimpleBlock(3, name="ghz")
ghz.h(0).cx(0, 2).cx(2, 1)
ghz.build()
engine.build([Sampler(ket=ghz)])
print(engine.run()[0])
print(transport.log[-2]["program"])  # the submit call
```

```
SamplingDistribution({(0, 0, 0): 0.50025, (1, 1, 1): 0.49975})
// circuit
OPENQASM 3.0;
include "stdgates.inc";

qubit[3] q;
bit[3] c;

  rz(1.5707963267948966) q[0];
  sx q[0];
  rz(1.5707963267948966) q[0];
  cx q[0], q[1];
  cx q[1], q[2];
  c[0] = measure q[0];
  c[1] = measure q[2];
  c[2] = measure q[1];
```

The compiler placed logical qubit 2 on the middle qubit, so both CXs land
on coupled pairs and no SWAP is needed. The Hadamard became an
`rz, sx, rz` sandwich, and the measurements were laid on the routed
register so that the counts need no reordering. `Sampler`,
`PauliAveraging`, VQE and the parameter-shift, finite-difference and SPSA
gradients work unchanged. `batch_run` submits every job of a sweep before
waiting once, so a parameter-shift gradient is a single round trip to the
device.

Against a real deployment the transport argument goes away:
`OqtopusEngine("qulacs", n_shots=4000)` builds the remote transport, and
the SDK reads the URL and token from its environment. Anything a remote
device cannot do, such as amplitudes, exact readout, an injected initial
state or mid-circuit measurement, raises `CapabilityError` before any job
is submitted, and a job the service fails raises `RemoteJobError` with the
job id and the service message. The
[engines page](https://docs.openqarp.com/source/engines.html#oqtopusengine-remote-execution)
has the full contract and
[`mwe_oqtopus.ipynb`](https://github.com/OpenQARP/openqarp/blob/main/examples/engines/mwe_oqtopus.ipynb)
walks through a VQE step on the local transport.

Two pieces of this are useful on their own. `qarp.devices.device_from_oqtopus`
turns a service's `device_info` into a `Device`, and the `sx_rz` rebase
target, the gate set `qx.sx_rz_gateset()` with the `"sx_rz"` rule set,
rewrites every other single-qubit gate as an `Rz·SX·Rz` sandwich with its
exact global phase.

## Room for extensions

OpenQARP was always meant to be built on, and 0.2.1 says how. An
extension is a package in its own repository, under its own licence, that
imports `qarp` and may import `qarpx`.
[Section 20 of the conventions](https://github.com/OpenQARP/openqarp/blob/main/docs/contracts/qarp_conventions.md)
says what it may rely on: every
public name, the `Engine` hooks a subclass implements, the fields of the
`CompiledCircuit` records those hooks receive, and a named set of `qarpx`
types. Everything else may change in a patch release. The
[Extensions page](https://docs.openqarp.com/source/extensions.html) walks
through the hooks and writes a minimal engine in a few dozen lines.

Two tools make the contract usable. `qarp.testing.check_engine` runs the
contract's conformance checks on an engine built by a factory: structure,
result shapes, capability rejections, seeding, build reuse and, for a
noiseless engine, agreement with analytic values. A failure raises
`AssertionError` naming the check and the clause. And `templates/extension/`
in the repository is a minimal installable package to copy, with one engine,
a test that calls `check_engine`, and a `pyproject.toml` pinned to the
release it builds on. It is tested in CI, so it stays in step with the
contract.

```python
from pprint import pprint

from qarp.testing import check_engine
from qarp_extension_template import CrosstalkEngine

pprint(check_engine(lambda seed: CrosstalkEngine(0.0, seed=seed)))
```

```
('rejections: undeclared AMPLITUDES',
 'capabilities: initial_state',
 'capabilities: cbit readout',
 'capabilities: host statevector',
 'values: n_shots=EXACT',
 'values: StateVector overlap')
```

The return value lists the checks skipped because the engine does not
declare what they need: the template's engine declares counts only, with
no amplitudes, initial state, cbit readout or host statevector, so those
checks are skipped.

The template's engine applies a Z error to the neighbours of every
two-qubit gate, a crosstalk model that `qx.NoiseModel`, with one channel
per gate type, cannot express. It uses another addition,
`qx.PauliChannelTable`, which attaches a Pauli channel to individual
command indices and keeps the shot loop in C++. `QarpSimulator.run` takes
one table, `batch_run` a list, one table shared by every parameter set or
one per set. One-qubit rows carry
\((p_x, p_y, p_z)\), two-qubit rows the fifteen two-qubit probabilities,
and a row may name a qubit the command does not touch. Here a Z error with
probability 0.1 follows the `Rz` of an `H, Rz(θ), H` circuit, and the
sampled probability of reading 1 matches the closed form.

```python
import math
import numpy as np
import qarpx as qx

theta, p, n_shots = math.pi / 3, 0.1, 20_000
circuit = [
    qx.Command(qx.GateType.H, 0),
    qx.Command(qx.GateType.Rz, 0, theta),
    qx.Command(qx.GateType.H, 0),
]
table = qx.PauliChannelTable(
    command=np.array([1], dtype=np.int64),
    qubit=np.array([0], dtype=np.int64),
    probs=np.array([[0.0, 0.0, p]]),
)
result = qx.QarpSimulator().run(circuit, 1, n_shots, 42, pauli_channels=table)
analytic = math.sin(theta / 2) ** 2 + p * math.cos(theta)
print(result.counts.get(1, 0) / n_shots, analytic)
```

```
0.2998 0.29999999999999993
```

[`mwe_extension_engine.ipynb`](https://github.com/OpenQARP/openqarp/blob/main/examples/engines/mwe_extension_engine.ipynb)
writes a whole engine around such a table, with an error rate that grows
with the rotation angle, and checks it against the contract.

Inside the repository, `qarp.toolkits` is the namespace for domain
toolkits: code that states a problem in one application domain's terms,
turns it into the objects the rest of `qarp` takes, and reads results back.
It holds no toolkit yet. The
[Toolkits page](https://docs.openqarp.com/source/toolkits.html) says what
goes there, what goes in core and what is better off as an extension.

## Faster planning on wide circuits

Structured execution, the 0.2.0 feature that runs each piece of a circuit
as the cheapest exact kernel, planned a wide span by deriving its
permutation table first. On the lattice Boltzmann circuits of
[qlbm-qarp](https://github.com/QCFD-Lab/qlbm-qarp) that derivation was
most of the cost of building the program. In 0.2.1 the planner plans the
children of a span wider than 10 qubits first and keeps them when they
plan to permutations and classical gates, and the derivation of a table
simulates each distinct sliced stream once and runs its own loop in
parallel.

On qlbm-qarp's multi-speed lattice Boltzmann steps with obstacles,
building the program for a 32×32 lattice drops from 4.4 s to 0.1 s, and
from 17 s to 0.08 s with a specular wall, with the same kernels, or fewer
with the wall. Deriving the table of the wall takes 1.4 ms on 14 threads
instead of 1.05 s. The gate path gained too:
`CP`, `CS`, `CSdg` and `CRz` run as diagonal kernels, a diagonal fused block
runs as one multiply per amplitude, and fusion keeps a block only when its
pass costs less than its gates, with fixed per-kernel prices, so the fused
stream is the same at every thread count. One gate-path step of the 64×64
lattice with an obstacle drops from 27.2 s to 10.9 s on one thread. The
price is small and paid elsewhere: on registers of about 17 qubits at many
threads some two-gate blocks now run unfused, and qlbm-qarp's 16×16 step
takes 1.48 ms instead of 1.32 ms on 14 threads.

Two fixes in the same code matter for phase estimation. The
controlled-powers kernel built \(U^{2^b}\) by repeated squaring, which doubles the
departure from unitarity at each step: probabilities summed to 1.02 at
exponent \(2^{50}\) and grew without bound beyond. Every eighth square now
takes one Newton–Schulz step back towards the unitaries, so the departure
no longer grows with the exponent. And a block within \(10^{-10}\) of a permutation ran
as that permutation even when repeated, so a near-identity unitary raised
to a large power lost the phase that the power makes large. The tolerance
now shrinks with the repeat count, and a repeat that does not meet it is
walked copy by copy.

## Circuit plots of hybrid programs

`plot()` raised for a block with a gate or a reset after a measurement, and
drew every measurement in the last column. It now draws a program in time
order, as in the IQPE figure above. A reset is the box `|0>`, a barrier a
dashed line across the wires it fences, and when the program has a
classical condition one double wire below the qubits stands for the
classical register: a measurement whose bit is read later points down to
it with the bit named, and a conditional gate is joined to it by a dot
with its condition, `c0=1`. Gate boxes also grow to fit their labels, and the default figure size
follows the drawn circuit, so `Ry(0.8)` or a long block name no longer
runs over its neighbours. The
[plotting page](https://docs.openqarp.com/source/plotting.html#hybrid-programs)
has the conventions.

## Upgrading to OpenQARP 0.2.1

This is a patch release: nothing public is removed, and
`openqarp~=0.2.0` still admits it. A few changes are worth knowing about
when you maintain code around the framework, engines above all.

### Engines and runnables

- `Engine.__init__(*, seed=None, n_shots=10_000)` is the constructor a
  subclass calls first, and `Engine.supported_consumes` declares the
  `Consumes` members an engine handles. The base default is counts only;
  `QarpEngine` and `CudaqEngine` declare counts and amplitudes. A subclass
  that serves an amplitudes primitive such as `StateVector` without
  declaring it raises `CapabilityError` at build.
- `qarp.engines.Runnable` gains the members `measured_cbits` and
  `initial_state_at`. Engines read both with `getattr`, so a class written
  without them still builds and runs, its `initial_state` unpadded; a
  static check against the protocol asks for them.
- `QarpEngine` and `CudaqEngine` validate `n_shots`: zero or a negative
  value is a `ValueError`, a bool or a float a `TypeError`. NumPy integers
  and `qarp.EXACT` are accepted.
- `QITE` checks capabilities instead of the engine class, and the error
  names the missing capability. A primitive that requires a noiseless
  engine is also rejected by an engine reporting
  `provides_amplitudes = False`.
- `qx.SamplingResult` has a constructor with full validation, so an engine
  written in Python returns the common result type.
- The `qarpx` ABI is 20. An editable checkout reinstalls after pulling, or
  `import qarp` refuses the old build.

### Fixes

- A primitive with `initial_state` now runs on a register wider than its
  block, on a `QarpEngine` whose device is wider than the block or against
  a `StateVector` operator wider than the ket. A seed of the block's own width is padded, the extra qubits
  starting in |0⟩; a seed of the register's full width runs as before, and
  any other length is a `ValueError`.
- `SimpleBlock.from_qasm3` resolves registers by name. A program with two
  qubit registers was read onto the qubits of the last one, so
  `cx a[0], b[0]` became a CX of qubit 0 with itself. Registers now take
  flat indices in declaration order, as in `from_qasm2`. Whole-register
  `measure`, `reset` and `barrier` are accepted, and so is `barrier;` with
  no operand, which `to_qasm3` writes for a barrier over every qubit. A
  condition comparing a bit with an integer other than 0 or 1 is now an
  error.
- `integrals_from_mf`, `unrestricted_integrals_from_mf` and
  `active_space_from_mf` honour PySCF density fitting and custom AO
  integrals, transform only the active orbitals, and raise `ValueError`
  for an invalid active window, which used to return wrong results.
  [`mwe_density_fitted_active_space.ipynb`](https://github.com/OpenQARP/openqarp/blob/main/examples/operators/mwe_density_fitted_active_space.ipynb)
  checks the result against PySCF's own CASCI.

## Get started

```shell
pip install -U openqarp
```

The wheels are on [PyPI](https://pypi.org/project/openqarp/) for Linux,
macOS and Windows, the
[release](https://github.com/OpenQARP/openqarp/releases/tag/v0.2.1) is on
GitHub with its archive on
[Zenodo](https://doi.org/10.5281/zenodo.22755228), and the
[documentation](https://docs.openqarp.com/) follows the code. Remote
execution needs the extra: `pip install "openqarp[oqtopus]"`.

Tell us what you build with it on
[GitHub Discussions](https://github.com/OpenQARP/openqarp/discussions), and
what breaks on the issue tracker. From all of us on the OpenQARP team,
merry Christmas and a happy new year. See you in 2027.
