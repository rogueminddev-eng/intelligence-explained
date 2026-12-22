# Intelligence, explained

A visual, beginner-friendly guide to AI: an Apple-style scrolling home page plus a step-by-step Academy with 28 animated lessons, from "What is AI?" to RAG, MCP, agents and a capstone project.

- `index.html`: the home page (scroll story about AI and current trends)
- `academy.html`: the Academy, a lesson player where each step is a short animated diagram with a one-line caption

Lessons use 3D objects modelled with [Sculta](https://github.com/wrong-nebula/sculta). Six core lessons (LLMs, embeddings, RAG, tool use, MCP and the agent loop) are fully illustrated scenes, and every lesson ends with a two-question quick check. Every diagram can switch between 3D and a flat drawn style.

## Run it

Plain HTML with no build step and no external dependencies. Open `index.html` in a browser, or serve the folder with any static host.

## Live site

Served with GitHub Pages from the `main` branch.

## Privacy

The pages make no requests to other sites: no analytics, no cookies, no ads, and no fonts or scripts from outside services. The Inter font is bundled inside the pages. Each page also carries a Content Security Policy, so the browser itself refuses any request to another site, and a no-referrer policy, so following a course link does not tell that site where the visitor came from. Lesson progress, quick-check scores and display preferences are kept only in the visitor's own browser (`localStorage`) and are never sent anywhere.

## Credits

Inter font by Rasmus Andersson, used under the SIL Open Font License 1.1 (see `OFL-Inter.txt`).
