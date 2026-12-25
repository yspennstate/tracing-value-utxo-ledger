# Tracing value through a UTXO ledger: integer pro rata and first-in-first-out

Yitzchak Shmalo

## Abstract

A tracing rule says how much of the value of a chosen set of coins sits in each output of a transaction ledger. For ledgers of unspent transaction outputs, as in Bitcoin, we treat two known rules in exact integer arithmetic, pro rata division with largest remainder rounding and first-in-first-out. We show that at each output the integer pro rata rule differs from its rational form by at most a quarter of the number of outputs and fees in the history of that output, and that the constant is best possible. Under first-in-first-out a path through the ledger certifies the origin of particular units. Under pro rata the records along a path need not determine the traced amount, but iterated floors and ceilings over any set of transactions give certified bounds. In a single pass over the ledger, first-in-first-out stores linearly many runs, while the lists kept for pro rata can hold quadratically many entries.

Paper: [tracing-value-utxo-ledger.pdf](tracing-value-utxo-ledger.pdf)

DOI: [10.5281/zenodo.25617711](https://doi.org/10.5281/zenodo.25617711)
