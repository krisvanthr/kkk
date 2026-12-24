# Website kit

Use this page before building any website with this system. It turns a plain request into a designed page with purposeful motion.

## How to build

1. **Start from a reference.** Pick one site or style guide below, or ask for one the person likes. Take its pacing, scale and mood. Do not copy its artwork, text or code.
2. **Design first.** Choose type, color and layout that suit the subject. Use this system's tokens where the page belongs to this brand.
3. **Add motion second.** Plan one main moment, such as a scroll reveal, layered parallax or a 3D object that follows the pointer. Keep the rest quiet.
4. **Reuse before inventing.** Look in the ready-made libraries for an effect that fits, then restyle it with these tokens.
5. **Check it.** Look at the page at desktop and phone widths. Text needs 4.5:1 contrast, keyboard focus must be visible, and motion must stop when Reduce Motion is on.

Avoid the generic look: purple gradients, rows of identical rounded cards, and every section fading up the same way.

## Reference sites

Shown in Joanna Stoffregen's reel of 8 December 2026, as listed in a public write-up of it. Links marked "not opened" could not be checked.

| Site | What to look at | Link |
| --- | --- | --- |
| Agrumea Farm | Immersive story with 3D and smooth scrolling | [Awwwards](https://www.awwwards.com/sites/agrumea-farm) |
| Premotio | Storytelling by scroll, page transitions | [Awwwards](https://www.awwwards.com/sites/premotio) |
| Emblematica | Design agency site | [Awwwards](https://www.awwwards.com/sites/emblematica) |
| Era | Product site for a device platform | [era.world](https://era.world) |
| Casa Momo | Boutique apartment rental site | [casamomo.at](https://casamomo.at) |
| Heliotrope | Dithered marble bust that follows the pointer | [Scrolltide](https://www.scrolltide.co/templates/heliotrope) |
| Artistic Parallax Slider | Layered parallax hero | [Slider Revolution](https://www.sliderrevolution.com/templates/artistic-parallax-slider/) |
| Santal Architecture | Not opened | [sartelarch.com](https://sartelarch.com) |
| 100 Years Without Monet | Not opened | [100yearswithoutmonet.com](https://100yearswithoutmonet.com) |

The reel also credits patch by alex and the ASO Runway concept by Danny Walter. No site link was given for either.

## Style library

[Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md) has 134 written style guides for well-known sites, MIT licensed. Copies are in [style-library](style-library/README.md). Pick one as a reference for scale, spacing and mood. Never reuse the company's name, logo or private fonts, or make a page that could pass for its site.

| To make a page feel | Start with |
| --- | --- |
| Calm and trustworthy, with deep violet and pale light sections | mercury |
| Precise and minimal, for software | linear.app, vercel |
| Warm and document-like | notion, basecamp |
| Cinematic, with large photos | apple, tesla |
| Bold and loud, for sport or fashion | nike |
| Colorful and playful | figma, gamma |
| Warm, for food, drink or hospitality | starbucks, airbnb |
| Like a magazine | wired, theverge |

## Tools from the reel

| Tool | Use it for | Terms |
| --- | --- | --- |
| [ThreeUI](https://github.com/MengTo/threeui) | Ready-made 3D scenes, shaders and buttons | MIT code; assets and fonts have their own licenses |
| [Scrolltide AI Studio](https://github.com/scrolltide/ai-studio-skill) | Scroll-animated page builds for Claude | Two licenses; templates cannot be resold as templates |
| [Premotio](https://premotio.com) | Turning a finished design into a looping video | Free tier; its AI connection needs a paid plan |
| [Details](https://www.details.so) | Examples of heroes, footers and transitions | Paid plans add reusable code |

## Skills chosen for this kit

The reel describes nine skills but does not name them. These are substitutes picked to cover the same three jobs. They are not her list.

| Job | Skill | License |
| --- | --- | --- |
| Designer | [Frontend Design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) by Anthropic | Apache 2.0 |
| Designer | [Hallmark](https://github.com/Nutlope/hallmark) | MIT |
| Designer | [Impeccable](https://github.com/pbakaus/impeccable) | Apache 2.0 |
| Designer | [Taste Skill](https://github.com/Leonxlnx/taste-skill) | MIT |
| Designer | [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | MIT |
| Animator | [GSAP Skills](https://github.com/greensock/gsap-skills), the official set | MIT |
| Ready-made animations | [Magic UI](https://github.com/magicuidesign/magicui) | MIT |
| Ready-made animations | [React Bits](https://github.com/DavidHDev/react-bits) | Free to use in a site; the components cannot be resold or redistributed |

## Already in this repository

`.claude/skills` holds unmodified copies of Frontend Design (from anthropics/skills at 719bc4d) and four GSAP skills: core, timeline, ScrollTrigger and performance (from greensock/gsap-skills at aed9cfd). Each folder includes its license. Claude Code finds them when it is opened in this repository. `style-library` holds copies of the 134 style guides. The other projects are links only.
