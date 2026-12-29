# How Todo-Dodo encrypts sync files

End-to-end encryption is optional. Todo-Dodo does not offer it on devices in a French time zone. Your device makes a random 240-bit key. We never receive it.

**Sync file.** A file starts with a 48-byte header, which is not encrypted: the text `DODOYDB2`, the write time (8 bytes), a
key id (8 bytes), the time the key was made (8 bytes) and a random salt (16 bytes). Numbers are
big-endian. The content is the device id (1 length byte, then the id) and then the tasks,
compressed with gzip. The app cuts it into segments of 64 KiB and encrypts each one with
AES-256-GCM. The file key is HKDF-SHA-256 of your key, with the salt of the file and the label
`todo-dodo sync file v1`. In the file, each segment is the 4-byte length of what follows, then the
ciphertext and the 16-byte tag. The nonce is 4 zero bytes and the segment number, from 0, in 8 bytes. The
additional data is the header and one more byte: 1 for the last segment, 0 for the others. So a
changed, reordered or cut file does not open. The key id is HKDF-SHA-256 of your key
with an empty salt and the label `todo-dodo key id v1`.

**Ask another device.** The new device (B) gets the key from a device that has it (A), through
four small files in the sync folder:

1. B sends a one-time ECDH P-256 public key, a one-time ML-KEM-768 public key, and the SHA-256
   of a random 32-byte value nB.
2. A sends its own one-time ECDH public key, an ML-KEM-768 ciphertext and a random 32-byte value nA.
3. B sends nB. A checks it against the hash.
4. Both devices show a 6-digit code. After you confirm it on A, A sends the key.

T is the SHA-256 of these values, in this order: the label `todo-dodo handoff v1`, the request
id, B's ECDH public key, B's ML-KEM public key, the hash from step 1, A's ECDH public key and
the ML-KEM ciphertext. The code is the first 32 bits of SHA-256(T, nA, nB), modulo 1,000,000.
The key and the time it was made (8 bytes) travel under AES-256-GCM with a random 12-byte nonce
and T as additional data. That AES key is
HKDF-SHA-256 of the ECDH secret followed by the ML-KEM secret, with T as the salt and the label
`todo-dodo key handoff v1`.

**Standards:** AES (FIPS 197), GCM (SP 800-38D), SHA-256 (FIPS 180-4), HKDF (RFC 5869), ECDH
P-256 (SP 800-56A), ML-KEM-768 (FIPS 203).
