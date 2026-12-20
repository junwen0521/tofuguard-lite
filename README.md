![TofuGuard demo — catching missing CJK glyphs, broken TMP tags, placeholder mismatches and overflow risk](tofuguard-demo.gif)

# TofuGuard Lite — Free Online Localization & Font Glyph QA Checker

**Live Free Online Demo → https://junwen0521.github.io/tofuguard-lite/**

TofuGuard Lite is a free, single-file browser tool that scans your game's localization tables (CSV / JSON) together with your `.ttf` / `.otf` / `.ttc` fonts and flags the bugs players notice first:

- **Missing glyphs / tofu boxes (□□□)** — reads the font's binary `cmap` (Format 4 and Format 12) and reports every character your font cannot draw, with its codepoint (e.g. `U+958B`).
- **Broken rich-text tags** — unclosed, mismatched or stray Unity TextMeshPro / UGUI tags such as `<color>`, `<b>`, `<size>`, `<sprite>`.
- **Placeholder mismatches** — `{0}` vs `{1}`, `{playerName}`, `%d`, `%s`, `%.1f` differences between the source and translated strings that cause runtime `FormatException` crashes.
- **Weighted CJK overflow risk** — full-width CJK characters counted with a configurable weight (default ×2.0) against your line / total length limits.
- Also: duplicate keys, empty values and untranslated strings.

Everything runs locally in your browser. Your files are never uploaded.

## Quick start

1. Open the [Live Free Online Demo](https://junwen0521.github.io/tofuguard-lite/).
2. Drop one or more `.csv` / `.json` localization files (RFC 4180 CSV, flat or nested JSON).
3. Drop the `.ttf` / `.otf` / `.ttc` fonts you ship for each language (optionally assign a font to a language).
4. Review the issues, filter by severity, category or language, or click **Load Demo Dataset** to see an EN / ZH-TW / JA sample with intentional bugs.

The Lite demo scans the **first 25 localization keys**.

CSV format: a `key` (or `id`) column plus one column per language, e.g.

```csv
key,en,zh-TW,ja
ui.title.start,Press Start,按下開始遊戲,スタート
```

## Free Lite vs. full TofuGuard

| | **Free Lite Web Demo** | **Full TofuGuard ($3.99)** |
|---|---|---|
| Where it runs | Browser only (GitHub Pages) | Unity 2022.3 LTS / Unity 6 Editor Window + offline single-file HTML5 app |
| Keys per scan | First 25 keys | Unlimited keys and files |
| Font glyph check (`cmap` Format 4 & 12) | Yes | Yes |
| TMP / UGUI rich-text tag validation | Yes | Yes |
| Placeholder parity (`{0}`, `%s`, …) | Yes | Yes |
| Weighted CJK overflow risk | Yes | Yes |
| Unity Editor Window integration | — | Yes |
| One-click Project Asset pinging | — | Yes |
| `Samples~/Demo` sample files | Built-in demo dataset | Included |
| CSV / JSON / HTML report export | Basic export of the scanned 25 keys | Full CSV / JSON / HTML team reports |
| Offline single-file HTML5 app | — | Included |
| Price | Free | [$3.99 on Gumroad](https://wuyoung.gumroad.com/l/mwbtm) |

## Support

Questions or bug reports: wuyoung877-xyf8e0@mail.grokbot.com

## License

The TofuGuard Lite web demo in this repository is released under the [MIT License](LICENSE).
