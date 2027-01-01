# Living Page kit

Two skills that work together. One finds the story and writes the words. The other designs and builds a page that feels alive.

| Folder | What it does |
|---|---|
| `page-story` | Finds what the page is about, the order of the sections and every word on it. Writes `story.md` |
| `living-page` | Takes that story and builds the page: a living hero picture, cards that change shape, 3D, light, camera moves, a working copy of the product. Comes with the engine, tools, guides and checks |

Open `Roost example.html` with a double click to see what they can make. Roost is an invented app. Don't copy it: the skills are built to give every product its own look and story.

## Put them in

- **Claude app:** add `page-story.skill` and `living-page.skill` where you manage your skills.
- **Claude Code:** copy both folders into `.claude/skills/` in your project, or `~/.claude/skills/` for all projects.
- **Anywhere else, Claude Design included:** attach this folder and start with "Read living-page/SKILL.md first and follow it."

## Then say something like

> Make a landing page for [my product] that feels alive. Here is what it does, who it is for, and what I have: … Work out the story first and show me the headlines before you design.

The more real things you hand over, the better it gets: what people say when they are annoyed, a recording of the product, your logo, one good photo.

## What you need

- One strong picture for the hero. Your own photo, one from an image model, or a 3D render. The guide explains how to get one that can wake up.
- For the page checks: Python with `playwright` and `pillow`, and Chrome. The page itself needs nothing.

## Good to know

- The pages run on their own small engine, 45 KB. Real 3D objects add a second file, only if you use them.
- Everything can be changed: colours, type, order, scenes, the engine itself.
- Works on phones, with the keyboard, and with motion turned off.
- The 3D file contains three.js (MIT licence). The example uses the fonts Bricolage Grotesque and Instrument Sans (SIL Open Font License).

---

Made by ViralContent-24/7, From Idea to Viral Video for short form content creators - https://www.viralcontent247.com/ 
