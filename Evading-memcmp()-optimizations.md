## Block compares and strings which are not aligned

memcmp() compares strings in blocks (if the CPU has the instructions to do so). I assume that when the strings to compare are not aligned to the block size then memcmp() compares the non-aligned 'extra' bytes using a 'for loop that compares byte per byte'

If the previous assumption is true, then maybe we could force this non-alignment and brute-force the last bytes of the string we're trying to measure.

The problems with these idea are:

 * We would have to find a way to "prepend some innocuous padding" to the attacker controlled string. Innocuous in this scenario means that it will "match everything that is on the other string" (which sounds really strange). Eduardo Vela (@sirdarkcat) told me that there is a situation like this in ASN.1. Maybe the next trick (unicode) can be used to add this padding for regular strings?

 * If we add padding, then maybe memcmp() will find that the sizes of the two strings are NOT equal and comparison will return False there. 

## Unicode tricks to increase bytes to compare Python COMPARE

While at OWASP LATAM Tour Montevideo [Hector](https://twitter.com/cphoton) mentioned a really cool trick I could use to increase the time required for a string comparison to be processed:

https://websec.github.io/unicode-security-guide/character-transformations/#canonicalization

## Attack SQL Queries

A good idea by Timothy D. Morgan is to attack `SELECT * FROM credentials WHERE api_key = ?` where `?` is controlled by the attacker. Maybe those queries are slower than a simple memcmp!