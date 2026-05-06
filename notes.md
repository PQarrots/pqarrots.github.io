# Overview of the literature/project

We give here a very high level overview of the different parts of the project
and relevant literature. This is not meant to be exhaustive, just to allow
people to catch up quickly.
We refer to the actual repositories for more details.

#### Group Action Implementation

The scheme we aim to implement is
[qt-Pegasis](https://eprint.iacr.org/2025/1859), other relevant literature is:
- [4D isogenies](https://eprint.iacr.org/2024/1180), main core of isogeny
  computations for qt-Pegasis.
- [Pegasis](https://eprint.iacr.org/2025/401), the predecessor of qt-Pegasis.

#### Cryptographic Schemes

The original paper proposing the use of group actions for threshold
cryptography is [Threshold Schemes from Isogeny
Assumptions](https://eprint.iacr.org/2019/1288) in which a signature scheme and
a threshold PKE scheme are proposed.

##### Signature (S1)

For the signature scheme the relevant literature is:
- [Sashimi](https://eprint.iacr.org/2019/1360), provides an actively secure threshold signature scheme from group actions, still limited by the number of group actions required.
- [2023/1464](https://eprint.iacr.org/2023/1464), that shows that we always need to employ some kind of round-robin in a distributed group action signing treating the group action as a black box.
- [Threshold GRASS](https://eprint.iacr.org/2023/859), that focuses on the non-abelian group action case. Recently improved in [2025/085](https://eprint.iacr.org/2025/085) to also consider adaptive security and a more efficient protocol.
- We consider also some optimizations of the signature scheme from 

For now we plan to use the original scheme with 3 relevant modifications:
- Using a different sharing scheme (more on this later),
- Using more efficient interactive proofs from [2023/984](https://eprint.iacr.org/2023/984),
- Separating the *message-independent* commitment generation (one round-robin + interactive proofs, around `2T` rounds) from the *message-dependent* response generation (2 rounds), as in [FROST](https://link.springer.com/chapter/10.1007/978-3-030-81652-0_2).

Other schemes were considered, but for now we focus on this one.
Some signature oriented optimizations are under consideration, like the
ones from from [2023/718](https://eprint.iacr.org/2023/718) and [CSI-FiSh](https://eprint.iacr.org/2019/498), and others yet to be published focusing on 2D isogenies.

More info in [this part of the notes](https://github.com/Threshold-Group-Actions/notes/blob/main/signature/tsign_main.tex).

##### TPKE (S2)

For the threshold PKE there is not much literature, the only group action scheme
we are aware of is the one from [2021/1109](https://eprint.iacr.org/2021/1109),
in which they consider a weaker security model.

We thus have to come up with an *ad-hoc* security model incorporating the round
robin structure, with still some open questions, and to design a new protocol.
The protocol relies on 
- the [WaterSQI scheme](https://eprint.iacr.org/2025/1737) for security against
  malicious encapsulators,
- the [Mokrani-Jao proofs](https://eprint.iacr.org/2023/984) for security against
  corrupted decapsulators.

More info in [this part of the notes](https://github.com/Threshold-Group-Actions/notes/blob/main/pke/tpke_main.tex) (actually in the overleaf for now).

##### Sharing Scheme and DKG (S4)

The Secret Sharing Scheme is relevant for the particular access structure we
want to target. Note: with PEGASIS we can actually instantiate the group action
for any security level, however, we do not know the order of the class group.
This means we cannot model the action as the modular integers acting on the set
of oriented curves, only as the integers. The relevant options are:
- [Integer shamir-like secret sharing](https://link.springer.com/chapter/10.1007/978-3-540-30580-4_24) scheme (that uses [Integer Linear Secret Sharing](https://eprint.iacr.org/2006/044) as a general framework).
It is efficient but requires to *filter out* some factors from the class number.
- [Vandermonde Secret Sharing](https://link.springer.com/chapter/10.1007/bfb0000421), with minimal assumption but larger shares.
- [Black Box Secret Sharing](https://link.springer.com/chapter/10.1007/3-540-45708-9_18), recently re-discovered and in exploration.

For the distributed key generation the more relevant literature is:
- [CSI-RAShi](https://eprint.iacr.org/2020/1323) that provides a DKG for group
  actions, but requires costly non-interactive proofs.
- [CSI-SharK](https://eprint.iacr.org/2022/1189) that improves the sharing using
  an additional assumption (sadly attacked in
  [2025/376](https://eprint.iacr.org/2025/376)).
- [VSS from Distributed ZK Proofs and
  Applications](https://eprint.iacr.org/2023/992) that provides a more efficient
  DKG, with more peer-to-peer communication.

This are really easy to generalise to the previous general secret sharing
schemes, what remains open is to improve their efficiency.

More info in [this part of the notes](https://github.com/Threshold-Group-Actions/notes/blob/main/keygen/kg_main.tex).

#### Quantum Security analysis

The quantum security analysis groups aims to:

- analyse the actual quantum complexity of evaluating the group action, in the
  light of the recent advances on isogeny computations ([qt-Pegasis](https://eprint.iacr.org/2025/1859),
  [4D isogenies](https://eprint.iacr.org/2024/1180) and others);
- try to unify the discussion from 
    - https://eprint.iacr.org/2019/725
    - https://arxiv.org/abs/1806.03656
    - https://eprint.iacr.org/2018/1059
    - https://eprint.iacr.org/2018/537


More info in [this part of the notes](https://github.com/Threshold-Group-Actions/notes/blob/main/quantum/quantum_main.tex) (actually in the overleaf for now).
