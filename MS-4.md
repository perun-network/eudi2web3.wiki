# EUDI2web3 / EUDI4Cardano - MS 4
Commit/Tag: https://github.com/perun-network/eudi2web3/tree/v0.4.0

Implementation is finished, the demo website is available at https://eudi2web3.erdstall.dev/. Currently, only the `mall (bls12-381, 1 contribution)` configuration is deployed on-chain. Other configurations can generate proofs but cannot publish transactions because the corresponding verifier contracts are not deployed.

## Scope and limitations
- Credential revocation is not checked.
- Issuer identity is neither published nor checked against a trusted list, self-signed credentials are allowed.
- Only the small (bls12-381, 1 contribution) verifier configuration is currently deployed on-chain.
- Large credentials will need a bigger circuit configuration than small.

# Evidence of completion
Testing and Demo on the Preprod testnet (from MS3, circuit didn't change significantly):
- Deployment for bls12-381/small.1: https://preprod.cardanoscan.io/transaction/4d6b04f057b0894fa6ab1796b899884ad807523edad29ae27ce584845bbd5410?tab=utxo
- #1: https://preprod.cardanoscan.io/transaction/36b8121e146d38f81f962e34e9b70a4cc73ee3f6b08346fd098c85ea3b47c65b
- #2: https://preprod.cardanoscan.io/transaction/c681803915222ee3d91a13b50a975e61a623e57371be44b79987077d2302ea63
- #3: https://preprod.cardanoscan.io/transaction/262c88c733b9f0575fb40d941ea0aac1d84858646ea9bc477cfd1aaacbeccc9a
- #4: https://preprod.cardanoscan.io/transaction/92f1bec268470e3c6a61268968cef3811da447cdce5cb22e8e1aeb9dd71a2f88
- #5: https://preprod.cardanoscan.io/transaction/eb320ea8b2e5040f88288e2a704eb4e589ecf6ccb322c80d42d47136e55685bb (in MS3 video)

New runs for MS4:
- #6: https://preprod.cardanoscan.io/transaction/0b92dfe49ee32b22ea245e67c3fc153a264f05de9db95026b253c11bed5af969
- #7: https://preprod.cardanoscan.io/transaction/05b73e34dcf7ef5a6345e7c5ba1141fa750de140e2270d4a43f770d43a873c38
- #8: https://preprod.cardanoscan.io/transaction/dd2e2e242a2219a0793066a19d270f018db0b67ae779f83bd4dac3166fd30fcc
- #9: https://preprod.cardanoscan.io/transaction/e5a029ff7e5e58a0fc9f63197ef3f792d482c82705ef8ddb898784a51256ffe6
- #10: https://preprod.cardanoscan.io/transaction/3a7570a1041cfa6394689f494a2c189a75c94fd65ff4d1c1361e4d49e2d4c989

The script has a size of 1,384 Bytes, with the ex-units: mem=82561 steps=2414681297

Documentation and integration guides: https://github.com/perun-network/eudi2web3/tree/master/doc

## Performance
Performance measurements and opportunities for improvement can be found in the [MS-3 wiki page](https://github.com/perun-network/eudi2web3/wiki/MS-3).
