# Bitcoin Cryptography Foundations

## 比特币密码学基础

A developer-focused guide to the cryptographic building blocks behind Bitcoin — from hash functions and finite fields to elliptic curves, digital signatures, and zero-knowledge proofs.

This book is the **theoretical companion** to [Mastering Taproot](https://github.com/aaron-recompile/mastering-taproot), which covers hands-on Bitcoin Script and Taproot engineering. Together they form a complete developer curriculum: *why the math works* (this book) and *how to build with it* (Mastering Taproot).

---

### Chapters

| # | Title (EN) | 中文 |
|---|-----------|------|
| 0 | Why Cryptography | 为什么需要密码学 |
| 1 | Hash Functions | 哈希函数 |
| 2 | Asymmetric Encryption | 非对称加密 |
| 3 | Finite Fields | 有限域 |
| 4 | Elliptic Curves | 椭圆曲线 |
| 5 | Digital Signatures | 数字签名 |
| 6 | Cryptography in Bitcoin | 比特币中的密码学应用 |
| 7 | Quantum Computing & Cryptography | 量子计算与密码学 |
| 8 | Zero-Knowledge Proofs | 零知识证明 |
| — | Appendix: Code Lab | 附录：代码实验室 |

---

### Repository Structure

```
bitcoin-crypto-foundations/
├── book/
│   ├── manuscript/           # English chapters
│   └── translations/zh-Hans/ # 中文章节
├── notebooks/                # Jupyter notebooks (planned)
├── code/                     # Runnable examples (planned)
└── README.md
```

### Status

| Language | Chapters | Maturity |
|----------|----------|----------|
| 中文 (zh-Hans) | Ch 0–8 complete | **Draft** — full narrative, ready for review |
| English | Outline only | **Planned** — chapter stubs in place |

---

### How to Read

- **中文读者：** Start at [`book/translations/zh-Hans/第0章_为什么需要密码学.md`](book/translations/zh-Hans/第0章_为什么需要密码学.md)
- **English readers:** English manuscript is in progress. Contributions and translations welcome.

---

### Related

- [Mastering Taproot](https://github.com/aaron-recompile/mastering-taproot) — the hands-on companion (12 chapters, Bitcoin Script through Silent Payments)

---

### Acknowledgements

This project is supported by [OpenSats](https://opensats.org/).

### License

- Text: **CC-BY-SA 4.0**
- Code: **MIT**
