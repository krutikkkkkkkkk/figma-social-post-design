# figma-social-post-design

[![skills.sh](https://skills.sh/b/krutikkkkkkkkk/figma-social-post-design)](https://skills.sh/krutikkkkkkkkk/figma-social-post-design)

A Claude skill that designs Instagram posts, carousels and stories as real, editable layers inside your Figma file, through the official Figma connector.

Most AI post makers give you a flat image or one template with the text swapped. Designers can't ship that. They need layers they can tweak, the client's real logo exactly where it belongs, and a grid where every post has its own idea but still feels like one brand.

The skill works like a designer would:

1. **Gets the taste first.** Asks for 5–10 reference designs and the brand's website, reads the real fonts and colours off the site, and writes a short vibe sheet for you to correct before anything is drawn.
2. **Reads your file.** Finds the logo, the contact bar and recent posts, and reuses them exactly. It never redraws a logo.
3. **Gives every post its own concept.** The layout comes from the content (a big number, an editorial grid, a product-led shot), not from one template.
4. **Builds editable posts.** Live text, real shapes, named frames, at 1080×1350, 1080×1080 or 1080×1920.
5. **Checks its own work.** Screenshots each post, fixes overflow, contrast, wrong fonts and missing brand pieces, then tells you what needs your attention.

## The one rule

If you could swap the text between two posts and nothing looks wrong, the posts are a template, not a design. Everything else in the skill follows from this.

## Requirements

- The **Figma connector** (Figma MCP server) connected to Claude, with edit access to the file
- A Figma file link to design in
- Optional: a browser tool, so the skill can read fonts and colours straight from the brand's website

## Install

**Any agent (Claude Code, Cursor, Codex and more), recommended**

```bash
npx skills add krutikkkkkkkkk/figma-social-post-design
```

**Claude Code, manual**

```bash
git clone https://github.com/krutikkkkkkkkk/figma-social-post-design.git ~/.claude/skills/figma-social-post-design
```

Or copy the folder into your project's `.claude/skills/` for a project-scoped skill.

**Claude.ai / Cowork**

On this repo page, click **Code → Download ZIP**, then upload that zip where you add skills in Claude. No need to unzip it.

## Use

Just ask, and paste a Figma link. Some things to try:

- "Design this month's 12 Instagram posts for my bakery client in this file: figma.com/design/…"
- "Turn this menu into a 6-slide carousel in Figma"
- "Post 4 looks boring, make it better"
- "Make a Diwali offer post and a story version for this brand"

## What's inside

```
SKILL.md   the workflow: taste and brand intake, Figma setup, brand rules, one concept per post, build, check
```

## Made by

[Krutik Raut](https://infinitylinkage.com), Infinity Linkage. Other skills: [web-design-deslop](https://github.com/krutikkkkkkkkk/web-design-deslop), [classical-collage-web-design](https://github.com/krutikkkkkkkkk), creative-branding, lasting-logo-design.

MIT licensed.
