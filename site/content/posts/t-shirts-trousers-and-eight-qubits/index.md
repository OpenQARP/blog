---
title: "T-shirts, trousers and eight qubits: image classification with OpenQARP"
date: 2026-12-07
summary: "Can eight qubits tell a T-shirt from a pair of trousers? In this post, we show how to build a quantum kernel classifier with OpenQARP and use it to classify images of clothing from the Fashion-MNIST dataset."
authors: [brian-coyle]
thumb: tshirt
math: true
tags: [use-case, machine-learning, quantum-kernels, classical-shadows]
---

The quantum approach performs remarkably similarly to classical machine
learning, achieving an accuracy of 98.50% compared to 98.64%, a difference
of just four correctly classified images out of 2,800.

Follow along in the
[OpenQARP notebook](https://github.com/OpenQARP/openqarp/blob/develop/examples/use_cases/vision_image_classification.ipynb).

## Why quantum when we have AI?

Image recognition is one of the great success stories of AI. From
recognising faces to interpreting medical images, machine learning has
become remarkably effective at identifying patterns in visual information.
It was not always so. While any three-year-old can easily tell the
difference between a cat and a dog, for a computer the problem is far from
straightforward. How do you devise a set of rules to distinguish between
the two when cats have four legs, tails, ears and fur, and so do most dogs?
Instead of explicitly telling a computer how to recognise a cat, we give it
examples from which it can learn to recognise one.

Machine learning algorithms now recognise images with a high degree of
accuracy. Telling a T-shirt from a pair of trousers is not a problem that
requires the power of a quantum computer. Yet this example provides an
interesting way to explore how quantum computing might contribute to
machine learning. It has the potential to unlock complex and perhaps
crucial patterns and relationships that are difficult to detect using
conventional computing.

To understand why, let's recap how computers learn to identify things.

## How does a machine learn to recognise something?

When we choose a T-shirt to wear we are picking up on a number of
characteristics: the shape of its neckline, the position of its sleeves,
its proportions and symmetry. Along with colour, pattern and fit these
features implicitly build a preference in our minds for our favourite
ones.

A computer, however, sees only a collection of pixels. A feature map
transforms this data into a mathematical form that can make patterns
easier to distinguish. A kernel then measures the similarity between two
sets of features. Ideally, two images of T-shirts would have a higher
similarity score than an image of a T-shirt and one of a pair of trousers.
A support vector machine (SVM) uses these similarities to learn a boundary
between the categories, based on examples whose identities it already
knows. It can then classify examples that it has never seen before.

The effectiveness of machine learning therefore depends on how we
represent the information it is learning from.

## What could quantum bring to machine learning?

Quantum mechanics offers a fundamentally different way of representing
information. With every additional qubit, the number of dimensions of the
mathematical space in which we can represent data doubles. This opens up
the possibility of encoding complex relationships between features in ways
that may be difficult to reproduce using classical computing.

By encoding data into quantum states we can create a new type of feature
map. The research question is whether quantum feature maps can capture
useful relationships in data that would otherwise be difficult or
computationally expensive to capture.

This could be particularly interesting where complex interactions between
many variables are responsible for an outcome, such as how genetic
variation contributes to the risk of developing a particular disease, or
how a material's electrical, magnetic or chemical properties emerge from
interactions between its constituent atoms and electrons.

Image classification provides a familiar and well-understood test bed for
exploring this question.

## Our starting point

Let's start with a simple question. Can a quantum circuit using eight
qubits help tell a T-shirt from a pair of trousers? To explore this, we'll
compare the effectiveness of classical and quantum feature maps in
classifying the same set of images.

Using OpenQARP, we'll implement an established quantum *kernel* method for
image classification and run it on a simulator.

To do this, we'll use the
[Fashion-MNIST dataset](https://arxiv.org/abs/1708.07747), a widely used
benchmark in machine learning. It contains 70,000 greyscale images of
various items of clothing, each measuring 28 × 28 pixels, divided into 10
categories.

{{< figure src="fashion-mnist-classes.png" alt="Two greyscale examples each of T-shirt/top, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag and Ankle boot." caption="Two examples from each of the ten Fashion-MNIST classes." >}}

The official split has 60,000 training images and 10,000 test images. In
supervised learning, the model learns from labelled examples and is
evaluated on images it has never seen. It picks up cues that carry across
examples, such as a garment's silhouette, even when its colour, texture or
position changes.

As mentioned above, an SVM learns a boundary between classes. A kernel lets
the SVM use the similarities between examples to learn a boundary that can
be nonlinear in the original input features.

The accuracy of a supervised classification model is typically reported as
the percentage of correctly labelled test images. The original
Fashion-MNIST benchmark reported **89.7%** test accuracy for a kernel SVM.
The current state-of-the-art range is around **96-97%**, reported by
several independent groups. However, reaching it requires large modern
networks (wide residual networks or architectures found by automated
search) plus data augmentation. Simpler convolutional neural network (CNN)
models typically reach around **91-94%**.
[Original Fashion-MNIST benchmark](https://arxiv.org/pdf/1708.07747#page=6) ·
[Fine-Tuning DARTS, Table III](https://arxiv.org/html/2006.09042#S4.SS3) ·
[Community benchmark](https://github.com/zalandoresearch/fashion-mnist#benchmark)

Those benchmarks relate to the challenge of distinguishing between all ten
categories. For the purposes of our experiment we'll focus on a simpler
classification problem, taking every image from two classes: T-shirt/top
and Trouser. We pool the images from the official training and test
partitions and make one reproducible 80/20 split for both classifiers.
This gives us **11,200** training images and **2,800** test images. We use
the same split for both classifiers.

{{< figure src="two-classes.png" width="620" alt="Twelve example Fashion-MNIST images arranged in two rows: six T-shirt tops and six trousers." caption="The two classes in the notebook's Fashion-MNIST example: T-shirt/top and Trouser." >}}

## Prepare the images for the circuit

A direct mapping of pixels to qubits would require 784 qubits, beyond the
capacity of most current quantum processors. More qubit-compact methods to
encode the images would require very deep circuits. To bypass this and
bring the dataset to a manageable size, we first perform dimensionality
reduction to extract the most important features from each image.

In this case, we use principal component analysis to compress the 784
pixels into eight features, one for each qubit in the encoding circuit. We
fit [PCA](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)
and the
[`MinMaxScaler`](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.MinMaxScaler.html)
on the training images and apply the fitted transformations to the
held-out images. Both classifiers start with the same eight features.

```python
import numpy as np
from sklearn.datasets import fetch_openml
from sklearn.decomposition import PCA
from sklearn.preprocessing import MinMaxScaler

fashion = fetch_openml("Fashion-MNIST", version=1, as_frame=False)
labels = fashion.target.astype(int)
keep = np.isin(labels, [0, 1])  # T-shirt/top and Trouser
images, labels = fashion.data[keep], labels[keep]
order = np.random.default_rng(0).permutation(len(images))
n_train = len(images) - len(images) // 5
raw_tr, raw_te = images[order[:n_train]], images[order[n_train:]]
y_tr, y_te = labels[order[:n_train]], labels[order[n_train:]]
N_QUBITS = 8
pca = PCA(N_QUBITS, random_state=0).fit(raw_tr)
scaler = MinMaxScaler().fit(pca.transform(raw_tr))
X_tr = scaler.transform(pca.transform(raw_tr))
X_te = scaler.transform(pca.transform(raw_te))
```

## From eight features to an eight-qubit state

Having reduced each image to eight features, we can now construct our
quantum feature map. To compare images using a quantum circuit, we use the
eight features to set the gate angles of the quantum circuit. The circuit
\(U(x)\) prepares a quantum state \(|\phi(x)\rangle\) that represents the
image. Choosing how to encode the features is an active area of research.
[Schuld and Killoran, 2019](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.122.040504) ·
[Havlíček et al., 2019](https://www.nature.com/articles/s41586-019-0980-2)

$$|\phi(x)\rangle = U(x)\,|0\rangle^{\otimes 8}.$$

The
[notebook](https://github.com/OpenQARP/openqarp/blob/develop/examples/use_cases/vision_image_classification.ipynb)
offers three encoding circuits. We use a medium-complexity option, which
couples neighbouring qubits. The circuit starts with a Hadamard on each
qubit, then applies an \(R_z\) rotation with angle \(\pi x_k\) on qubit
\(k\). An \(R_{zz}\) layer couples neighbours with angles
\(\pi x_k x_{k+1}\).[^1] The full encoding unitary is

$$U_{\mathrm{enc}}(x) = C(x)\,R(x)\,H^{\otimes 8}.$$

Here \(R(x) = \bigotimes_{k=0}^{7} R_z^{(k)}(\pi x_k)\) is the
single-qubit rotation layer, and
\(C(x) = \prod_{k=0}^{6} R_{zz}^{(k,k+1)}(\pi x_k x_{k+1})\) couples
neighbours and creates entanglement. The superscripts give the qubit
indices for each gate.

The following snippet shows how to easily build these circuits using
OpenQARP Blocks:

```python
import qarpx as qx
from qarp.blocks import CompositeBlock, HnBlock, LayerBlock

def feature_layers(x, n=N_QUBITS):
    x = np.asarray(x, dtype=float)
    rz_angles = [np.pi * x[k % len(x)] for k in range(n)]
    neighbour_angles = [
        np.pi * x[k % len(x)] * x[(k + 1) % len(x)]
        for k in range(n - 1)
    ]
    return [
        HnBlock(n),
        LayerBlock(qx.GateType.Rz, n, parameters=rz_angles),
        LayerBlock(
            qx.GateType.RZZ, n, overlapping=1, parameters=neighbour_angles
        ),
    ]


def feature_block(x, n=N_QUBITS):
    return CompositeBlock(
        feature_layers(x, n),
        n_qubits=n,
        name="featuremap",
    )
```

## Comparing images using a quantum kernel

Now that we have a way of representing images as quantum states, how do we
measure the similarity between them?

The *kernel trick* lets an SVM work with pairwise similarities between
examples, rather than the encoded feature vectors themselves. We put those
similarities in a *kernel matrix*, also called a *Gram matrix*, and pass it
to the SVM.
[Boser, Guyon and Vapnik, 1992](https://doi.org/10.1145/130385.130401)

One way to compare two images, as quantum states, is to take the squared
overlap of their full quantum states,
\(K_{ij} = |\langle \phi(x_i) | \phi(x_j) \rangle|^2\). In OpenQARP, the
[SWAP test](https://github.com/OpenQARP/openqarp/blob/develop/src/qarp/algorithms/_primitives/swap_test.py)
estimates that overlap by preparing the two states in separate registers
and measuring an extra qubit.

Compare the T-shirt in training image 0 with a pair of trousers, then with
another T-shirt. A larger overlap means the two encoded states are more
similar. Here the overlap rises from **0.1032** to **0.9864**.

{{< figure src="swap-test-overlaps.png" alt="Left: a dark T-shirt and a pair of trousers from the training set. Right: two Fashion-MNIST T-shirts with similar silhouettes." caption="Left: T-shirt and trousers with a small squared overlap of 0.1032. Right: two T-shirts with a squared overlap of 0.9864." >}}

```python
from qarp.algorithms import SWAPTest
from qarp.engines import QarpEngine

def squared_overlap(i, j):
    swap_test = SWAPTest(
        bra=feature_block(X_tr[i]),
        ket=feature_block(X_tr[j]),
        n_shots=10_000,
    )
    engine = QarpEngine(seed=42)
    engine.build([swap_test])
    return engine.run()[0]


print(f"T-shirt and trousers: {squared_overlap(0, 1):.4f}")
print(f"Two T-shirts:         {squared_overlap(0, 3056):.4f}")
```

```text
T-shirt and trousers: 0.1032
Two T-shirts:         0.9864
```

## Scaling up with a projected quantum kernel

While the SWAP test gives us a way of comparing two images, what happens
when we want to compare thousands of them?

A full SWAP-test kernel would require a separate overlap estimate for
every pair of images. For the projected kernel, we collect a set of
measurements for each encoded image and reuse them for every comparison
involving that image. Once we have those measurements, we can compute all
the similarity scores on a classical computer.

The classifier in this post compares images one qubit at a time. This is
the projected quantum kernel introduced in
[*Power of data in quantum machine learning*](https://www.nature.com/articles/s41467-021-22539-9)
(Huang et al., 2021).

Write the encoded state's density matrix as
\(\rho(\mathbf{x}) = |\phi(\mathbf{x})\rangle\langle\phi(\mathbf{x})|\).
To isolate qubit \(q\), we take the partial trace over the other seven
qubits. This leaves a \(2 \times 2\) reduced density matrix for that
qubit.

$$\rho_q(\mathbf{x}) = \mathrm{Tr}_{\mathrm{rest}}\left[\rho(\mathbf{x})\right].$$

We compare the two images' matrices for each matching qubit and add up
their squared Frobenius distances,
\(d = \sum_{q} \lVert \rho_q(\mathbf{x}) - \rho_q(\mathbf{x}') \rVert_F^2\).
The kernel is then

$$k_{\mathrm{proj}}(\mathbf{x}, \mathbf{x}') = e^{-\beta d}.$$

Here \(\beta > 0\) sets how quickly the similarity falls with distance.
Two images with similar single-qubit matrices have small \(d\) and a
kernel value close to one.

### Classical shadows

A [classical shadow](https://www.nature.com/articles/s41567-020-0932-7)
stores the outcomes of randomised measurements so we can estimate several
properties of the same state from one dataset. The idea builds on
[shadow tomography](https://arxiv.org/abs/1711.01053).

OpenQARP's
[`PauliShadow`](https://github.com/OpenQARP/openqarp/blob/develop/src/qarp/algorithms/_primitives/shadows/pauli.py)
collects one shadow per image using **2,000 settings**, with an \(X\),
\(Y\) or \(Z\) basis chosen independently for each qubit. From that shadow
we estimate **24 numbers**, three Pauli expectations for each of eight
qubits. These numbers specify the eight single-qubit matrices and give the
classifier its features.[^2]

We process the images in batches and keep the 24 features for each image.
This keeps the number of measurement circuits in memory manageable.

```python
from qarp.algorithms import PauliShadow
from qarp.engines import QarpEngine

N_SETTINGS = 2_000
SHADOW_BATCH_SIZE = 12


def shadow_for_image(x, seed):
    return PauliShadow(
        operator="Z0",
        ket=feature_block(x),
        n_settings=N_SETTINGS,
        seed=seed,
    )


def features_for_image(shadow):
    observables = [
        f"{axis}{q}"
        for q in range(N_QUBITS)
        for axis in ("X", "Y", "Z")
    ]
    estimator = shadow.dataset.estimator()
    estimates = estimator.expval_many(observables, marginal=True)
    return [estimate.value for estimate in estimates]


feature_sets = []
for images, seed in ((X_tr, 1), (X_te, 10_000)):
    features = []
    for start in range(0, len(images), SHADOW_BATCH_SIZE):
        batch = images[start : start + SHADOW_BATCH_SIZE]
        shadows = [
            shadow_for_image(x, seed + start + i) for i, x in enumerate(batch)
        ]
        # Keep the same per-circuit random seeds across batches.
        engine_seed = (seed + 100_003 * start * N_SETTINGS) % 2**32
        engine = QarpEngine(seed=engine_seed)
        engine.build(shadows)
        engine.run()
        features.extend(features_for_image(shadow) for shadow in shadows)
    feature_sets.append(np.array(features))

feats_tr, feats_te = feature_sets
```

For each qubit, we can turn the three expectations into its 2 × 2 reduced
density matrix.

$$\hat{\rho}_q = \frac{1}{2}\left(I + \langle X_q\rangle\, X + \langle Y_q\rangle\, Y + \langle Z_q\rangle\, Z\right).$$

```python
def reduced_density_matrix(x, y, z):
    return 0.5 * np.array([
        [1 + z, x - 1j * y],
        [x + 1j * y, 1 - z],
    ])

rho_first_image = [
    reduced_density_matrix(x, y, z)
    for x, y, z in feats_tr[0].reshape(N_QUBITS, 3)
]
rho_q0 = rho_first_image[0]
```

{{< figure src="density-matrices.png" alt="Eight 3D subplots, one per qubit. Each subplot shows the four entries of its two-by-two reduced density matrix as bars. Blue bars are diagonal entries and orange bars are off-diagonal entries." caption="Each of the eight reduced density matrices for image 0. Each subplot shows one qubit, and the bars are the squared magnitudes of the density matrix entries." >}}

The heatmap shows a sample of those projected-kernel similarities, with 40
training images from each class. The brighter upper-left and lower-right
blocks show that images from the same class tend to have higher
similarity.

{{< figure src="kernel-heatmap.png" width="480" alt="Projected quantum kernel heatmap for 80 training images. The axes group 40 T-shirts and 40 trousers, and a bright diagonal shows self-similarity." caption="Projected-kernel similarities for 40 training images from each class, sampled from the full training set." >}}

## Training and testing our classifier

Having established a way of measuring the similarities between images, we
can now train our machine learning algorithm.

The final step is to build the full kernel matrix from the quantum-encoded
features, and insert it into the
[support vector classifier](https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html).
It learns from the comparisons between training images, whose labels it
already knows. It then uses the comparisons between each test image and
the training set to predict the test labels.

```python
from sklearn.svm import SVC

def squared_feature_distances(x, y):
    differences = x[:, None, :] - y[None, :, :]
    return np.sum(differences**2, axis=-1)


def projected_quantum_kernel(x, y, gamma, block_size=32):
    kernel = np.empty((len(x), len(y)), dtype=float)
    for start in range(0, len(x), block_size):
        stop = min(start + block_size, len(x))
        distances = squared_feature_distances(x[start:stop], y)
        kernel[start:stop] = np.exp(-gamma * distances)
    return kernel


gamma = 4.0
K_tr = projected_quantum_kernel(feats_tr, feats_tr, gamma=gamma)
K_te = projected_quantum_kernel(feats_te, feats_tr, gamma=gamma)

clf = SVC(kernel="precomputed", C=2).fit(K_tr, y_tr)
pred = clf.predict(K_te)
correct = int(np.count_nonzero(pred == y_te))
print(f"Test accuracy: {correct / len(y_te):.2%} ({correct}/{len(y_te)} correct)")
```

```text
Test accuracy: 98.50% (2758/2800 correct)
```

The code measures the distance between the 24 Pauli expectations rather
than between the density matrices. That distance is twice the Frobenius
distance \(d\), so `gamma = 4.0` corresponds to \(\beta = 8\) in the
kernel formula above.

## How does the quantum approach compare?

The classical SVM takes the eight scaled PCA features directly. We give it
the same `C=2` and use scikit-learn's defaults for the kernel (`rbf`) and
bandwidth (`gamma="scale"`).

```python
classical = SVC(C=2).fit(X_tr, y_tr)
classical_pred = classical.predict(X_te)
correct = int(np.count_nonzero(classical_pred == y_te))
print(f"Test accuracy: {correct / len(y_te):.2%} ({correct}/{len(y_te)} correct)")
```

```text
Test accuracy: 98.64% (2762/2800 correct)
```

| Classifier | Kernel inputs | Correct / tested | Test accuracy |
|---|---|---|---|
| Projected quantum kernel | 24 Pauli expectations | 2,758 / 2,800 | 98.50% |
| Classical RBF SVM | 8 scaled PCA features | 2,762 / 2,800 | 98.64% |

The two approaches perform remarkably similarly. The projected quantum
kernel classifier achieves an accuracy of 98.50%, compared with 98.64% for
the classical SVM, a difference of just four correctly classified images
out of 2,800.

{{< figure src="test-predictions.png" alt="Twelve held-out images with the projected-kernel classifier's predictions. One T-shirt and one pair of trousers are labelled incorrectly in red." caption="Examples from the test set. Each row shows one true class, with a misclassified image on the right." >}}

Interestingly, although the overall accuracy is almost identical, the two
classifiers do not always make the same mistakes. They disagree on 34 of
the test images. Since the choice is between two options, only one of the
methods can be right on each. The projected kernel gets 15 of the 34
correct, and the classical SVM gets the other 19 right.

## Takeaways and next steps

This exercise shows that, using a simulated quantum circuit, we can
construct a quantum feature map that enables a machine learning algorithm
to classify images with almost the same accuracy as a conventional
approach. While we have not demonstrated a quantum advantage, it shows how
quantum and classical computing can work together in machine learning. The
quantum circuit provides a different way of representing the information,
while a classical machine learning algorithm uses this information to
learn and recognise patterns.

The wider research challenge is to identify problems where quantum feature
maps can capture useful relationships in data that are computationally
hard to capture with classical methods.

If you'd like to explore these ideas further, try using the
[OpenQARP notebook](https://github.com/OpenQARP/openqarp/blob/develop/examples/use_cases/vision_image_classification.ipynb)
to distinguish between more visually similar items such as shirts and
T-shirts. You could try varying the number of shadow settings. How do
these changes affect classification accuracy? Remember to use the same
training and test split for both classifiers.

[^1]: The encoding circuit is an example of an Instantaneous Quantum
    Polynomial-Time (IQP) circuit. See
    [Bremner et al., 2017](https://quantum-journal.org/papers/q-2017-04-25-8/)
    for their use in sampling experiments.

[^2]: `PauliShadow` requires an observable, so the code supplies `Z0`. The
    classifier uses `shadow.dataset`, and `expval_many` estimates the 24
    features from that dataset without collecting new measurements.
    `marginal=True` matches the notebook's per-observable estimation
    settings.
