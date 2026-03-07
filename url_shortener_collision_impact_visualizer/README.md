# URL Shortener — Collision Impact Visualizer

An interactive, single-file visualization that answers one question every system designer should ask:

> **"How many URLs in my shortener will silently point to the wrong destination?"**

Built for engineers and business leaders alike. No frameworks, no build step — open the HTML file in any browser.

---

## How to Use

1. **Download** `url-collision-visualizer.html`
2. **Open it** in any modern browser (Chrome, Firefox, Safari, Edge)
3. **Interact:**
   - Click the dots on the **left slider** to change the number of stored URLs (1 Million → 1 Trillion)
   - **Hover over the curve** to see exact collision numbers at each key length
4. The **alert banner** at the top always shows your current scenario in plain English
5. The **right panel** explains the impact and severity based on the collision rate

No internet connection required after the page loads (fonts load from Google Fonts on first open).

---

## What the Chart Shows

The X-axis is the **number of characters in the short URL** (key length `L`): `2, 4, 8, 16, 32, 64`.

The Y-axis is the **expected number of broken URLs** (collisions), on a log scale so the full range from near-zero to trillions is visible.

The **yellow dashed line** marks `E = 1` — the point where you expect at least one broken link in your system. Cross this line and collisions are no longer theoretical.

---

## The Core Problem: What is a Hash Collision?

A URL shortener works by mapping a long URL to a short key:

```
https://www.example.com/very/long/path  →  bit.ly/aB3kR9
```

To generate that key, the system hashes the input URL and takes a slice of the output. If two different long URLs produce the same short key, that's a **collision** — one URL silently overwrites or redirects to the other.

---

## Hashing: The Basics

A **hash function** takes any input and produces a fixed-length output (the hash). The same input always produces the same output, but the output looks random.

### Common Hash Functions

| Hash Function | Output Size | Speed | Use Case |
|---|---|---|---|
| **MurmurHash3** | 32 or 128 bits | Very fast | URL shorteners, hash tables, non-cryptographic |
| **MD5** | 128 bits | Fast | Legacy checksums (broken for security) |
| **SHA-1** | 160 bits | Moderate | Legacy (deprecated for security) |
| **SHA-256** | 256 bits | Slower | Cryptographic signatures, passwords |
| **FNV-1a** | 32 or 64 bits | Very fast | Embedded systems, simple hash maps |

**For URL shorteners, MurmurHash3 is the standard choice.** It is extremely fast, produces well-distributed outputs, and its non-cryptographic nature is fine — you don't need security, you need speed and low collision rates.

### Hash Bits vs Hash Output

- **Hash bits** = the total number of bits in the hash output (e.g., MurmurHash3-32 produces 32 bits)
- **Hash output** = the actual hex/binary string (e.g., `a3f1b290`)
- For a URL shortener, you take the hash output and **encode a slice of it** into your chosen alphabet (Base62, Base64, etc.)

The number of characters in your short URL determines how many bits of that hash you're actually using.

---

## The Keyspace: How Many Possible Keys Exist?

The keyspace `M` is the total number of unique short URLs your system can generate.

This visualizer uses **Base64** encoding — 64 possible characters per position (A–Z, a–z, 0–9, `+`, `/`).

```
M = 64^L
```

Where `L` is the number of characters in the short URL.

| L (chars) | Keyspace M | As a power of 2 | Approx |
|---|---|---|---|
| 2 | 64² | 2¹² | 4,096 |
| 4 | 64⁴ | 2²⁴ | 16.7 million |
| 6 | 64⁶ | 2³⁶ | 68.7 billion |
| 8 | 64⁸ | 2⁴⁸ | 281 trillion |
| 16 | 64¹⁶ | 2⁹⁶ | 7.9 × 10²⁸ |

Note: 64 = 2⁶, so `64^L = 2^(6L)`. This means each extra character adds exactly **6 bits** of keyspace — and multiplies the total combinations by **64×**.

