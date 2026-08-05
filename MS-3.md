# EUDI2web3 / EUDI4Cardano - MS 3
Commit/Tag: https://github.com/perun-network/eudi2web3/tree/v0.3.1

We completed the zk-circuit and the verification work started in MS2. Proofs are now generated server-side, bound to a user-specified Cardano address, and submitted to the Plutus smart contract for on-chain verification. The resulting on-chain usage remains unlinkable, while binding proofs to an address prevents an observer from reusing a proof extracted from on-chain data.

The Plutus smart contract ([eudi2web3_demo.ak](https://github.com/perun-network/eudi2web3/blob/v0.3.0/verifier/cardano/validators/eudi2web3_demo.ak)) verifies the zk-proof before unlocking the protected UTxO, demonstrating successful on-chain verification. It was tested and deployed on the preprod testnet ([deployment transaction](https://preprod.cardanoscan.io/transaction/4d6b04f057b0894fa6ab1796b899884ad807523edad29ae27ce584845bbd5410?tab=utxo)).

The demo website is available at https://eudi2web3.erdstall.dev/. This deployment serves as our staging environment and therefore may change during ongoing development. It supports selecting different circuit sizes and curves; however, only the `small (bls12-381, 1 contribution)` configuration is currently deployed on-chain. Other configurations can generate proofs but cannot publish transactions because the corresponding verifier contracts are not deployed.

The originally planned minimal CLI demonstrator was replaced by the web-based demonstrator. It provides the same end-to-end credential request, proof generation, local verification, and Cardano Preprod submission workflow while making each step directly accessible to reviewers.

## Scope and limitations

- Credential revocation is not checked.
- Issuer metadata validation is omitted.
- Issuer certificate-chain trust is handled outside the zk-circuit.
- Only the `small (bls12-381, 1 contribution)` verifier configuration is currently deployed on-chain.
- The web-based demonstrator replaces the originally planned minimal CLI application.

## Evidence of completion
- Testing and Demo on the Preprod testnet:
    - Deployment for `bls12-381/small.1`: https://preprod.cardanoscan.io/transaction/4d6b04f057b0894fa6ab1796b899884ad807523edad29ae27ce584845bbd5410?tab=utxo
    - #1: https://preprod.cardanoscan.io/transaction/36b8121e146d38f81f962e34e9b70a4cc73ee3f6b08346fd098c85ea3b47c65b
    - #2: https://preprod.cardanoscan.io/transaction/c681803915222ee3d91a13b50a975e61a623e57371be44b79987077d2302ea63
    - #3: https://preprod.cardanoscan.io/transaction/262c88c733b9f0575fb40d941ea0aac1d84858646ea9bc477cfd1aaacbeccc9a
    - #4: https://preprod.cardanoscan.io/transaction/92f1bec268470e3c6a61268968cef3811da447cdce5cb22e8e1aeb9dd71a2f88
    - #5 (in video): https://preprod.cardanoscan.io/transaction/eb320ea8b2e5040f88288e2a704eb4e589ecf6ccb322c80d42d47136e55685bb
- The script has a size of 1,384 Bytes, with the ex-units: mem=82561 steps=2414681297

### Negative verification behavior

Negative on-chain transaction hashes are not applicable to the normal workflow. Every generated proof is [verified locally before submission](https://github.com/perun-network/eudi2web3/blob/v0.3.0/src/lib.rs#L863-L896); an invalid proof is rejected and no transaction is created. If a manipulated proof, claim value, or address binding is submitted outside the normal workflow, the Plutus validator reconstructs the public inputs and [`groth_verify` fails](https://github.com/perun-network/eudi2web3/blob/v0.3.0/verifier/cardano/validators/eudi2web3_demo.ak#L25-L45), causing script validation to fail. Consequently, no successful verification transaction exists for such negative cases.

## Performance measurements
Proving time is primarily determined by two factors: the proving backend (we are currently limited to snarkjs for bls12-381) and the single-threaded, automatically generated witness generation, which accounts for a significant portion of the runtime.

Compared to snarkjs, the Multiuse Arkworks prover reduces proving time by approximately 86% and peak memory usage by approximately 82% for the bn254 configuration.

The measurements below are split into multiple phases, with different threading characteristics:
- Input preparation: Verifies the credential off-circuit and computes the necessary byte offsets (easier and cheaper than when done in Witness). This is very fast compared to the other phases.
- Witness: Takes the prepared input and computes the witness (all signals in the circuit). It is single-threaded.
- Prove: Takes the witness to generate the zk-proof. It utilizes all available CPU cores for most of its execution.
- Verify: This final step just checks validity before returning the proof. It is generally very fast, but running with snarkjs still has a significant overhead.
- Total: Contains all of the above and thus everything needed for proof generation. It does not include building the transaction for publishing on-chain.

### Hardware
We have tested on two machines:
A Thinkpad P15s:
- CPU: Intel(R) Core(TM) i7-10610U CPU @ 1.80GHz
- CPU: 4 Cores, 8 Threads, 1800 MHz, 8192 KB cache
- RAM: 32 GB

server: A more powerful VM:
- CPU: Xeon(R) Gold 5120
- CPU (as presented to the VM): Common KVM processor
- CPU: 14 Cores, 2200 MHz, 16384 KB cache
- RAM: 64 GB

### Prover (snarkjs vs Multiuse Arkworks)
Initially we implemented the prover based on [circom-prover](https://docs.rs/circom-prover/latest/circom_prover/), which uses the crates from Arkworks. "Multiuse Arkworks" is a small modification to it that keeps the proving key in-memory instead of loading it for every proof. Unfortunately, it [cannot currently be used](https://github.com/zkmopro/mopro/issues/697) for the bls12-381 curve, which is why we have to fall back to the slower snarkjs-based prover.

The difference is significant: Multiuse Arkworks reduces the "Prove" phase by around 86% and peak memory consumption by around 82% compared to snarkjs. Bls12-381 has generally been a bit slower than bn254 during testing, but a similar reduction could be expected for bls12-381, too.

Device | acpi profile | Circuit | Curve | Prover | Witness | Prove | Verify | Total | Note
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
server | - | small | bn254 | Multiuse Arkworks | 124.330s | 24.162s | 0.002s | 148.5s | Highest observed system RAM: 7.11 GB, Highest observed eudi2web3 RAM: 6.7 GB
server | - | small | bn254 | snarkjs | 125.049s | 167.091s | 1.584s | 293.726s | Snarkjs RAM usage: 29 GB (res)
server | - | small | bls12-381 | snarkjs | 118.36s | 224.090s | 2.02s | 344.477s | Largest observed RAM approx. 37 GB (res)

### Prover latency
During development we usually disable ECDSA and SHA256 computation in the zk-circuit (the `_nocrypto` variants). All other logic that runs in the zk-circuit (Base64, JSON, ...) is still included.

Device | acpi profile | Circuit | Curve | Prover | Witness | Prove | Verify | Total | Note
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
Thinkpad P15s | balanced | small_nocrypto | bls12-381 | snarkjs | 0.380s | 93.520s | 4.103s | 98.010s |  
Thinkpad P15s | performance | small_nocrypto | bls12-381 | snarkjs | 0.325s | 23.319s | 1.388s | 25.037s | Largest RAM by snarkjs approx. 3.5 GB (res)
server | - | small_nocrypto | bls12-381 | snarkjs | 0.586s | 31.401s | 1.990s | 33.981s | Largest RAM by snarkjs approx. 6 GB (res)
server | - | small_nocrypto | bn254 | Multiuse Arkworks | 0.616s | 2.549s | 0.002s | 3.172s | Passive RAM usage: 4.2 GB
server | - | small_nocrypto | bn254 | snarkjs | 0.577s | 20.783s | 1.583s | 22.948s |  

The following table shows the full circuit including ECDSA and SHA256 computations, as used in practice:

Device | acpi profile | Circuit | Curve | Prover | Witness | Prove | Verify | Total | Note
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
Thinkpad P15s | performance | small | bls12-381 | snarkjs | - | - | - | - | OOM killed at 21 GB (while proving)
server | - | small | bls12-381 | snarkjs | 118.36s | 224.090s | 2.02s | 344.477s | Largest observed RAM approx. 37 GB (res)
server | - | small | bls12-381 | snarkjs | 118s | 207s | 2.06s | 327s | MS3 submission tx 1/5
server | - | small | bls12-381 | snarkjs | 121s | 194s | 1.96s | 317s | MS3 submission tx 2/5

## Possible performance improvements
Witness generation remains the largest opportunity for reducing latency, while replacing snarkjs would significantly reduce hardware requirements.

The following sections document the optimization opportunities we investigated, along with their expected benefits and implementation trade-offs.

### Prove
The largest improvement would be to get the "Multiuse Arkworks" prover working with bls12-381. This would likely cut down "Prove" by 86% and should thus reduce Total by approx. 53%.

### Witness
The auto-generated "Witness" is very slow compared to what we were expecting, and as shown above this is especially noticeable when enabling ECDSA and SHA256. This seems to be mainly due to the way the auto-generated code is structured and because it does not utilize additional information like that the performed computation is SHA256.

The fastest performant option (but also requiring the most effort) would be to replace the auto-generated witness generation with custom code, which effectively means implementing the in-circuit computation a second time and relying on optimization choices within circom. Any circuit change would require updating the witness generation code.

Another option we explored is to replace the codegen. Benchmarking with a circuit that only computes SHA256 has shown that replacing the current w2c2 with the C++ codegen (separate executable) can improve Witness by 56% (despite going through files and a separate process). Directly linking the C++ code via FFI results in difficulties due to naming conflicts between circuits, but is a bit more efficient than the separate executable. This approach also has drawbacks. Compiling the auto-generated C++ code for a circuit containing ECDSA took over 15 minutes (without optimizations in C++). The C++ source code file generated by circom is about 15 MB. So replacing w2c2 with the C++ codegen is possible but far from optimal.

Replacing only the slow parts of the auto-generated code may be the best opportunity for improvement. For the only_sha circuit this has reduced proving times by 85% compared to the C++ codegen, and 93% compared to w2c2. However this only applies to 34% of the witness signals in the full circuit, so the Witness time should reduce by approx. 31%, which by itself should reduce total proving latency by approx. 12%.

Another very slow part of witness generation is on ECDSA, but replacing it is more difficult compared to replacing SHA256, we have not done any performance measurements on that.

Benchmarking the C++ codegen (on the "tiny" circuit which still does the full logic, but can only handle extremely small credentials) has shown that 29% of the "Witness" time is spent with allocations and copying signals around, which can likely be partially avoided with the optimizations described above.

Another place that has a significant overhead is in the memory representation of the witness. Changing the bit-signal areas of SHA256 computation from bigint to a compact bit array has reduced the overhead of the custom SHA256 witness generation by an additional 95%, showing that a significant amount of time is spent due to inefficient memory representation. The main problem is that this representation is not easily compatible with the existing libraries/implementations and converting back to `Vec<BigInt>` would defeat the purpose. This optimization is thus likely not really practical.
