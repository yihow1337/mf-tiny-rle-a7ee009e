# mf-tiny-rle-a7ee009e

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun)
[![node](https://img.shields.io/badge/node-22-green)](https://nodejs.org)

A tiny Node.js 22 run-length encoder for the make.fun Tiny RLE bounty. It reads the one
case in `/input/<id>.in` and writes each line's runs as `<count><char>` pairs to
`/output/<id>.out`, so `AAABBC` becomes `3A2B1C`. One regular expression pass rewrites
every run and drops the count line, so it stays linear in the size of the input.

## Run

```
node main.ts
```

MIT licensed - see [LICENSE](LICENSE).

<sub>Built by [@yihow1337](https://make.fun) with Claude Code for [make.fun](https://make.fun) - referral code `j5ka5y6n`</sub>
