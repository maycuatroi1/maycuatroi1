# Nguyễn Anh Bình

AI and security engineer in Vietnam. I take systems apart to see how they work inside, and I measure what can be measured.

I write long technical posts in Vietnamese at **[omelet.tech](https://www.omelet.tech/)**.

## Security research

Credited as a reporter on five security advisories of [Dokploy](https://github.com/Dokploy/dokploy), published on 12 November 2026:

| Advisory | Severity | Issue |
| --- | --- | --- |
| [GHSA-86jc-q5q3-78vv](https://github.com/Dokploy/dokploy/security/advisories/GHSA-86jc-q5q3-78vv) | Critical | A member with one service opens a root shell in any container of the organization |
| [GHSA-x2r4-3gv4-jv6x](https://github.com/Dokploy/dokploy/security/advisories/GHSA-x2r4-3gv4-jv6x) | Critical | OS command injection through `composePath` |
| [CVE-2026-129987](https://github.com/Dokploy/dokploy/security/advisories/GHSA-9932-qg8x-pr32) | Critical | Authenticated RCE through database password command substitution |
| [CVE-2026-129989](https://github.com/Dokploy/dokploy/security/advisories/GHSA-98j8-6vjr-c3xw) | Critical | OS command injection through `publishDirectory` in the Nixpacks build |
| [GHSA-vqmc-jp8m-qx86](https://github.com/Dokploy/dokploy/security/advisories/GHSA-vqmc-jp8m-qx86) | High | Any member streams the deployment logs of every service |

Several of these had more than one reporter; each advisory lists them all.

Also: [a path traversal to RCE chain in Google ADK 1.10.0 to 1.21.0](https://github.com/maycuatroi1/google-adk-path-traversal), found independently after the fix had shipped in 1.22.0.

## Open source

- [evo-agents](https://github.com/maycuatroi1/evo-agents): a self-hosted hub that runs plans with Claude Code, Codex CLI and opencode on your own machines and checks every step.
- [omelet-slide-generator](https://github.com/maycuatroi1/omelet-slide-generator): PowerPoint decks from TypeScript, with native math and code highlighting.
- [bcrypt-vs-argon2-benchmark](https://github.com/maycuatroi1/bcrypt-vs-argon2-benchmark): CPU and GPU measurements of two password hashes, with the code to run them again.

## Selected posts (Vietnamese)

- [Tiếng Việt dùng AI "tốn Tokens" hơn tiếng Anh](https://www.omelet.tech/thue-tokenizer-tieng-viet/): how much more Vietnamese costs in tokens, and why
- [Cuộc ghé thăm của kdevtmpfsi](https://www.omelet.tech/cuoc-ghe-tham-cua-kdevtmpfsi-2/): 56 days on the trail of a crypto miner on a VPS
- [Outlook sập trên server mạnh hơn](https://www.omelet.tech/outlook-sap-vi-tranh-khoa/): lock contention that gets worse with more cores

## Contact

[LinkedIn](https://www.linkedin.com/in/nguy%E1%BB%85n-anh-b%C3%ACnh-8030ba152/), [TikTok](https://www.tiktok.com/@engineer.m.mu), [about me](https://www.omelet.tech/about/)
