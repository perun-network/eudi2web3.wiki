# EUDI2web3 / EUDI4Cardano - MS 2
Commit/Tag: https://github.com/perun-network/eudi2web3/tree/v0.2.0

We've implemented the OpenID flow (and front-end website) to receive a Credential VP, verify it in the zk-circuit from MS 1 (which was initially planned for MS 3) and forward the resulting proof (which contains only the extracted claim and is not link-able to other uses of the Credential to the smart contract.

The Plutus smart contract ([eudi2web3_demo.ak](https://github.com/perun-network/eudi2web3/blob/master/verifier/cardano/validators/eudi2web3_demo.ak)) verifies the zk-proof (also initially planned for MS 3) and demonstrates a this by unlocking locked funds. It was tested and deployed on the preview testnet ([deployment transaction](https://preview.cexplorer.io/tx/f5ad1518a7c44bad120c42cf5e9b1d0d5248399d7185eb13849facae00723509)).

The demo website is deployed at https://eudi2web3.erdstall.dev/ (note that this deployment will not accept large credentials, skips signature verification for faster iteration cycles and may break during further development as it is our staging environment.

We have skipped the "trusted endorser signature" variant described in [Milestone 2](https://milestones.projectcatalyst.io/projects/1400052/milestones/2) and have already done zk proof verification described in [Milestone 3](https://milestones.projectcatalyst.io/projects/1400052/milestones/3).

## Evidence of completion
- Repository: https://github.com/perun-network/eudi2web3/tree/v0.2.0
- It can be locally executed, but preparation of key material can take multiple days (especially for bls). [Documentation](https://github.com/perun-network/eudi2web3/wiki/Protocol)
- Testing and Demo on the public testnet:
  - Script: https://preview.cexplorer.io/script/015180f140c3914f852291531e1f731d1cdb1d2466a7fb655db4903c?tab=uses
  - Deployment: https://preview.cexplorer.io/tx/f5ad1518a7c44bad120c42cf5e9b1d0d5248399d7185eb13849facae00723509
  - #1: https://preview.cexplorer.io/tx/a8f534786797d2402a9bcb326b9fa69e3574ed93bf4fc4e8087ce499f9c4b1b8
  - #2: https://preview.cexplorer.io/tx/6e005599df16a47a9c1e2643268d66f45b9dad09f535841e94734b540b30d26d
  - #3: https://preview.cexplorer.io/tx/fb881ec0e9a91bc1d8345d645ee787fdb6acae99d8a951ab88363c36de8376a5
  - #4: https://preview.cexplorer.io/tx/c5c4bede21ceb13d0342f094d904a346691ceaf81995254134b66a6cb64cbf73
  - #5: https://preview.cexplorer.io/tx/4af9643b19a6705217dd70daf7469915bb0455d02ec6ca503386ae4bb0fec5c5
- Documentation of protocol steps: https://github.com/perun-network/eudi2web3/wiki/Protocol
- Demo Video: https://youtu.be/lYt0WrXWlaE