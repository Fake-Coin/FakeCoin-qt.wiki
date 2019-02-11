## Genesis Block

|     Param     |                               Value                                |
| :------------ | :----------------------------------------------------------------- |
| pszTimestamp  | `<>Nomatter what Shwood says, he is forever not racist.<>`         |
| Hash          | `aec9203efaf5b35bdfc136477468830da578a1f5b21f4c59cf898dbb3fb17c33` |
| Merkle Root   | `4b93d6e51df856f85831ce4de87d0acf4cc0c7c3e01d7303e923919ef18f5d5a` |
| Block Version | 1                                                                  |
| Time          | 1512973198                                                         |
| Bits          | `0x1e10024c`                                                       |
| Nonce         | `0x0f5b6ac4`                                                       |

## Chain Parameters
|       Param       |                    Value                    |
| :---------------- | :-----------------------------------------: |
| Network Magic     | `{0x3C, 0xD1, 0xAF, 0x3E}` or `0x3eafd13c`  |
| POW Limit Bits    | `0x1e10024c`                                |
| Block Time        | 2.5 Minutes                                 |
| Target Interval   | 3.5 Days or 2016 Blocks                     |
| Halving Interval  | 840000                                      |
| Coinbase Maturity | 100 Blocks                                  |

## Address Parameters

|           Type            |         Prefix Byte          |
| :------------------------ | :--------------------------: |
|      P2PKH (PubKey)       |           `0x7F`             |
|     P2SH (ScriptHash)     |           `0x7D`             |
|      WIF ( PrivKey)       |           `0xFF`             |

## Activations

|       BIP       |    Height     |
| :-------------: | :-----------: |
|     BIP 34      |          1    |
|     BIP 65      |      40111    |
|     BIP 66      |      40111    |
|     CSV         |     217728    |
|     SegWit      |     217728    |

## More Information

- fakd           [Genesis Block](https://github.com/Fake-Coin/fakd/blob/master/chaincfg/genesis.go#L26)
- fakd           [Chain Params](https://github.com/Fake-Coin/fakd/blob/master/chaincfg/params.go#L229)
- FakeCoin-Qt    [Chain Params](https://github.com/Fake-Coin/FakeCoin-qt/blob/fakecoin-0.10.4/src/chainparams.cpp#L92)
- Block Explorer [Genesis Block](https://explorer.fakco.in/b/12W3DL8BWt)