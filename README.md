# Claude Code skills for animated website hero sections

Seven free skills that build an animated hero section with your own headline, colours, fonts and logo. Each gives you an HTML page and an embed to paste into a site you already have. They work with Claude Code, Codex, Cursor and other agents that read `SKILL.md`.

![A cloth poster on a washing line is pulled by the pointer and swings back](assets/washing-line-hero.gif)

## Install

```bash
npx skills add lookbkdev/hero-section-skills-for-claude-code
```

It lists the skills and asks which ones to install, and for which agents: Claude Code, Codex, Cursor and others that read `SKILL.md`. To take one without questions:

```bash
npx skills add lookbkdev/hero-section-skills-for-claude-code --skill washing-line-hero -a claude-code -g -y
```

The `skills` CLI needs Node.js 22.20 or later. In Claude Code you can use the plugin commands instead:

```
/plugin marketplace add lookbkdev/hero-section-skills-for-claude-code
/plugin install hero-section-skills@hero-section-skills
```

No account and no API key. The skills run on your machine and none of them calls an AI model.

Then ask for it in plain words:

> Make a parallax hero for my hiking app. Headline: "Walk further." Use our green, #2f6b4f.

## Which one should I use?

| Skill | What visitors see | Technique |
| --- | --- | --- |
| [Washing Line Hero](#washing-line-hero) | A poster on a cloth that visitors can press, grab and pull. A real cloth simulation in three.js. | three.js |
| [Parallax Depth](#parallax-depth-hero) | A mountain range at first light, or a city at night, on six layers at different depths. The headline stands between them. | WebGL |
| [Falling Leaves](#falling-leaves-hero) | Maple or ginkgo leaves fall past the headline. A few land on the letters, rest and slide off. | three.js |
| [Snow Globe](#snow-globe-hero) | A ray-traced glass snow globe that gets shaken and settles, with the headline cut into its plinth. | WebGL |
| [Aperture Reveal](#aperture-reveal-hero) | A nine-blade lens iris sits in an O of the headline and opens onto the scene behind it. Your headline needs an O. | WebGL2 |
| [Laser Etch](#laser-etch-hero) | A laser cuts the headline into maple, black aluminium or slate, with smoke and sparks. | WebGL2 |
| [Signal Glitch](#signal-glitch-hero) | Your own photo and headline lock in through a broken broadcast signal. | WebGL |

## See them move

Every clip below was recorded from the page the skill built. The brands are made up.

### Washing Line Hero
<a id="washing-line-hero"></a>

A poster on a cloth that visitors can press, grab and pull. A real cloth simulation in three.js.

![Washing Line Hero running in the browser](assets/washing-line-hero.gif)

[Skill file](skills/washing-line-hero/SKILL.md) · [Two examples on Lookbk](https://lookbk.dev/skills/washing-line-hero?utm_source=github&utm_medium=repo&utm_campaign=hero-skills-readme)

### Parallax Depth
<a id="parallax-depth-hero"></a>

A mountain range at first light, or a city at night, on six layers at different depths. The headline stands between them.

![Parallax Depth running in the browser](assets/parallax-depth-hero.gif)

[Skill file](skills/parallax-depth-hero/SKILL.md) · [Two examples on Lookbk](https://lookbk.dev/skills/parallax-depth-hero?utm_source=github&utm_medium=repo&utm_campaign=hero-skills-readme)

### Falling Leaves
<a id="falling-leaves-hero"></a>

Maple or ginkgo leaves fall past the headline. A few land on the letters, rest and slide off.

![Falling Leaves running in the browser](assets/falling-leaves-hero.gif)

[Skill file](skills/falling-leaves-hero/SKILL.md) · [Two examples on Lookbk](https://lookbk.dev/skills/falling-leaves-hero?utm_source=github&utm_medium=repo&utm_campaign=hero-skills-readme)

### Snow Globe
<a id="snow-globe-hero"></a>

A ray-traced glass snow globe that gets shaken and settles, with the headline cut into its plinth.

![Snow Globe running in the browser](assets/snow-globe-hero.gif)

[Skill file](skills/snow-globe-hero/SKILL.md) · [Two examples on Lookbk](https://lookbk.dev/skills/snow-globe-hero?utm_source=github&utm_medium=repo&utm_campaign=hero-skills-readme)

### Aperture Reveal
<a id="aperture-reveal-hero"></a>

A nine-blade lens iris sits in an O of the headline and opens onto the scene behind it.

![Aperture Reveal running in the browser](assets/aperture-reveal-hero.gif)

[Skill file](skills/aperture-reveal-hero/SKILL.md) · [Two examples on Lookbk](https://lookbk.dev/skills/aperture-reveal-hero?utm_source=github&utm_medium=repo&utm_campaign=hero-skills-readme)

### Laser Etch
<a id="laser-etch-hero"></a>

A laser cuts the headline into maple, black aluminium or slate, with smoke and sparks.

![Laser Etch running in the browser](assets/laser-etch-hero.gif)

[Skill file](skills/laser-etch-hero/SKILL.md) · [Two examples on Lookbk](https://lookbk.dev/skills/laser-etch-hero?utm_source=github&utm_medium=repo&utm_campaign=hero-skills-readme)

### Signal Glitch
<a id="signal-glitch-hero"></a>

Your own photo and headline lock in through a broken broadcast signal.

![Signal Glitch running in the browser](assets/signal-glitch-hero.gif)

[Skill file](skills/signal-glitch-hero/SKILL.md) · [Two examples on Lookbk](https://lookbk.dev/skills/signal-glitch-hero?utm_source=github&utm_medium=repo&utm_campaign=hero-skills-readme)

## Questions

**Do I need to know three.js or WebGL?** No. You or your agent fill in one `hero.json` with the words, colours and settings, and the skill's build script writes the page.

**What does it need?** Node.js 18 or newer to build, with nothing to `npm install`. Chrome, Chromium or Edge runs the checks and draws the still pictures, and FFmpeg is added to record a video. Signal Glitch also uses FFmpeg to resize your photo when it builds; without it, supply a JPEG of 400 KB or less. The finished page loads its fonts, and three.js where the table says so, from public CDNs.

**What if a visitor has no WebGL, or asks for less motion?** They get a still picture with the headline, and the page keeps working.

**Can I put it in React, Webflow or an existing page?** Each build also writes `embed.html`, a section to paste into an HTML page; copy the `assets/` folder next to that page. It isn't a React component, and it is too long for some site builders' embed blocks. There, host the built page and show it in an iframe.

**Can I use it for client work?** Yes. The skills are MIT licensed. Third-party credits are in each skill's `NOTICE.md`.

## Limits

These are heroes with one strong idea each, not general animation libraries. If you want help writing your own GSAP or Motion code, a skill for that library suits you better.

## More from Lookbk

These seven come from [Lookbk](https://lookbk.dev/?utm_source=github&utm_medium=repo&utm_campaign=hero-skills-readme), which makes free and paid agent skills for website heroes, launch videos and slide decks. More of our free skills are in [lookbk-skills](https://github.com/lookbkdev/lookbk-skills); for the rest of the page, see [landing-page-skills-for-claude-code](https://github.com/lookbkdev/landing-page-skills-for-claude-code); for a launch video, see [launch-video-skill-for-claude-code](https://github.com/lookbkdev/launch-video-skill-for-claude-code).

## License

[MIT](LICENSE)
