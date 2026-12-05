# Quantum Cryptography: PQC and QKD

Slides and a hands-on notebook for the talk **Quantum Use Cases (III): Quantum Cryptography**, presented at the **Quantum AI Frontier** workshop (20 December 2026, Bibliotheca Alexandrina, Alexandria, Egypt).

The talk explains how quantum computers threaten today's public-key cryptography and the two main defences: **post-quantum cryptography (PQC)**, which is new mathematics running on ordinary computers, and **quantum key distribution (QKD)**, which gets its security from quantum physics. The notebook lets you run the key ideas yourself.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/raghadenawar23/Quantum_Cryptography_Talk/blob/main/Quantum_Cryptography_Notebook.ipynb)

## Contents

| File | What it is |
|---|---|
| `Quantum_Cryptography_Notebook.ipynb` | The Colab notebook (Qiskit, ML-KEM, hybrid key, Mosca calculator) |
| `Quantum_Cryptography_Talk.pdf` | The 19-slide talk as a PDF |
| `LICENSE` | MIT License |

## The notebook

Click the Colab badge above, then choose **Runtime, Run all**. Everything runs on a free Colab CPU, and the first cell installs the packages (about a minute).

| Part | What you do |
|---|---|
| 1. QKD with Qiskit | Build a Bell state; simulate BB84 with and without an eavesdropper; see about 0% errors without Eve and about 25% with her; plot the error rate against how much Eve intercepts and the secret key fraction against the error rate |
| 2. PQC: ML-KEM | Run an ML-KEM key exchange; compare key and ciphertext sizes for ML-KEM-512, 768, and 1024; an optional cell tries the `oqs` (liboqs) library |
| 3. Hybrid key | Combine an X25519 secret with an ML-KEM secret through HKDF, and see why breaking only one half does not reveal the key |
| 4. Migration | A Mosca risk calculator: edit your assets and the time to a quantum computer, and see which data is already at risk |
| Appendix | A toy RSA key broken by factoring, and how a period leads to the factors (the idea behind Shor's algorithm) |

### Run it locally

```bash
git clone https://github.com/raghadenawar23/Quantum_Cryptography_Talk.git
cd Quantum_Cryptography_Talk
python -m venv .venv
source .venv/bin/activate          # on Windows: .venv\Scripts\activate
pip install qiskit qiskit-aer kyber-py cryptography matplotlib pandas jupyter
jupyter notebook Quantum_Cryptography_Notebook.ipynb
```

## The talk

| Slides | Topic |
|---|---|
| 1 to 3 | The quantum threat (Shor, Grover, harvest now, decrypt later) and the two answers, PQC and QKD |
| 4 to 7 | PQC: Learning With Errors, the NIST standards, ML-KEM code, hybrid key code |
| 8 to 10 | QKD: BB84 in five steps, how an eavesdropper is detected, BB84 in Qiskit |
| 11 to 15 | QKD in practice, where this is used, which to choose, the migration deadlines, what to do now |
| 16 to 18 | The notebook, takeaways, questions |

## Notes and limits

- **Teaching material.** The code is for learning. It is not production cryptography and has not been security reviewed.
- **ML-KEM library.** The notebook uses `kyber-py`, a pure-Python ML-KEM implementation that installs everywhere. It is slow and not hardened against side channels. The optional liboqs cell needs the `oqs` package, which builds a C library and may take several minutes in Colab. Algorithm names depend on the version (`ML-KEM-768` or `Kyber768`).
- **Standards status.** Statements about standards reflect sources checked in early December 2026: NIST IR 8547 is final (27 October 2026), with quantum-vulnerable public-key algorithms deprecated after 2030 and disallowed after 2035; the Falcon-based standard (FN-DSA, FIPS 206) and HQC were still in progress. Check NIST for current status before relying on them.
- **Package versions.** The notebook was tested with recent versions of Qiskit, Qiskit Aer, kyber-py, cryptography, pandas, and matplotlib. Newer versions may behave differently.

## References

- NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), and FIPS 205 (SLH-DSA)
- NIST IR 8547, Transition to Post-Quantum Cryptography Standards
- Bennett and Brassard (1984), the original BB84 protocol
- Scarani et al. (2009), The security of practical quantum key distribution
- Regev (2005), On lattices, learning with errors, random linear codes, and cryptography
- Qiskit documentation and the Open Quantum Safe project

## License

Released under the [MIT License](LICENSE).

## Credits

Talk and notebook by Raghade Nawar. The slides use a Slidesgo template; see the credits on the last slide.

Contact: [raghadenawwar@gmail.com]
