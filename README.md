# glunty cheat sheets and AI tool guides (open data)

Free, machine-readable data behind **[glunty.com](https://glunty.com)** - a clean
collection of small browser tools with no popups, no sign-ups, and no paywalls.

This repo publishes the catalog as plain JSON so you can build on it: directories,
LLM tools, aggregators, or your own dashboards. Everything here has a free,
interactive version on [glunty.com](https://glunty.com).

## What is in here

| File | Contents |
|------|----------|
| [`data/tools.json`](data/tools.json) | 177 free browser tools across 7 categories (encoders, generators, image, calculators, text, reference, AI), each with a title, description, and URL. |
| [`data/ai-tool-guides.json`](data/ai-tool-guides.json) | 15 searchable AI tool cheat sheets - Suno, Midjourney, Kling, ChatGPT, Claude, Gemini, Leonardo, Runway, ElevenLabs, and more - with facts, cheat-sheet rows, tips, and FAQs. |
| [`data/prompt-packs.json`](data/prompt-packs.json) | 14 copy-paste prompt packs (prompting basics, coding, study help, small business, and practical life-admin templates). |
| [`data/ai-paths.json`](data/ai-paths.json) | Guided multi-tool pipelines (make a music video, a product poster, a research brief, ship a dev feature). |

## Use it

```js
// Node
import guides from './data/ai-tool-guides.json' with { type: 'json' };
console.log(guides.guides.map(g => g.title));

// Browser / anywhere
const res = await fetch('https://raw.githubusercontent.com/constantine-png/glunty-cheatsheets/main/data/tools.json');
const catalog = await res.json();
```

Every record includes a canonical `url` on [glunty.com](https://glunty.com) where
the tool or cheat sheet runs entirely in your browser.

## The tools themselves

- All 177 tools: <https://glunty.com/tools>
- Developer cheat sheets (git, regex, bash, SQL, Docker, and 50+ more): <https://glunty.com/cheatsheets>
- AI tool cheat sheets: <https://glunty.com/ai-tools>
- Copy-paste prompt library: <https://glunty.com/ai-prompts>

The tools are client-side: your input never leaves your browser, and there are no
trackers on the tool pages. See [glunty.com/about](https://glunty.com/about).

## Notes

- This data mirrors [glunty.com](https://glunty.com) and is regenerated as the
  catalog grows. Pricing and free-tier facts for third-party AI tools change
  often - always verify on the official site.
- Product names and logos referenced in the AI guides are trademarks of their
  respective owners; glunty is an independent reference, not affiliated with them.

## License

[MIT](LICENSE). Attribution to [glunty.com](https://glunty.com) is appreciated.
