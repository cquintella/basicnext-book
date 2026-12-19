# Appendix K: BNCrypto

[← Previous: Appendix J: BNSqlite](appendix_j_bnsqlite.md) · [Contents](toc.md)

Cryptography gives a program three guarantees about data it does not control: that no one else can read it (confidentiality), that no one changed it (integrity), and that it came from whom it claims (authenticity). Each guarantee rests on a primitive — a hash function, a cipher, a message authentication code, a signature scheme — and on a secret the attacker does not have, the key. Most cryptographic failures in practice are not broken algorithms but misused ones: a key printed into a log, a nonce used twice, an error ignored. `BNCrypto` is designed so that the safe use is the short one and the dangerous one has to be written out.

`BNCrypto` is an external provider-backed module. It is not part of the Basic Next core and every consumer must import it explicitly:

```basic
IMPORT BNCrypto AS Crypto
```

The normative contract is [`language/0.7/bncrypto.md`](https://github.com/cquintella/bnstd/blob/65788d37594c15264e1c07fd48f88b0a341b5709/language/0.7/bncrypto.md). The repository also ships `examples/bncrypto_tour.bn`, which calls every function of the module and checks each result against the published test vectors; it is a good place to copy working code from.

## Two layers: what you need, and how to tune it

The module offers each operation twice. The first layer is a function with safe defaults and no choices to get wrong: `NewSecretKey()`, `Encrypt(key, data)`, `HashPassword(password)`, `NewKeyPair()`. The second layer is the same operation with an options `STRUCT`, named with a `With` suffix: `HashWith(data, opts)`, `MacWith(key, data, opts)`, `NewKeyPairWith(opts)`. You declare the options record, change only the fields you need, and pass it:

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    LET opts AS Crypto.HashOptions
    opts.alg = Crypto.Alg.SHA3_256
    LET digest AS Crypto.Bytes OR Error = Crypto.HashWith(Crypto.FromText("abc"), opts)
    IF digest IS Crypto.Bytes THEN
        PRINT digest.ToHex()
    END IF
END FUNCTION
```

```
3a985da74fe225b2045c172d6bd390bd855f086e3e9d525b46bfe24511431532
```

The algorithm selectors live in the class `Crypto.Alg` (`Alg.SHA256`, `Alg.BLAKE3`, `Alg.HMAC_SHA512`, `Alg.ED25519`, …). Every operation that can fail returns `T OR Error`, and the `Error.Code` is one of the nine codes listed at the end of this appendix.

## Digests

A cryptographic hash function maps input of any length to a short, fixed-length value, the digest, so that no one can find two inputs with the same digest or an input for a given digest. Digests identify content: two files with the same SHA-256 are, for every practical purpose, the same file.

`SHA256` and `SHA512` hash the UTF-8 bytes of a `STRING` and return lowercase hexadecimal — 64 characters and 128 characters respectively. The width is fixed and does not depend on the input:

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    PRINT Crypto.SHA256("abc")
END FUNCTION
```

```
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
```

That value is the test vector of FIPS 180-4, the standard that defines SHA-256. `Hash(bytes)` computes the same function over a `Bytes` buffer, `HashText(text)` returns the same hexadecimal for a `STRING`, and `HashWith` selects another algorithm: SHA-384, SHA-512, SHA-512/256, SHA3-256, SHA3-512, BLAKE2b or BLAKE3. `Alg.MD5` and `Alg.SHA1` exist as names but are refused with `LEGACY_DISABLED`: both have practical collision attacks, and this version does not offer them at all.

Digests are pure. They need no `HOST` capability, touch no file and no socket, and the same argument always produces the same result.

### Hashing data that arrives in pieces

When the data is too large to hold at once, or arrives in parts, a `Hasher` accumulates it. The digest of the parts is the digest of their concatenation:

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    LET hasher AS Crypto.Hasher OR Error = Crypto.Hasher.New(Crypto.Alg.SHA256)
    IF hasher IS Crypto.Hasher THEN
        hasher.Update(Crypto.FromText("a"))
        hasher.Update(Crypto.FromText("bc"))
        PRINT hasher.Finish().ToHex()
    END IF
END FUNCTION
```

```
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
```

`HashFile(path)` does the same for a file: it reads it in fixed-size chunks through the filesystem policy, so a program under `--sandbox` cannot hash a file outside its read roots.

### Checksums are not digests

`Crypto.Checksum` offers CRC-32, CRC-32C, Adler-32 and xxHash64. They detect accidental corruption — a flipped bit on a disk or a network — and they are fast, but anyone can construct another input with the same checksum. Use them to check that a download arrived intact, never to check that it was not tampered with.

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    PRINT Crypto.Checksum.Crc32(Crypto.FromText("123456789"))
END FUNCTION
```

```
3421780262
```

`3421780262` is `0xCBF43926`, the reference check value of CRC-32. `Checksum.VerifyFileChecksum(path, "sha256:<hex>")` checks a file against a tagged value, and accepts `sha256`, `crc32`, `crc32c` and `adler32`.

## Why the digest is a `STRING` but a key is not

A digest is meant to be shown: printed, compared, written to a log. A key is the opposite — showing it is the bug. `BNCrypto` encodes that difference in the types rather than in a comment.

`Crypto.Bytes` is an **opaque** buffer. There is no implicit conversion from `Bytes` to `STRING`, so byte data cannot be printed, concatenated, or logged by accident. When you genuinely want to see the bytes, you ask for it:

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    LET secret AS Crypto.Bytes = Crypto.FromText("abc")
    PRINT secret.Length()
    PRINT secret.ToHex()
    RELEASE secret
END FUNCTION
```

```
3
616263
```

`Bytes` is a resource, like a file or a socket: it is owned, and `RELEASE` ends that ownership. `Zeroize()` overwrites the buffer with zeros at once, for the moment you are done with a secret but the binding is still in scope.

## Text encodings

Binary data often has to travel through channels that carry only text: a JSON field, an HTTP header, a configuration file. Hexadecimal writes each byte as two digits; Base64 (RFC 4648) writes three bytes as four characters and is a third longer than the data; Base64url is the same alphabet with `-` and `_` instead of `+` and `/`, safe in URLs and file names; PEM wraps Base64 between `-----BEGIN …-----` and `-----END …-----` lines, the format of keys and certificates.

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    LET data AS Crypto.Bytes = Crypto.FromText("hello")
    PRINT data.ToBase64()
    PRINT data.ToBase64Url()
    LET back AS Crypto.Bytes OR Error = Crypto.FromBase64("aGVsbG8=")
    IF back IS Crypto.Bytes THEN
        PRINT back.ToHex()
    END IF
END FUNCTION
```

```
aGVsbG8=
aGVsbG8
68656c6c6f
```

Base64url leaves out the padding `=`, as RFC 4648 permits for that alphabet. `Concat` joins two buffers and `Slice(data, start, length)` takes a window of one.

### Reading malformed input

Every decoder returns `Bytes OR Error` rather than guessing. An odd-length hexadecimal string is not a byte sequence; a Base64 text of length one cannot hold a byte; `QR==` has bits after the last byte that a correct encoder never writes. Each is rejected instead of being silently truncated or repaired:

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    LET odd AS Crypto.Bytes OR Error = Crypto.FromHex("abc")
    LET bits AS Crypto.Bytes OR Error = Crypto.FromBase64("QR==")
    LET pem AS Crypto.Bytes OR Error = Crypto.FromPem("not a pem")
    PRINT odd IS Error, bits IS Error
    IF pem IS Error THEN
        PRINT pem.Code, pem.Message
    END IF
END FUNCTION
```

```
TRUE TRUE
6 cannot decode the PEM text
```

The message names the rule that was broken, never the input: the text you tried to decode may be a secret, and an error message ends up in logs.

## Random values

Keys, nonces, tokens and salts must be unpredictable, so they come from the operating system's cryptographically secure generator, never from `HOST.Random`, which is a statistical generator whose output can be predicted. `RandomBytes(n)` returns `n` bytes; `RandomInt(min, max)` an integer in that closed range; `RandomToken(nBytes)` a Base64url token; `RandomUuidV4()` and `UuidV7()` identifiers in the RFC 9562 layout; `RandomPassword(opts)` a password from the character classes the options enable.

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    LET token AS STRING OR Error = Crypto.RandomToken(16)
    IF token IS STRING THEN
        PRINT LEN(token)
    END IF
    PRINT LEN(Crypto.RandomUuidV4())
    LET bad AS INTEGER OR Error = Crypto.RandomInt(6, 1)
    IF bad IS Error THEN
        PRINT bad.Code
    END IF
END FUNCTION
```

```
22
36
1
```

Every function that draws randomness returns `T OR Error`, because the system source can fail; the failure is reported (`UNAVAILABLE`), never replaced with weaker randomness.

## Secret keys and envelope encryption

Symmetric encryption uses one key both to encrypt and to decrypt. Modern encryption is always *authenticated*: the ciphertext carries a tag that proves it was not changed, and decryption checks the tag before returning anything. It also needs a nonce — a value that must never repeat under the same key — and getting the nonce right is the hardest part of using a cipher directly.

An envelope removes that part. `Crypto.SecretKey` is a 256-bit key that never shows its bytes, and `Encrypt(key, plaintext)` produces a self-contained envelope: a header, a fresh random nonce, the ciphertext and the tag, sealed with XChaCha20-Poly1305. `Decrypt` reads the nonce back from the envelope, so the program never handles one:

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    LET key AS Crypto.SecretKey = Crypto.NewSecretKey()
    PRINT key.Bits(), key.Purpose()
    LET token AS STRING OR Error = Crypto.EncryptText(key, "meet at noon")
    IF token IS STRING THEN
        LET note AS STRING OR Error = Crypto.DecryptText(key, token)
        IF note IS STRING THEN
            PRINT note
        END IF
    END IF
    LET once AS Crypto.Bytes OR Error = Crypto.Encrypt(key, Crypto.FromText("x"))
    LET twice AS Crypto.Bytes OR Error = Crypto.Encrypt(key, Crypto.FromText("x"))
    IF once IS Crypto.Bytes AND twice IS Crypto.Bytes THEN
        PRINT Crypto.ConstantTimeEquals(once, twice)
    END IF
END FUNCTION
```

```
256 AEAD
meet at noon
FALSE
```

The same plaintext encrypted twice gives two different envelopes, because each carries a new nonce; an observer cannot even tell that the two messages are equal. `EncryptText` returns the envelope as Base64url text for storage in a database or a file, and `EncryptFile(key, inPath, outPath)` streams a file of any size into an envelope written with owner-only permissions.

A key that must be stored is first wrapped — encrypted with another key, the key-encryption key — with `WrapKey(kek, key)`, and restored with `UnwrapKey`. `ExportSecret("RAW")` exists for interoperability with other systems, and its name is meant to make you stop and think.

## Message authentication

A message authentication code (MAC) is a short tag computed from a message and a secret key; whoever knows the key can recompute it, and no one else can produce a valid one. A MAC gives integrity and authenticity between parties that share a key, without confidentiality. `Mac(key, data)` is HMAC-SHA256 (RFC 2104 with FIPS 180-4), `VerifyMac` checks a tag in constant time, and `MacStream` accumulates data in pieces:

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    LET key AS Crypto.SecretKey = Crypto.NewSecretKey()
    LET tag AS Crypto.Bytes OR Error = Crypto.Mac(key, Crypto.FromText("transfer 100"))
    IF tag IS Crypto.Bytes THEN
        PRINT tag.Length()
        PRINT Crypto.VerifyMac(key, Crypto.FromText("transfer 100"), tag)
        PRINT Crypto.VerifyMac(key, Crypto.FromText("transfer 900"), tag)
    END IF
END FUNCTION
```

```
32
TRUE
FALSE
```

Compare tags only with `VerifyMac` or `ConstantTimeEquals`. An ordinary comparison stops at the first different byte, and the time it takes tells an attacker how many bytes of a forged tag were right.

## Passwords and key derivation

A password is not a key: people choose it, so it has little entropy and an attacker can try billions of guesses per second against a fast hash. A password hash is deliberately slow and memory-hungry, so each guess costs the attacker as much as it costs you once. `HashPassword` uses Argon2id (RFC 9106) with the OWASP minimum parameters and returns a PHC string that records the algorithm, the parameters and a random salt; `VerifyPassword` reads them back from that string:

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    LET stored AS STRING = Crypto.HashPassword("correct horse")
    PRINT Crypto.VerifyPassword("correct horse", stored)
    PRINT Crypto.VerifyPassword("Correct horse", stored)
END FUNCTION
```

```
TRUE
FALSE
```

Store the PHC string, never the password. `HashPasswordWith(password, opts)` accepts custom `PasswordOptions` (`memoryKiB`, `iterations`, `parallelism`). `NeedsRehash(phc, opts)` tests whether a stored hash is weaker than the current options, allowing transparent upgrades.

`DeriveKey(password, salt)` derives a 32-byte `SecretKey` using Argon2id. `DeriveSubkey(master, context)` derives a domain-separated 32-byte subkey from a master secret using HKDF-SHA256. `Hkdf(ikm, salt, info, length)` (RFC 5869) derives independent keys from one high-entropy secret by varying `info`.

## Key pairs and signatures

Public-key cryptography splits a key in two. The private key signs and must stay secret; the public key verifies and can be published. A signature proves that the holder of one particular private key produced the message, and anyone with the public key can check it without being able to forge it — the difference from a MAC, where everyone who can check can also forge.

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    LET pair AS Crypto.KeyPair OR Error = Crypto.NewKeyPair()
    IF pair IS Error THEN
        RETURN
    END IF
    LET message AS Crypto.Bytes = Crypto.FromText("release 1.0")
    LET signature AS Crypto.Bytes OR Error = Crypto.Sign(pair.PrivateKey, message)
    IF signature IS Crypto.Bytes THEN
        PRINT signature.Length()
        PRINT Crypto.Verify(pair.PublicKey, message, signature)
        PRINT Crypto.Verify(pair.PublicKey, Crypto.FromText("release 1.1"), signature)
    END IF
END FUNCTION
```

```
64
TRUE
FALSE
```

`NewKeyPair()` makes an Ed25519 pair (RFC 8032); `NewKeyPairFor(Crypto.Alg.ECDSA_P256)` makes a P-256 pair for systems that require a NIST curve, and `Alg.X25519` makes a key-agreement pair, which cannot sign (`WRONG_KEY_TYPE`). `SignFile` and `VerifyFile` sign the bytes of a file. `Verify` returns `FALSE` rather than an error: an invalid signature is an answer, not a malfunction.

### Storing a private key

A private key leaves the program as PKCS#8 PEM, the format OpenSSL and most tools read. `ExportPem(format, password)` encrypts it with a key derived from the password (PBES2 with scrypt, RFC 8018); `ExportPemUnencrypted` exists, and its name says what it does. `LoadPrivateKey(pem, password)` reads either kind back:

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    LET pair AS Crypto.KeyPair OR Error = Crypto.NewKeyPair()
    IF pair IS Error THEN
        RETURN
    END IF
    LET pem AS STRING OR Error = pair.PrivateKey.ExportPem(Crypto.PemFormat.PKCS8, "pass phrase")
    IF pem IS STRING THEN
        LET same AS Crypto.PrivateKey OR Error = Crypto.LoadPrivateKey(pem, "pass phrase")
        IF same IS Crypto.PrivateKey THEN
            PRINT same.Id() = pair.PrivateKey.Id()
        END IF
        LET wrong AS Crypto.PrivateKey OR Error = Crypto.LoadPrivateKey(pem, "guess")
        IF wrong IS Error THEN
            PRINT wrong.Code
        END IF
    END IF
END FUNCTION
```

```
TRUE
9
```

Code `9` is `WRONG_PASSWORD`, and the password never appears in the error. A PEM file is input from outside the program, so `LoadPrivateKey` checks the cost of its key derivation before running it: a file that asks for gigabytes of memory or billions of iterations is refused with `PARSE_ERROR` instead of exhausting the machine. `Id()` is the SHA-256 of the encoded public key (its SPKI form), the same for both halves of a pair; `Fingerprint(hashAlg)` returns an OpenSSH-style fingerprint `<ALG>:<base64-digest>` (for instance `SHA256:...`); `PublicKey.ExportPem()` and `LoadPublicKey` move the public half.

`Zeroize()` on a private key overwrites the secret at once. The key can no longer sign, but its public half, its `Id()` and its `Algorithm()` still answer, because none of them is secret.

## Per-call policy

Some environments allow only approved algorithms. The options records `HashOptions`, `MacOptions` and `KeyPairOptions` carry a `policy` field; with `policy.fipsOnly = TRUE`, the call refuses an algorithm that is not approved by FIPS (BLAKE2b, BLAKE3, keyed BLAKE3, X25519) with `UNSUPPORTED_ALGORITHM`:

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    LET opts AS Crypto.HashOptions
    opts.alg = Crypto.Alg.BLAKE3
    opts.policy.fipsOnly = TRUE
    LET refused AS Crypto.Bytes OR Error = Crypto.HashWith(Crypto.FromText("x"), opts)
    IF refused IS Error THEN
        PRINT refused.Code
    END IF
    LET plain AS Crypto.HashOptions
    plain.alg = Crypto.Alg.BLAKE3
    LET accepted AS Crypto.Bytes OR Error = Crypto.HashWith(Crypto.FromText("x"), plain)
    PRINT accepted IS Crypto.Bytes
END FUNCTION
```

```
4
TRUE
```

The policy belongs to the one call that received it: there is no process-wide switch, and the next call with default options is unaffected. `fipsOnly` is a filter on algorithms, not FIPS 140-3 validation — that is a property of a certified binary module, which this runtime is not. `allowLegacy` is reserved: no legacy algorithm is available in this version.

## The raw layer: `Key`, explicit nonces and raw signatures

Below the two layers sits the raw API, for protocols that fix the algorithm, the nonce and the key format themselves. A raw key is a `Crypto.Key`, which has no `ToHex`: once bytes become a key, the program cannot read them back. `GenerateKey` draws one from the system generator at the length the algorithm needs, and `ImportKey` checks that length for a key that already exists:

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    LET key AS Crypto.Key OR Error = Crypto.GenerateKey(Crypto.Alg.AES_256_GCM)
    IF key IS Error THEN
        RETURN
    END IF
    PRINT key.Length(), key.Algorithm()
    LET short AS Crypto.Key OR Error = Crypto.ImportKey(Crypto.FromText("short"), Crypto.Alg.AES_256_GCM)
    IF short IS Error THEN
        PRINT short.Code
    END IF
END FUNCTION
```

```
32 20
1
```

A key carries the `Alg` code of its algorithm: `Alg.AES_256_GCM` is `20` and its keys are 32 bytes; a key of another length is `INVALID_ARGUMENT`, not a padded guess.

### Encrypting with an explicit nonce

`SealAesGcm` and `SealChaCha20` (NIST SP 800-38D and RFC 8439) take the key, a nonce, the plaintext and additional authenticated data, and return the ciphertext with the tag appended; `OpenAesGcm` and `OpenChaCha20` verify the tag before returning anything.

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    LET material AS Crypto.Bytes = Crypto.FromText("0123456789abcdef0123456789abcdef")
    LET key AS Crypto.Key OR Error = Crypto.ImportKey(material, Crypto.Alg.AES_256_GCM)
    RELEASE material
    IF key IS Error THEN
        PRINT "wrong key length"
        RETURN
    END IF
    LET nonce AS Crypto.Bytes = Crypto.FromText("0123456789ab")
    LET aad AS Crypto.Bytes = Crypto.FromText("hdr")
    LET sealed AS Crypto.Bytes OR Error = Crypto.SealAesGcm(key, nonce, Crypto.FromText("abc"), aad)
    IF sealed IS Error THEN
        PRINT "seal failed"
        RETURN
    END IF
    PRINT sealed.ToHex()
    LET opened AS Crypto.Bytes OR Error = Crypto.OpenAesGcm(key, nonce, sealed, aad)
    IF opened IS Crypto.Bytes THEN
        PRINT opened.ToHex()
    END IF
    LET forged AS Crypto.Bytes OR Error = Crypto.OpenAesGcm(key, nonce, sealed, Crypto.FromText("other"))
    IF forged IS Error THEN
        PRINT forged.Code
    END IF
END FUNCTION
```

```
f8cb8441c9b57bd8fd62663940f843f4e3cf1f
616263
2
```

The ciphertext is the three bytes of `abc` followed by a 16-byte tag. The `aad` — additional authenticated data — is covered by the tag but is *not* encrypted: it is for the parts of a message that must travel in the clear yet must not be swapped, such as a header or a record id. Open with a different `aad`, change one byte of the ciphertext, or use another key, and `Open` returns an `Error` with code `2` (`AUTHENTICATION_FAILED`) — not a shorter plaintext, not garbage, nothing.

Never use the same nonce twice with the same key. With AES-GCM in particular, a repeated nonce can expose the authentication key itself, and `BNCrypto` cannot check this for you, because it never sees your other messages. The fixed nonce above is there so that the output can be printed and compared; a real program draws a fresh one for every message with `GenerateNonce`, or uses the envelope API, which does it for you.

### Raw signatures

`Ed25519Sign`, `Ed25519Verify`, `EcdsaP256Sign` and `EcdsaP256Verify` work on a seed `Key` and on public keys as plain `Bytes`, for protocols that exchange raw keys. Both schemes sign deterministically, so the RFC 8032 test vectors can be checked byte for byte, as the tour in `examples/` does.

## Preparing for a quantum adversary

`MlKem` and `MlDsa` are the NIST post-quantum standards: FIPS 203 for key encapsulation and FIPS 204 for signatures. They exist because an adversary can record encrypted traffic today and decrypt it years from now, once a large enough quantum computer exists. Anything whose confidentiality must outlive that horizon should be protected with them now.

BN has no tuple, so the members that produce two values hand back one buffer with the parts concatenated, and `Slice` splits it. The private half becomes a `Key` again through `ImportKey`:

```basic
IMPORT BNCrypto AS Crypto

FUNCTION Start() AS VOID
    LET seed AS Crypto.Key OR Error = Crypto.GenerateKey(Crypto.Alg.ML_KEM_768)
    IF seed IS Error THEN
        RETURN
    END IF
    LET pair AS Crypto.Bytes OR Error = Crypto.MlKemKeypair(seed)   // publicKey || privateKey
    IF pair IS Error THEN
        RETURN
    END IF
    LET publicKey AS Crypto.Bytes OR Error = Crypto.Slice(pair, 0, 1184)
    LET privatePart AS Crypto.Bytes OR Error = Crypto.Slice(pair, 1184, 64)
    IF publicKey IS Error OR privatePart IS Error THEN
        RETURN
    END IF
    LET privateKey AS Crypto.Key OR Error = Crypto.ImportKey(privatePart, Crypto.Alg.ML_KEM_768)
    LET sent AS Crypto.Bytes OR Error = Crypto.MlKemEncapsulate(publicKey)    // ciphertext || sharedSecret
    IF privateKey IS Error OR sent IS Error THEN
        RETURN
    END IF
    LET ciphertext AS Crypto.Bytes OR Error = Crypto.Slice(sent, 0, 1088)
    LET shared AS Crypto.Bytes OR Error = Crypto.Slice(sent, 1088, 32)
    IF ciphertext IS Error OR shared IS Error THEN
        RETURN
    END IF
    LET received AS Crypto.Bytes OR Error = Crypto.MlKemDecapsulate(privateKey, ciphertext)
    IF received IS Crypto.Bytes THEN
        PRINT received.ToHex() = shared.ToHex()
    END IF
END FUNCTION
```

```
TRUE
```

The sizes are fixed by the standard, so the split is unambiguous. `Slice` refuses a window that runs past the end rather than returning a short buffer that might be mistaken for a key. `MlKemEncapsulate` uses fresh randomness every call, and there is deliberately no deterministic variant: reusing encapsulation randomness even once is a catastrophic failure, so the language does not offer the rope.

## One implementation, two backends

The cryptography does not live in the interpreter. It lives in one Rust library behind the C ABI, which compiled binaries link against and which the interpreter's provider calls. `bni` and `bnc` therefore run the *same* code, and the test suite asserts that a compiled program prints byte for byte what the interpreted one prints, on macOS, Linux and Windows. Handles (`Bytes`, `Key`, `SecretKey`, `PrivateKey`, `Hasher`, …) travel as indices into runtime tables, and `RELEASE` ends them on both backends.

## Error codes

Every `Error` from `BNCrypto` carries one of these codes in `Error.Code`, and the module exports each as a constant:

| Constant | Code | Meaning |
| --- | ---: | --- |
| `INVALID_ARGUMENT` | 1 | A parameter out of its range: a wrong key length, a negative size, a zeroized key |
| `AUTHENTICATION_FAILED` | 2 | A tag that does not verify: tampered ciphertext, other key, other AAD |
| `UNAVAILABLE` | 3 | The system random source failed |
| `UNSUPPORTED_ALGORITHM` | 4 | An algorithm id this operation does not accept, or one the policy refuses |
| `LEGACY_DISABLED` | 5 | A legacy algorithm (MD5, SHA-1) |
| `PARSE_ERROR` | 6 | Malformed PEM, DER or PHC input, or a key-derivation cost above the limits |
| `WRONG_KEY_TYPE` | 7 | A key of the wrong kind, such as signing with an X25519 key |
| `IO_ERROR` | 8 | A file that cannot be read or written while streaming |
| `WRONG_PASSWORD` | 9 | A password that does not decrypt a private key |

## Common mistakes

Reusing a nonce with the raw ciphers is the most damaging mistake and the one the module cannot detect; prefer the envelope API, which draws a new nonce for every message. Comparing a MAC tag or a password hash with `=` leaks timing; use `VerifyMac`, `VerifyPassword` or `ConstantTimeEquals`. Treating `Verify` returning `FALSE` as an exceptional case hides forged messages behind error handling; it is the normal answer to a bad signature. Using a checksum where integrity against an attacker is needed gives no protection at all. And `HOST.Random` is never a source for keys, nonces, salts or tokens.

## What is not here yet

`BNCrypto` covers digests, checksums, encodings, system randomness, symmetric keys and envelopes, raw authenticated encryption, MACs, password hashing and key derivation, Ed25519, ECDSA P-256, X25519 key pairs, PKCS#8 and SPKI PEM, ML-KEM-768 and ML-DSA-65. Certificates, certificate chains and certificate signing requests come in a later version. What it does not do is decide policy for you: it has no opinion about where keys live, how long they last, or who may use them. Key storage, rotation and access control are the program's job.

The post-quantum pair is checked against the NIST known-answer vectors for key generation, and ML-KEM's implicit rejection against the value FIPS 203 defines: a modified ciphertext gives `SHAKE256(z || c)` truncated to 32 bytes, not an error. Signing is checked by round trip and by the NIST vector of a modified message, because the NIST signing vectors use a context string and `MlDsaSign` signs with the empty one.

## References

Bernstein, D. J., Duif, N., Lange, T., Schwabe, P., & Yang, B.-Y. (2012). High-speed high-security signatures. *Journal of Cryptographic Engineering*, 2(2), 77–89.

Biryukov, A., Dinu, D., Khovratovich, D., & Josefsson, S. (2021). *Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications* (RFC 9106). IETF.

Josefsson, S. (2006). *The Base16, Base32, and Base64 Data Encodings* (RFC 4648). IETF.

Josefsson, S., & Liusvaara, I. (2017). *Edwards-Curve Digital Signature Algorithm (EdDSA)* (RFC 8032). IETF.

Krawczyk, H., & Eronen, P. (2010). *HMAC-based Extract-and-Expand Key Derivation Function (HKDF)* (RFC 5869). IETF.

Moriarty, K., Kaliski, B., & Rusch, A. (2017). *PKCS #5: Password-Based Cryptography Specification Version 2.1* (RFC 8018). IETF.

National Institute of Standards and Technology. (2007). *Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC* (SP 800-38D).

National Institute of Standards and Technology. (2015). *Secure Hash Standard* (FIPS 180-4) and *SHA-3 Standard* (FIPS 202).

National Institute of Standards and Technology. (2024). *Module-Lattice-Based Key-Encapsulation Mechanism Standard* (FIPS 203) and *Module-Lattice-Based Digital Signature Standard* (FIPS 204).

Nir, Y., & Langley, A. (2018). *ChaCha20 and Poly1305 for IETF Protocols* (RFC 8439). IETF.

---

[Next: Appendix L: BNFfi — C Foreign Function Interface →](appendix_l_bnffi.md)