**Base62 vs Base64:** Base62 (A–Z, a–z, 0–9) is common in practice because it avoids URL-unsafe characters (`+` and `/`). The math is nearly identical — `M = 62^L`.

---

## The Birthday Paradox: Why Collisions Happen Early

Intuition says: "With 281 trillion possible keys, surely 1 billion URLs is fine?"

The birthday paradox says otherwise. It takes only about **√M** entries before collisions become likely — not `M` entries.

For `L=8`: `√(281 trillion) ≈ 16.7 million`. So collision probability becomes significant around 16 million URLs, not 281 trillion.

This is the same reason that in a room of just 23 people, there's a 50% chance two share a birthday — even though there are 365 days.

---

## The Formulas

### Expected Number of Collisions (E)

This is the primary metric. It tells you the **average number of URL pairs** that will share the same short key.

```
E ≈ N² / (2M)
```

Where:
- `N` = number of URLs stored in the system
- `M` = keyspace size = `64^L`

**Example:** N = 1 billion, L = 8

```
M = 64^8 = 2^48 ≈ 281 trillion
E = (1,000,000,000)² / (2 × 281,000,000,000,000)
E = 10^18 / 562,000,000,000,000
E ≈ 1,776
```

So you'd expect roughly **1,776 broken URLs** out of 1 billion. That's 1 broken link per 563,000 URLs stored.

### Collision Probability (P)

The probability that **at least one collision exists** anywhere in the system:

```
P ≈ 1 − e^(−E)
```

This is the cumulative birthday paradox formula. When `E` is small (close to 0), `P ≈ E`. When `E = 1`, `P ≈ 63%`. When `E >> 1`, `P ≈ 100%`.

**Why E is more useful than P for system design:**

| Metric | What it answers | Example |
|---|---|---|
| `P` (probability) | Did at least one collision happen? (yes/no) | 99.9% |
| `E` (expected) | How many broken URLs are there on average? | 1,776 |

A probability of 99.9% sounds catastrophic, but if that corresponds to `E = 1,776` out of 1 billion URLs, the actual rate is 0.00018% — low enough to accept for many systems. `E` gives you the business-meaningful number.

### Collision Rate

```
Rate = E / N = N / (2M)
```

This is the fraction of URLs in your system that are broken. Used to assess severity:

| Rate | Severity | Example |
|---|---|---|
| < 1 in 100 million | Negligible | L=8, N=1M |
| < 1 in 1 million | Very Low | L=8, N=1B |
| < 1 in 10,000 | Low | L=6, N=1B |
| < 1 in 100 | Moderate | L=4, N=1B |
| > 1 in 10 | Critical | L=2, any N |

---

## System Design Takeaways

**Use L=8 or longer for any production system.** At 1 billion URLs, L=8 gives ~1,776 broken links — a rate of 1 in 563,000. Acceptable for most use cases.

**Each extra character multiplies safety by 64×.** Going from L=8 to L=9 makes the system 64 times more collision-resistant. This is exponential, not linear.

**The birthday paradox is the enemy of intuition.** A keyspace of 281 trillion sounds infinite — but collisions appear around √281T ≈ 16 million entries. Design for √M, not M.

**MurmurHash3 + Base62 + L=8 is the industry standard starting point.** Bit.ly, TinyURL, and most commercial shorteners use 6–8 character keys. 8 characters gives comfortable headroom up to ~100 million URLs with negligible collision rates.

**If your system will exceed 1 billion URLs, use L=10 or L=11.** This pushes your expected collisions below 1 even at trillion-URL scale.

---

## Tech Stack

- Pure HTML + CSS + JavaScript
- [Chart.js 4.4.1](https://www.chartjs.org/) (loaded from CDN)
- [Inter font](https://fonts.google.com/specimen/Inter) (loaded from Google Fonts)
- No frameworks, no build tools, no backend

---

## License

MIT — use freely, attribution appreciated.
