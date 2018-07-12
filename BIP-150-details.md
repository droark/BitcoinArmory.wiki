# BIP 150/151 support in Armory
## Overview
As of v0.97, Armory supports [BIP 150](https://github.com/bitcoin/bips/blob/master/bip-0150.mediawiki) and [BIP 151](https://github.com/bitcoin/bips/blob/master/bip-0151.mediawiki) in a specific manner. In particular, Armory can run a headless server on one machine and have a client connect remotely. Such a connection may be configured to be encrypted. If encrypted, after the initial handshake, Armory will attempt to establish a connection, per the BIP 151 spec. After the connection has been established, BIP 150 may be used for authentication purposes. BIP 150 "whitelists" specific IP:Port combinations and performs a basic authentication handshake using pre-determined ECDSA keys. If the handshake succeeds, the connection may proceed, otherwise it will be terminated.

## Caveats
As of July 2018, BIP 150 and BIP 151 are **not** implemented in Bitcoin Core. Usage of BIP 150 and BIP 151 applies only between an Armory server and its Armory clients. The connections between Armory and Core nodes **will not use BIP 150 or BIP 151**.

## Implementation Specifics
In order to enable BIP 151, the `--bip151` flag may be used at the command line.

In order to enable BIP 150, the `--bip150` flag may be used at the command line. Note that this flag will also force usage of BIP 151 (i.e., the `--bip151` flag won't be required).

For BIP 150, pre-determined private and public ECDSA keys will be required. While the spec technically doesn't care which curve is used as long as private keys are 32 bytes long (i.e., 256-bit curves) and signatures can be validated, Armory will use secp256k1. In addition, the spec doesn't care if the public keys are compressed or uncompressed. There's no significant reason to support uncompressed keys. Therefore, Armory will only support compressed keys.

Armory uses the version of [libsecp256k1](https://github.com/bitcoin-core/secp256k1) that's found in [libbtc](https://github.com/libbtc/libbtc/tree/master/src/secp256k1). This means that Armory will generate only [low-S](https://bitcoin.stackexchange.com/a/38253) signatures for BIP 150. However, low-S and high-S signautres can be verified.

### BIP 150 files
The following files are used in BIP 150.

armory\_data\_directory/authorized-peers - A list of public keys authorized for peers responding to a BIP 150 connection request.
armory\_data\_directory/known-peers - A list of public keys and related metadata for peers requesting a BIP 150 connection.
armory\_data\_directory/identity-key-ipv4 - The private key that will be used by Armory over IPv4 connections.
armory\_data\_directory/identity-key-ipv6 - The private key that will be used by Armory over IPv6 connections.

Per the BIP 150 spec, ECDSA public keys must be stored in two separate databases. To keep things simple, Armory will simply read two separate text files with the appropriate keys.

As of v0.97, Armory offers no specific tools to add entries to the database files. All values must be added manually via a text editor. Tools may be added in the future to simplify the process. As stated in BIP 150, keys should be supplied via alternative communication channels than the one that will connect the Armory server and client.

#### known-peers
The `known-peers` files will use a format similar to the OpenSSH ["known\_hosts"](https://en.wikibooks.org/wiki/OpenSSH/Client_Configuration_Files#~/.ssh/known_hosts) format. In particular, Armory will use the following format, with an example included directly below the template.

```
hostname,ip:port comp-secp256k1 compressed-public-key-value
dummy,1.2.3.4:8333 comp-secp256k1 02fc9702847840aaf195de8442ebecedf5b095cdbb9bc716bda9110971b28a49e0
```

The following rules apply to the `known-peers` template.

- A hostname value is mandatory but, for now, the value will be ignored; Armory doesn't support DNS resolution as of v0.97.
- The IP:Port value doesn't support brackets, unlike OpenSSH. Port values are mandatory.
- "comp-secp256k1" merely indicates that the following key value will be a compressed secp256k1 public key. As of v0.97, no other key types are supported.
- Keys *must* be written as hex strings.

#### authorized-peers
The `authorized-peers` file will use a stripped-down version of the `known-peers` file format. The template and an example are included below.

```
comp-secp256k1 compressed-public-key-value
comp-secp256k1 02fc9702847840aaf195de8442ebecedf5b095cdbb9bc716bda9110971b28a49e0
```

The following rules apply to the `authorized-peers` template.

- "comp-secp256k1" merely indicates that the following key value will be a compressed secp256k1 public key. As of v0.97, no other key types are supported.
- Keys *must* be written as hex strings.

## Copyright
(c) 2018 goatpig