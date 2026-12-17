# David Pinheiro

**Full-stack developer and creative coder in Berlin. Founder of [OFFSET](https://offset-berlin.com/).**

I design and build festival websites, publishing tools and software for music discovery. I also build tools for the AI agents I work with.

[Portfolio](https://davidpinheiro.dev) · [LinkedIn](https://www.linkedin.com/in/david-pinheiro-berlin/) · [Photography](https://davidpinheiro.dev/portfolio) · [CV](https://davidpinheiro.dev/cv.html)

## Two festival websites, from shaders to publishing

### [Marsatac 2027](https://www.marsatac.com/) · Marseille, France · 40,000 festivalgoers in 2026

[Explore the lineup](https://www.marsatac.com/programmation?lang=en) and pick an artist. The portrait is a Canvas animation. I sample luminance from the photo to size the halftone dots and mask the face so the artist stays recognisable. A frame-rate monitor reduces motion on slower devices.

Behind that page, I built a bilingual CMS in Next.js. Drafts and published content are stored separately in Vercel Blob. Conditional writes using ETags catch conflicting edits, and publishing invalidates the relevant cache. A server-side Shotgun integration groups ticket offers by day and pass type.

### [Château Perché 2027](https://chateauperchefestival.com/) · France · 7,000 festivalgoers in 2025

I wrote a GLSL fragment shader that draws marble, a chimera and the festival title in a single pass. All three share the same distortion field, so the lettering and artwork move together under the pointer. The page falls back to a static image if it loses the WebGL context.

I also built the bilingual CMS. The server checks which fields editors can change across nine sections, detects stale revisions and versions edits through the GitHub API. Sharp validates, resizes and converts image uploads to WebP.

Both festival homepages scored **100/100 for SEO in Lighthouse** on mobile.

## [Phase Radar](https://www.phase-radar.app/)

I built Phase Radar to turn a festival poster into a listening list. I designed the PostgreSQL schema, built the React interface and connected the Node.js backend to Spotify, YouTube and Discogs.

My shared cache cut poster recognition from **3.64 seconds to 0.60 seconds** on a repeat scan in production. The first scan made eight YouTube searches for the lineup. The second made none. In a separate test with two accounts, the second listener also reused the first listener’s results.

[Read the case study](https://davidpinheiro.dev/projects/phase-radar/). An iPhone release is planned for the App Store.

## Tools I build for myself and others

* **Jev** · A Python MCP server that gives Codex and Claude Code access to the same project history. I use it to retrieve decisions, find relevant files and check diffs against project rules. I also built an email workflow that flags potential freelance enquiries.
* **[Brave Isolé](https://github.com/Mozzzaic/brave-isole)** · I built a Rust MCP bridge so Claude and Codex can work in separate background tabs without interrupting my browsing.
* **[Climlet](https://climlet.vercel.app/)** · My Swift menu bar app for macOS attaches screenshots from the last 60 seconds to the active chat with one shortcut.
* **[Terminal Impact](https://marketplace.visualstudio.com/items?itemName=DavidPinheiro.terminal-impact)** · A VS Code extension I built in TypeScript to mark files affected by terminal commands in the Explorer.
* **[Talez](https://davidpinheiro.dev/projects/talez/)** · Two teammates and I combined Rails, OpenAI and Stable Diffusion to generate illustrated stories. Best Project at Le Wagon Berlin.

## Outside the editor

I spent over a decade in sales before moving into software. I still like being in the room when a client explains how the job gets done. That’s usually where I find the most useful feature to build.

I photograph people and places, make electronic music with Ableton and Elektron hardware, and spend a good part of festival season looking up names on posters. That last habit became Phase Radar.

I work in French, English and Portuguese and speak basic German. [Get in touch](mailto:david.pinheiro.d@gmail.com).
