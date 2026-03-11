# EUDI2web3 / EUDI4Cardano

## Research Report (Output A)

Report on zk-SNARKs for EUDI Credentials for Interoperability with Cardano: [eudi4cardano_report.pdf](https://github.com/user-attachments/files/25548071/eudi4cardano_report.pdf)

### Comparison table and summary

## Comparison of zk-SNARK Backends for EUDI Credential Proofs on Cardano

| Criterion | Groth16 | Plonky2 | Ligero / Ligero-based |
|---|---|---|---|
| **Proof size** | Constant-size, ideal | Larger (polylogarithmic) | Largest (roughly grows with square root of circuit size) |
| **Verifier cost** | Very low | Higher than Groth16 | Highest among the three |
| **Prover cost** | Moderately high | Moderately high, but favorable regarding recursion | Can be favorable when using tailored ECDSA/SHA-256 constructions |
| **Trusted setup** | Yes, circuit-specific | No, transparent | No, transparent |
| **Tooling maturity** | High, mature ecosystem | Moderate | Lower / less mature |
| **Suitability for on-chain verification (Plutus)** | Best fit | Possible, but less efficient regarding expensive verification | Less suitable, expensive verification |
| **Overall fit for EUDI + Cardano** | **Recommended default choice** | Alternative when transparent setup or recursion is required | Interesting for specialized prover optimizations, but currently less practical |

## Summary

For the EUDI4Cardano setting, **Groth16 is the most practical default choice** because it provides:

- constant-size proofs
- the lowest verifier complexity
- the best fit for on-chain verification in Plutus smart contracts
- mature tooling and engineering support

**Plonky2** becomes attractive when **transparent setup** or **recursion** is a strict requirement, but its larger proofs and higher verifier costs make it less suitable for on-chain validation.

**Ligero-based constructions** are interesting because they can improve prover performance for specialized ECDSA/SHA-256 constructions, but their higher verification overhead and lower tooling maturity currently limit their applicability in this setting.


## PoC Implementation timing measurements (Output B)

### PoC Circuit prover times
All measurements have been made on a Lenovo Thinkpad P15s:
- CPU: i7-10610U CPU @ 1.80GHz, 4 cores, 8 threads

### BN254
```
$ make bn254 && cargo run --release

non-linear constraints: 2480137
linear constraints: 264776
public inputs: 32
private inputs: 8220
public outputs: 0
wires: 2732751
labels: 6067860

Header: {"alg":"ES256"}
Body: {"_sd":["Vepwtqzt_NThWMcIrnN7n0_cq7Ho9O3Oq2iX9qreLQA","YWzSvbPp-4D0Khprj-mqj2o8BIAs8l_dy3phyK6rLnE","a-TYumdx8NEw_Wuk3x2DIvhZEVw73tFiLOYA-ryHGDI"],"sub":"6c5c0a49-b589-431d-bae7-219122a9ec2c","birthdate":"1940-01-01","given_name":"foobar","foo":"bar","baz":{"_sd":["N1cNuW1LEHWmYGB9gDR5BD2nlE1eyJ7F7nssQXJFpro","fMhAPlF2TellynH-D7BljLBzZta5KXyhKK5CX9ZDvYA"],"hello":"world"},"_sd_alg":"sha-256","iss":"https://example.com/issuer","iat":1683000000,"exp":1883000000}
----------------------------------------------------------------------------------------------------
Found always-disclosed value for given_name
Loading zkey ...
INFO: ZKey loading finished 2.330 seconds
INFO: Input preparation finished 0.000 seconds
INFO: Generating witness ...
INFO: Witness generation finished 144.501 seconds
INFO: Generating proof ...
INFO: Proof generation finished 35.301 seconds
INFO: Verifying proof ...
INFO: Proof verification finished 0.001 seconds
Value (from pub_input): "foobar"
Proof is valid
```

### BN254 without Hash+Signature verification
```
$ make bn254 && cargo run --release

template instances: 46
non-linear constraints: 9975
linear constraints: 4963
public inputs: 32
private inputs: 8220 (8195 belong to witness)
public outputs: 0
wires: 22517
labels: 93516

Header: {"alg":"ES256"}
Body: {"_sd":["7hOnMBt53U9dHAf0-l5IrdVbYTmZxU9Ucw07IQUPSDk","MpWnSJHB-DBBA4yprbJOdB-GWgltFl_t5kBi6M45oz8","kgqt8b9m330IB20isnqDzk9p9H4SS08tBDCAM62sy4I"],"sub":"6c5c0a49-b589-431d-bae7-219122a9ec2c","birthdate":"1940-01-01","given_name":"foobar","foo":"bar","baz":{"_sd":["4pojkorcDehLQKuB5T7xbuuMIiYozL2D1KpvF4HZRDc","ebFfj2MXJRrT8iIW6lEsTOdMMBL93sGczPl5cs0PFsc"],"hello":"world"},"_sd_alg":"sha-256","iss":"https://example.com/issuer","iat":1683000000,"exp":1883000000}
----------------------------------------------------------------------------------------------------
Found always-disclosed value for given_name
Loading zkey ...
INFO: ZKey loading finished 0.032 seconds
INFO: Input preparation finished 0.000 seconds
INFO: Generating witness ...
INFO: Witness generation finished 0.049 seconds
INFO: Generating proof ...
INFO: Proof generation finished 0.299 seconds
INFO: Verifying proof ...
INFO: Proof verification finished 0.003 seconds
Value (from pub_input): "foobar"
Proof is valid
```

### BLS12381 without Hash+Signature verification
> [!note]
> BLS12381 proof verification currently fails due to a bug in the Prover library, see https://github.com/zkmopro/mopro/issues/697
> I've decided to include these results regardless, as the measurements may still provide some values.

```
$ make bls12381 && cargo run --release

template instances: 46
non-linear constraints: 9975
linear constraints: 4963
public inputs: 32
private inputs: 8220 (8195 belong to witness)
public outputs: 0
wires: 22517
labels: 93516

Header: {"alg":"ES256"}
Body: {"_sd":["6ynFshXtM958GD5Hu8EdEaOgz-pImXGbfTRYJcT_RnE","M3a_8D99enTL94G_RhInoPuNguu5jwKBBr5_eW1NQvs","bapLWG7y-WrGAH5tGUkmikDBXdHYXnqnINVNi5lAHP0"],"sub":"6c5c0a49-b589-431d-bae7-219122a9ec2c","birthdate":"1940-01-01","given_name":"foobar","foo":"bar","baz":{"_sd":["-Lk-Dkajyj5kFZ7wZ_jVqYmqUFSlQbnfd9vpK0V_pvQ","3D-E7zaA4PlmxLtiCbNBYNP8MR3QtZzyReANovAT6hI","nz3pEeofIWhXsBoSbUmjYUUpQZA96lRX2KQb-QWg5cY"],"hello":"world"},"_sd_alg":"sha-256","iss":"https://example.com/issuer","iat":1683000000,"exp":1883000000}
----------------------------------------------------------------------------------------------------
Found always-disclosed value for given_name
Loading zkey ...
INFO: ZKey loading finished 6.047 seconds
INFO: Input preparation finished 0.000 seconds
INFO: Generating witness ...
INFO: Witness generation finished 0.034 seconds
INFO: Generating proof ...
INFO: Proof generation finished 0.291 seconds
INFO: Verifying proof ...
INFO: Proof verification finished 0.004 seconds
Value (from pub_input): "foobar"
Proof is NOT valid
```