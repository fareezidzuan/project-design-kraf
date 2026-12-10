# Image tools and text strategy

The loop does not depend on one tool. Use whichever image generator the user already has and can sign in to; the style guide, checklist and rules are the same either way. Tools, plans and limits change often, so check the vendor's current documentation before you promise anything about cost or availability.

## Choosing a tool

| Option | Good for | Watch for |
|---|---|---|
| The agent's own image tool, if it has one | Zero setup | Quality and size control vary |
| **Codex CLI image generation** | Agents that can run a shell command and want a separate image model | Needs a ChatGPT sign-in on a paid plan (see below) |
| Another image model or API the user already uses | Existing subscription or credits | Needs an API key set locally; never ask for it in chat |
| A design tool (Figma, Canva, HTML and CSS) | Posters where the text and layout must be exact | You compose the poster yourself; use AI only for the image part |
| Prompts only | No tool available | Write one prompt per poster; the user runs them and returns the images |

## Text strategy

Image models can misspell or distort text, so text is the most common failure.

- **Few big words** (a short headline) can often be generated in the image. Always verify letter by letter (checklist M1).
- **Lots of text, small text, other scripts, numbers, dates, URLs, QR codes:** generate the artwork without text (say "no text" in the prompt) and add the real text in a design tool or HTML, using the style's fonts. Then the copy is exact by construction.
- Logos: place the user's real logo file; never ask a model to draw it.

## Prompt shape

One prompt per poster: format and size, the style summary (colours as hex, layout, imagery treatment), the exact copy in quotes, what to leave out (the style's "never" list and any active rules), and "no watermark". Save the prompt next to the image.

## Codex CLI as the generator (default example)

Facts checked against OpenAI's documentation on 10 Dec 2026; confirm before relying on them:

- Codex can generate images from a plain request, or from `$imagegen` in the prompt. The built-in tool uses `gpt-image-2` and does not need an API key. Source: [Codex image generation](https://developers.openai.com/codex/image-generation) and the [imagegen skill](https://github.com/openai/codex/blob/main/codex-rs/skills/src/assets/samples/imagegen/SKILL.md).
- Image generation counts toward the general Codex usage limits, uses them about 3 to 5 times faster than similar turns without images, can draw from credits after the limits are reached, and isn't available on the Free plan. Source: [Codex pricing](https://developers.openai.com/codex/pricing).
- Sign in once with `codex login` and finish the browser flow (a ChatGPT account); non-interactive runs use `codex exec`. The user signs in themselves. Source: [Codex authentication](https://developers.openai.com/codex/auth).
- The built-in tool saves images under `$CODEX_HOME/generated_images/` by default. Copy the chosen files into `posters/batch-NN/`; don't leave project files only there.
- A reference image can be attached with `-i` or `--image` to guide the style.

Calling Codex from another agent (for example Claude Code or the Claude desktop app's Code tab) is a way to combine the two; it is a community pattern, not something either vendor requires. Both tools need their own paid plan for this setup.
