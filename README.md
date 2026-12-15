# Tsuifuda Passkey Vault Slides

[日本語](README.ja.md)

**Protect what’s private. Work as usual.**

What if your support team could see inquiry dates and statuses as usual, while customer names and reply addresses stayed encrypted? See how Tsuifuda protects selected fields in an existing database and lets approved staff open them with a passkey.

[![Cover slide: Protect what’s private. Work as usual.](decks/intro/assets/intro-cover.png)](https://speakerdeck.com/tsuifuda/tsuifuda-intro-en)

**Read the introduction:** [English · Speaker Deck](https://speakerdeck.com/tsuifuda/tsuifuda-intro-en) · [日本語 · ドクセル](https://www.docswell.com/s/tsuifuda/KY82QD-tsuifuda-intro-ja/1) · [日本語 · Speaker Deck](https://speakerdeck.com/tsuifuda/tsuifuda-intro-ja)

Eight slides. No installation or presenter needed.

## Explore Tsuifuda

- [Try the interactive demo](https://demo.tsuifuda.batako.net/) to see what changes when you open a protected inquiry.
- [Visit the official site](https://tsuifuda.batako.net/) for the product overview.
- Explore the open-source [JavaScript SDK](https://github.com/tsuifuda/sdk), [Relay server](https://github.com/tsuifuda/relay), or optional [Drizzle plugin](https://github.com/tsuifuda/drizzle).

<details>
<summary>Slidev sources and local preview</summary>

[English source](decks/intro/en.md) · [Japanese source](decks/intro/ja.md) · [Design studies](previews.md)

```sh
npm ci
npm run dev        # English preview
npm run dev:ja     # Japanese preview
npm run export:en  # English PDF in dist/
npm run export:ja  # Japanese PDF in dist/
```

If Playwright’s Chromium is unavailable, the export command accepts `-- --executable-path "/path/to/chrome"`. The demo uses fictional inquiries and a simplified Relay; it is not a production deployment guide. The komainu illustration is from the [official website repository](https://github.com/tsuifuda/website).

</details>
