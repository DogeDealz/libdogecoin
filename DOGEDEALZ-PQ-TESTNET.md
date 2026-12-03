# DogeDealz: post-quantum commitments on Dogecoin testnet

This branch records how DogeDealz built and measured a **Phase 1** test of the draft [Post-Quantum Signature Commitments](https://github.com/dogecoinfoundation/libdogecoin/blob/0.1.5-dev/doc/spec/bip-post-quantum-signature-commitments.mediawiki) BIP, using libdogecoin `0.1.5-dev` at `bf3f9df41263a67bf54e6ca6329fa74432c05067`.

Phase 1 publishes a 32-byte commitment (Falcon-512 or Dilithium2 / ML-DSA-44) in a tagged `OP_RETURN`. It is **not a consensus change**. It does **not** protect coins. Native Dogecoin still spends with secp256k1 ECDSA. Anyone who can break those signatures can still move unmigrated funds. Treat this as tooling and observability only.

## Sizes measured on 3 December 2026

Measured on a Debian 13 x86_64 host between 10:29 and 10:32 AM CST (America/Chicago). These are real sizes, not guesses.

| Component | Download | On disk |
|---|---:|---:|
| liboqs 0.15.0 source tarball | 57,000,994 B (54.36 MiB) | 144,486,594 B extracted |
| liboqs minimal build + install prefix | — | compile dir 3,881,716 B; prefix 1,421,573 B (`liboqs.a` 1,247,212 B) |
| libdogecoin `0.1.5-dev` clone | 39,094,597 B | 114,038,657 B after build |
| Apt build deps (38 packages) | 33.2 MB (apt) | 111,135,744 B installed |
| Dogecoin Core v1.14.9 Linux x86_64 (optional) | 35,518,706 B | 77,228,976 B extracted |
| Unpruned testnet + `txindex=1` | 24,915,712,616 B snapshot | 43,735,945,036 B (40.73 GiB) at height 68,064,104 (14 Nov 2026 snapshot) |

Tools and sources together peaked at about **520 MiB** including apt packages. A full testnet `dogecoind` with `txindex` is about **41+ GiB**, not the ~183 GB mainnet chain. Official Phase 1 scripts use `such`, `sendtx`, and `spvnode`, so Core is optional.

Build times on that 8-core host: liboqs 5.789 s, libdogecoin autogen+configure+make 19.191 s. A laptop will take longer.

## Build (pinned versions and hashes)

```bash
sudo apt-get update
sudo apt-get install -y autoconf automake libtool build-essential \
  libevent-dev cmake ninja-build pkg-config

# liboqs 0.15.0, Falcon-512 + ML-DSA-44 only (the version pinned by libdogecoin depends)
curl -L -o liboqs-0.15.0.tar.gz \
  https://github.com/open-quantum-safe/liboqs/archive/refs/tags/0.15.0.tar.gz
echo "3983f7cd1247f37fb76a040e6fd684894d44a84cecdcfbdb90559b3216684b5c  liboqs-0.15.0.tar.gz" | sha256sum -c
mkdir -p liboqs-src liboqs-compile liboqs-prefix
tar -xzf liboqs-0.15.0.tar.gz -C liboqs-src --strip-components=1
cmake -S liboqs-src -B liboqs-compile -GNinja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX="$PWD/liboqs-prefix" \
  -DOQS_BUILD_ONLY_LIB=ON -DOQS_USE_OPENSSL=OFF -DBUILD_SHARED_LIBS=OFF \
  -DOQS_MINIMAL_BUILD="SIG_falcon_512;SIG_ml_dsa_44"
cmake --build liboqs-compile -j"$(nproc)"
cmake --install liboqs-compile

# this tree, at the commit the measurements used
git checkout bf3f9df41263a67bf54e6ca6329fa74432c05067
export PKG_CONFIG_PATH="$PWD/../liboqs-prefix/lib/pkgconfig"
export CFLAGS="-I$PWD/../liboqs-prefix/include"
export LDFLAGS="-L$PWD/../liboqs-prefix/lib"
./autogen.sh
./configure --enable-liboqs --enable-static --disable-shared
make -j"$(nproc)"
```

On macOS, install the same toolchain with Homebrew (`autoconf automake libtool libevent cmake ninja pkg-config`) and use the same liboqs and configure flags. Homebrew package sizes were not measured.

Optional Core Linux tarball SHA-256: `4f227117b411a7c98622c970986e27bcfc3f547a72bef65e7d9e82989175d4f8`.

## Offline check (no network, no funds)

```bash
./such -c falcon_keygen
```

That should print a Falcon-512 keypair. You can also sign, verify, and build a 32-byte commitment with `falcon_sign`, `falcon_verify`, and `falcon_commit`. None of those steps touches the network.

## Testnet notes

- Dogecoin Core 1.14.9 **rejects** `prune=550`. The minimum is **2200 MiB**. That is a block-file target; chainstate is extra and was not measured.
- An unpruned testnet node with `txindex=1` was **40.73 GiB** at height 68,064,104 (DogeOS snapshot `20261114024603`). Plan on about **41+ GiB** today; later growth was estimated only.
- A header-only `spvnode` database is **estimated** at about **5.08 GiB** (68,132,934 headers × 80 bytes, plus unmeasured DB overhead). Headers were not synced in the measurement run.
- `contrib/testnet_falcon_test.sh` **broadcasts** a transaction if you run it. It needs testnet DOGE from a faucet. Do not point it at mainnet or at a wallet you care about.

## Key custody

Falcon and Dilithium secret keys are as sensitive as any other coin key. Do not paste them into chat, tickets, or this repository. Prefer `--sk-file` over passing a secret on the command line (`-p` is visible in process lists). Generate keys on the machine that will use them, and keep testnet keys separate from mainnet. Phase 1 commitments do not replace ECDSA, so a leaked secp256k1 key still spends the coins.

This file is DogeDealz working notes. It is not a consensus proposal and is not directed at upstream.
