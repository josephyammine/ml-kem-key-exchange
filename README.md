# Post-Quantum Key Exchange Demo (Simplified ML-KEM / Kyber)

A C++ program that shows how lattice-based post-quantum cryptography works,
made for my CSC 316 (Computer Security) project at NDU on quantum computing
threats to cryptography.

## Why this matters
Today's encryption (RSA, elliptic curves) can be broken by a large quantum
computer using Shor's algorithm. NIST has standardized new algorithms that
quantum computers can't break efficiently. The main one is **ML-KEM (Kyber)**,
published as FIPS 203 in 2024. This demo is a simplified version of it.

## What the program does
1. **Alice** creates a key pair. Her secret key is small numbers, and her
   public key is `t = A·s + e`, which looks random because of the noise `e`.
2. **Bob** uses Alice's public key to send her a random 256-bit secret.
3. **Alice** uses her secret key to recover Bob's secret, and both now share the same key.
4. **Eve**, an eavesdropper, tries with a wrong key and gets about half the bits wrong (random guessing).
5. It prints the key sizes, showing that post-quantum keys are much larger
   than classical ones (about 1,152 bytes vs 32 bytes for X25519).

## How to run
You need a C++17 compiler (g++, clang, or Visual Studio).

    g++ -std=c++17 -O2 pqc_kyber_demo.cpp -o pqc_demo
    ./pqc_demo

You can also paste the code into an online compiler like onlinegdb.com.

## Example output
The secret values change every run because they are random.

    [1] Alice generates her key pair
      secret s[0] (small!)   = [2, 0, 0, -1, 2, -1, 0, 1, ...]
      public t[0] (looks random) = [2215, 2599, 1619, 613, 83, 1380, 263, 3104, ...]
      -> Alice sends her public key (A, t) to Bob.

    [2] Bob picks a random 256-bit secret and encapsulates it
      Bob's secret:   792a4ea0ca5426558f09ed29d93ac4a510b4e446f26a141501d58298446ee448
      -> Bob sends the ciphertext (u, v) to Alice.

    [3] Alice decapsulates with her secret key s
      Alice's secret: 792a4ea0ca5426558f09ed29d93ac4a510b4e446f26a141501d58298446ee448
      Largest leftover noise: 110  (must stay below q/4 = 832 to decode correctly)

      RESULT: SUCCESS - both sides share the same key!

    [4] Eve (eavesdropper) intercepts everything but guesses the key
      Eve's result:   1556c0d936095741c2ecfd4b626b95464d0c97b1bc4ef1435a084b4b8787ac8f
      Wrong bits: 137 / 256  (about 128 = pure guessing)

    [5] Sizes and speed (this simplified version)
      Public key t : 1152 bytes (+32-byte seed for A in real ML-KEM = 1184)
      Ciphertext   : 1536 bytes (real ML-KEM-768 compresses this to 1088)
      Compare: X25519 (classical) public key = 32 bytes

> ⚠️ Educational only, not secure for real use. Real software should use a vetted library such as liboqs or OpenSSL 3.5+.


## Author
Joseph Yammine – Computer Science student, Notre Dame University – Louaize (NDU), Lebanon
