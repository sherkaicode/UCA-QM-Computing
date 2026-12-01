## 3. Quantum Algorithm and Circuit Architecture

### 3.1 Spatial Discretization and Amplitude Encoding
To simulate a continuous single-particle wavefunction on a digital quantum computer with finite resources, both space and time must be discretized [2]. Because the Razavy potential $V(x)$ grows exponentially as $\frac{\beta^2}{8}e^{4|x|}$ for large $|x|$, the wavefunction is strongly confined and decays rapidly to zero outside a finite region $[-d, d]$.

#### Symmetric Cell-Centered Spatial Grid
Following the discretization scheme of Benenti and Strini [2], we divide the finite domain $[-d, d]$ into $N = 2^n$ uniform intervals of width

$$\Delta x = \frac{2d}{2^n},$$

where $n$ is the number of qubits in the quantum register. Each grid point is placed at the center of its interval:

$$x_k = -d + \left(k + \frac{1}{2}\right)\Delta x, \qquad k \in \{0, 1, \dots, 2^n - 1\}.$$

In our primary simulation, we use $n = 6$ qubits ($N = 64$ grid points) over the domain $[-2.8, 2.8]$, yielding a spatial resolution of $\Delta x = 0.0875$. This spacing is much smaller than the characteristic width of the localized wavepackets ($\sigma = 0.35$) and the separation between the vacuum minima ($2x_+ \approx 3.28$), ensuring an accurate discrete representation of the continuous dynamics [2].

Using a cell-centered grid rather than an endpoint-inclusive grid (such as the default `np.linspace`) provides three critical advantages for this simulation:
1. **No periodic endpoint overlap:** Because the Quantum Fourier Transform enforces periodic boundary conditions, excluding the duplicate boundary endpoints prevents the first and last grid points from mapping to the same physical position.
2. **Exact reflection symmetry:** Every grid point satisfies $x_{N-1-k} = -x_k$, with no point sitting directly at $x = 0$. This preserves exact discrete parity, guaranteeing that the discretized even ground state $\psi_0(x_k)$ and odd first-excited state $\psi_1(x_k)$ remain strictly orthogonal ($\sum_k \psi_0^*(x_k)\psi_1(x_k) = 0$).
3. **Direct single-qubit vacuum readout:** The grid splits evenly across $x = 0$ at index $k = 2^{n-1}$. Consequently, all left-well positions ($x_k < 0$) correspond to $k < 2^{n-1}$ (most significant bit $k_{n-1} = 0$), while all right-well positions ($x_k > 0$) correspond to $k \ge 2^{n-1}$ ($k_{n-1} = 1$).

#### Amplitude Encoding and Discrete Normalization
Each integer grid index $k$ is mapped to its $n$-bit binary representation,

$$k = k_{n-1}2^{n-1} + k_{n-2}2^{n-2} + \dots + k_1 2^1 + k_0, \qquad k_j \in \{0, 1\},$$

and associated with the computational basis state $|k\rangle \equiv |k_{n-1}\rangle \otimes \dots \otimes |k_1\rangle \otimes |k_0\rangle$ of the $n$-qubit register [2]. The continuous wavefunction $\psi(x, t)$ is then **amplitude-encoded** directly into the $2^n$ complex probability amplitudes of the quantum state:

$$|\psi(t)\rangle = \sum_{k=0}^{2^n - 1} c_k(t)|k\rangle = \frac{1}{\mathcal{N}}\sum_{k=0}^{2^n - 1} \psi(x_k, t)|k\rangle,$$

where the discrete $L_2$ normalization constant

$$\mathcal{N} = \sqrt{\sum_{k=0}^{2^n - 1} |\psi(x_k, t)|^2}$$

enforces the unit-norm condition $\sum_{k=0}^{2^n-1} |c_k(t)|^2 = 1$ required for a valid quantum state [2]. Because $n$ qubits store $2^n$ amplitudes simultaneously, doubling the spatial resolution requires adding only a single qubit—an exponential reduction in memory compared to the $O(N)$ storage needed classically [2].

#### State Preparation in Qiskit
In Qiskit, qubits are ordered in **little-endian** convention, where qubit $q_0$ represents the least significant bit ($k_0$) and qubit $q_{n-1}$ represents the most significant bit ($k_{n-1}$), matching the binary indexing above. To load either initial state—the exact localized vacuum superposition $\psi_{\text{vac}}(x_k, 0)$ or the momentum-kicked Gaussian $\psi_{\text{gauss}}(x_k, 0)$—into the register, we apply a state-preparation unitary $\hat{S}$ to the default $|0\rangle^{\otimes n}$ state:

$$|\psi(0)\rangle = \hat{S}|0\rangle^{\otimes n}.$$

In our implementation, $\hat{S}$ is synthesized via Qiskit's `QuantumCircuit.initialize()` routine, which decomposes arbitrary amplitude vectors into elementary single-qubit rotations and CNOT gates. While general state preparation scales exponentially as $O(2^n)$ gates, it is exact and computationally lightweight for our $n = 6\text{–}8$ qubit registers, allowing us to focus on the accuracy and scaling of the time-evolution circuit.
