# GSAP Animations Skill

A comprehensive GSAP (GreenSock Animation Platform) skill/prompt for AI coding assistants. This skill enables AI agents to help you create professional web animations with proper guidance and best practices.

## Features

- **Interactive**: Always asks clarifying questions before writing animation code
- **Complete GSAP Coverage**: All core methods, plugins, and utilities
- **Best Practices**: Performance tips, framework cleanup, responsive patterns
- **Ready-to-Use Patterns**: Common animations like marquees, magnetic buttons, scroll effects

### Supported GSAP Features

| Category | Features |
|----------|----------|
| **Core** | `gsap.to()`, `gsap.from()`, `gsap.fromTo()`, `gsap.set()`, Timelines |
| **Scroll** | ScrollTrigger, ScrollSmoother, scrub, pin, snap |
| **Plugins** | Flip, Draggable, MotionPath, Observer, TextPlugin |
| **SVG** | DrawSVG, MorphSVG, path animations |
| **Text** | SplitText, typewriter effects, character animations |
| **Utilities** | toArray, clamp, mapRange, wrap, random, snap, interpolate |
| **Framework** | React/Vue cleanup with `gsap.context()`, `useGSAP` hook |

---

## Installation by AI Agent

### Claude Code

1. **Create the skills directory** (if it doesn't exist):
   ```bash
   mkdir -p ~/.claude/skills
   ```

2. **Download the skill**:
   ```bash
   curl -o ~/.claude/skills/gsap-animations.md https://raw.githubusercontent.com/xerxes-on/gsap-animation-skill/main/gsap-animations.md
   ```

3. **Use it**: Type `/gsap-animations` in Claude Code to invoke the skill.

---

### Cursor

1. **Create a rules file** in your project:
   ```bash
   mkdir -p .cursor/rules
   curl -o .cursor/rules/gsap-animations.md https://raw.githubusercontent.com/xerxes-on/gsap-animation-skill/main/gsap-animations.md
   ```

2. **Or add to global rules**:
   ```bash
   # macOS/Linux
   curl -o ~/.cursor/rules/gsap-animations.md https://raw.githubusercontent.com/xerxes-on/gsap-animation-skill/main/gsap-animations.md

   # Windows
   curl -o %USERPROFILE%\.cursor\rules\gsap-animations.md https://raw.githubusercontent.com/xerxes-on/gsap-animation-skill/main/gsap-animations.md
   ```

3. **Use it**: Ask Cursor to "use the gsap-animations rules" or reference it in your prompt.

---

### GitHub Copilot

1. **Add as a custom instruction file** in your repo:
   ```bash
   mkdir -p .github
   curl -o .github/copilot-instructions.md https://raw.githubusercontent.com/xerxes-on/gsap-animation-skill/main/gsap-animations.md
   ```

2. **Or create a prompt file**:
   ```bash
   mkdir -p .github/prompts
   curl -o .github/prompts/gsap-animations.prompt.md https://raw.githubusercontent.com/xerxes-on/gsap-animation-skill/main/gsap-animations.md
   ```

3. **Use it**: Copilot will automatically use instructions from `.github/copilot-instructions.md`, or reference the prompt file in chat.

---

### OpenAI Codex / ChatGPT

1. **Copy the skill content** and paste it as a system prompt or custom instruction.

2. **Or reference the raw URL** in your prompt:
   ```
   Use the GSAP animation guidelines from:
   https://raw.githubusercontent.com/xerxes-on/gsap-animation-skill/main/gsap-animations.md
   ```

3. **For ChatGPT Custom GPTs**:
   - Go to "Configure" > "Instructions"
   - Paste the content of `gsap-animations.md`
   - Or upload the file as a knowledge source

---

### Google Gemini

1. **In Gemini Advanced / AI Studio**:
   - Add as system instruction
   - Copy content from `gsap-animations.md` into the system prompt

2. **For Vertex AI**:
   ```python
   import vertexai
   from vertexai.generative_models import GenerativeModel

   # Load the skill content
   with open("gsap-animations.md", "r") as f:
       gsap_skill = f.read()

   model = GenerativeModel(
       "gemini-pro",
       system_instruction=gsap_skill
   )
   ```

---

### Windsurf (Codeium)

1. **Add to project rules**:
   ```bash
   mkdir -p .windsurf/rules
   curl -o .windsurf/rules/gsap-animations.md https://raw.githubusercontent.com/xerxes-on/gsap-animation-skill/main/gsap-animations.md
   ```

2. **Or add to global rules**:
   ```bash
   # Add to ~/.windsurf/rules/
   curl -o ~/.windsurf/rules/gsap-animations.md https://raw.githubusercontent.com/xerxes-on/gsap-animation-skill/main/gsap-animations.md
   ```

---

### Cline (VS Code Extension)

1. **Add as a custom instruction**:
   ```bash
   mkdir -p .cline
   curl -o .cline/gsap-animations.md https://raw.githubusercontent.com/xerxes-on/gsap-animation-skill/main/gsap-animations.md
   ```

2. **Reference in settings**: Add the file path to Cline's custom instructions in VS Code settings.

---

### Aider

1. **Add to your conventions file**:
   ```bash
   curl -o CONVENTIONS.md https://raw.githubusercontent.com/xerxes-on/gsap-animation-skill/main/gsap-animations.md
   ```

2. **Or use the `--read` flag**:
   ```bash
   aider --read gsap-animations.md
   ```

---

### Continue (VS Code/JetBrains)

1. **Add to `.continuerules`**:
   ```bash
   curl -o .continuerules https://raw.githubusercontent.com/xerxes-on/gsap-animation-skill/main/gsap-animations.md
   ```

2. **Or add to config**:
   ```json
   // ~/.continue/config.json
   {
     "systemMessage": "... paste gsap-animations.md content ..."
   }
   ```

---

### Zed AI

1. **Add to project settings**:
   ```bash
   mkdir -p .zed
   curl -o .zed/gsap-animations.md https://raw.githubusercontent.com/xerxes-on/gsap-animation-skill/main/gsap-animations.md
   ```

2. **Reference in assistant settings**: Add as system prompt in Zed's AI assistant configuration.

---

### Amazon Q Developer

1. **Add to project context**:
   ```bash
   curl -o .amazonq/gsap-animations.md https://raw.githubusercontent.com/xerxes-on/gsap-animation-skill/main/gsap-animations.md
   ```

2. **Or paste into custom prompts** in Q Developer settings.

---

### Generic Usage (Any LLM)

For any AI assistant that accepts system prompts or custom instructions:

1. **Download the file**:
   ```bash
   curl -O https://raw.githubusercontent.com/xerxes-on/gsap-animation-skill/main/gsap-animations.md
   ```

2. **Include in your prompt**:
   ```
   [Paste content of gsap-animations.md here]

   Now help me create animations for my website...
   ```

3. **Or reference via API**:
   ```python
   system_prompt = open("gsap-animations.md").read()

   response = client.chat.completions.create(
       model="your-model",
       messages=[
           {"role": "system", "content": system_prompt},
           {"role": "user", "content": "Add a fade-in animation to my hero section"}
       ]
   )
   ```

---

## Usage Examples

Once installed, ask your AI assistant:

```
/gsap-animations

Add scroll-triggered animations to my portfolio sections
```

```
Help me create a smooth page transition effect
```

```
I need a staggered animation for my navigation menu items
```

The skill will guide you through:
1. What elements to animate
2. What type of animation (fade, slide, scale, etc.)
3. When to trigger (load, scroll, hover, click)
4. Timing preferences (duration, easing)

---

## Animation Categories

The skill covers these animation types:

**Basic Animations**
- Fade (in/out/cross-fade)
- Slide (up/down/left/right)
- Scale (grow/shrink/pulse)
- Rotate (spin/flip/wobble)

**Advanced Animations**
- Stagger (sequential list items)
- Timeline (choreographed sequences)
- Morph (shape transformations)
- Path (SVG motion paths)
- Parallax (depth effects)

**Scroll-Based**
- Scroll-triggered reveals
- Scrub (scroll-linked)
- Pin (freeze while scrolling)
- Smooth scroll

**Interactive**
- Hover effects
- Click/tap animations
- Drag interactions
- Gesture responses

**Text Animations**
- Typewriter effect
- Character-by-character
- Word-by-word
- Line-by-line stagger

**SVG Animations**
- Draw stroke
- Morph shapes
- Path animation
- Fill transitions

---

## Contributing

Contributions are welcome! Feel free to:
- Add new animation patterns
- Improve documentation
- Add support for more AI agents
- Fix typos or errors

---

## License

MIT License - feel free to use, modify, and distribute.

---

## Credits

- [GSAP](https://gsap.com/) - GreenSock Animation Platform
- Created for the AI coding assistant community
