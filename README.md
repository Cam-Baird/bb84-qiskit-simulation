# BB84 Quantum Key Distribution: Intercept-Resend Attack Simulation

A qubit-level simulation of the BB84 protocol in Qiskit. It quantifies how an eavesdropper running an intercept-resend attack disturbs the shared key, and how quickly the two parties can detect her.

![Detection probability vs. number of check bits](detection_vs_k.png)

## Results
Simulation matches the analytic predictions throughout:

| Quantity | Theory | Simulated |
|---|---|---|
| Sifted-key error rate, full attack | 25% | ≈ 24–25% |
| Fraction of key Eve learns, full attack | 50% | ≈ 51% |
| Check bits for ≥ 99.9% detection, full attack | 25 | 25 |
| Error rate / leaked fraction, Eve intercepts a fraction *f* | *f*/4, *f*/2 | matches across *f* = 0–1 |

Another result: with 50 check bits, an Eve who keeps her detection risk under 10% can intercept fewer than 1% of the qubits, and she learns only about 0.4% of the key.

## Contents
- `bb84_intercept_resend.ipynb`: the full simulation, with outputs saved. It covers encoding in two bases, sifting, the intercept-resend attack, detection probability against the number of check bits, partial interception, and the geometric distribution of the first detected error.

## Run it
```bash
pip install -r requirements.txt
jupyter notebook bb84_intercept_resend.ipynb
```
It uses Qiskit Aer's stabilizer simulator, so hundreds of qubits per circuit run in seconds.

## Background
I put this together in fall 2026 for the post-quantum cryptography group I lead in Yale's undergraduate quantum computing club. Members worked through a teaching version of the notebook to see how BB84 catches an eavesdropper.

The code was written with help from Claude (AI).
