# DaVinci Resolve Agent Skill

![DaVinci Resolve agent skill: Edit + Fusion, Color + Fairlight, Deliver + Resolve 21](.github/readme-banner.svg)

DaVinci Resolve 20.3 Reference Manual and Resolve 21 New Features Guide, structured as 1,194 reference pages for AI coding agents. Scripts will be added as they are developed or contributed.

## Scope

This skill covers the Media, Cut, Edit, Fusion, Color, Fairlight and Deliver pages of DaVinci Resolve 20.3, and the features added in Resolve 21, including the Photo page. It also covers DCTL, workflow integrations and transport control.

## Skill Contents

| Area | Pages | Covers |
| --- | ---: | --- |
| [Interface and setup](references/getting-started/INDEX.md) | 25 | Interface controls, preferences, control panel setup |
| [Projects and collaboration](references/projects/INDEX.md) | 36 | Projects, project libraries, Blackmagic Cloud, review integrations, collaboration |
| [Media and ingest](references/media/INDEX.md) | 39 | Importing, organizing, syncing and describing source media |
| [Proxies and performance](references/performance/INDEX.md) | 9 | Proxies, Blackmagic Proxy Generator, render and node caching, playback |
| [Color management and HDR](references/color-management/INDEX.md) | 35 | Camera RAW decoding, RCM and ACES, working color spaces, HDR, output transforms |
| [Cut page](references/cut/INDEX.md) | 44 | Assembling and trimming a program on the Cut page |
| [Edit page](references/edit/INDEX.md) | 86 | Timelines, track selection, trimming, multicamera editing |
| [Timeline effects and titles](references/timeline-effects/INDEX.md) | 35 | Transitions, titles, subtitles, compositing, speed effects |
| [Conforming and interchange](references/conforming/INDEX.md) | 20 | Importing and relinking edits, interchange format support |
| [Fusion workflows](references/fusion/INDEX.md) | 169 | Compositing, animation, tracking, paint, particles |
| [Fusion nodes and modifiers](references/fusion-nodes/INDEX.md) | 295 | Each Fusion node's inputs and parameters, and the modifiers |
| [Color grading](references/color/INDEX.md) | 112 | Grading, grade management, qualifiers, color node graphs |
| [Resolve FX](references/resolve-fx/INDEX.md) | 76 | Choosing and configuring Resolve FX effects |
| [Fairlight audio](references/fairlight/INDEX.md) | 103 | Recording, editing, mixing, routing and automation |
| [Delivery and export](references/delivery/INDEX.md) | 28 | Rendering, export, burn-in metadata, delivery packages |
| [Immersive and stereo video](references/immersive-and-stereo/INDEX.md) | 19 | Apple Immersive and stereoscopic video |
| [Integration and live grading](references/integration/INDEX.md) | 9 | DCTL, workflow integrations, transport control, Resolve Live |
| [Menu reference](references/menus/INDEX.md) | 14 | Documented menu commands |
| [Resolve 21 new features](references/resolve-21/INDEX.md) | 39 | The Photo page, AI tools, editing, color, compositing and audio additions in Resolve 21 |

Resolve 20.3 and Resolve 21 pages are kept in separate areas. See [version and scope guidance](references/reading-versioned-references.md).

## Example Queries

- "Which composite operators does the Fusion Merge node offer, and what do its inputs do?"
- "How is a DCTL `transform` function declared, and why does it need `__DEVICE__`?"
- "What do the Proxy Format settings in Blackmagic Proxy Generator control?"
- "Which panels and albums does the Resolve 21 Photo page have?"

The skill loads automatically when a request matches its scope. It can also be called by name: `/davinci-resolve` in Claude Code, `$davinci-resolve` in Codex.

## Installation

### Installation with npx

**Requirements:** [Node.js](https://nodejs.org/en/download) 22.20 or later, and [Git](https://git-scm.com/downloads).

```sh
npx skills add LevyBytes/AI-SKILL-davinci-resolve
```

The [skills CLI](https://github.com/vercel-labs/skills) prompts for the agents and for project or account installation. It sends anonymous usage data to [skills.sh](https://www.skills.sh/). Set `DISABLE_TELEMETRY=1` to disable this.

### Shared Installation

One copy of the skill is stored in a central folder and linked into each agent's skills folder, so all agents and projects use the same copy.

Links also enable and disable skills on demand, so context is optimized for each task. Agents load the name and description of every linked skill into context; linking the skills a task needs keeps that context focused.

- **Enable:** link the skill into an agent's skills folder. In Claude Code and Codex, a link in a project's `.claude/skills` or `.agents/skills` folder enables it for that project.
- **Disable:** remove the link. The skill stays in the central folder, ready to be linked again.

The examples use `D:\SKILLS` on Windows and `~/SKILLS` on Linux, stored in the environment variable `$env:SKILLS` (`$SKILLS` on Linux). Any folder and variable name can be used.

A scripted installation is available from my [skill-drafting](https://github.com/LevyBytes/AI-skill-drafting) skill, which holds agent skills to a higher standard than the [Agent Skills specification](https://agentskills.io/specification) and links one copy to all your agents to save storage space and share improvements. One command saves the variable, creates the folders, clones the skill and links it into `~/.claude/skills` and `~/.agents/skills`. A second command links it for Google Antigravity. `--skills-root` sets the folder and `--variable` sets the variable name.

<details>
<summary>Windows directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```powershell
   Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
   ```

2. Preview the plan:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-davinci-resolve --skills-root "D:\SKILLS" --variable SKILLS
   ```

3. Install the skill:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-davinci-resolve --skills-root "D:\SKILLS" --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-davinci-resolve --skills-root "D:\SKILLS" --variable SKILLS --into "$HOME\.gemini\config\skills" --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` for the Windows account:

   ```powershell
   setx SKILLS "D:\SKILLS"
   ```

2. Set `SKILLS` in the current terminal:

   ```powershell
   $env:SKILLS = "D:\SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path $env:SKILLS
   ```

4. Clone the skill:

   ```powershell
   git clone https://github.com/LevyBytes/AI-SKILL-davinci-resolve "$env:SKILLS\davinci-resolve"
   ```

5. Create the Claude Code skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
   ```

6. Link the skill for Claude Code:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.claude\skills\davinci-resolve" -Target "$env:SKILLS\davinci-resolve"
   ```

7. Create the skills folder shared by the other agents:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
   ```

8. Link the skill for the other agents:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.agents\skills\davinci-resolve" -Target "$env:SKILLS\davinci-resolve"
   ```

9. Create the Google Antigravity skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills"
   ```

10. Link the skill for Google Antigravity:

    ```powershell
    New-Item -ItemType Junction -Path "$HOME\.gemini\config\skills\davinci-resolve" -Target "$env:SKILLS\davinci-resolve"
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```powershell
  (Get-Item "$HOME\.claude\skills\davinci-resolve").Delete()
  ```

- Disable the skill in the other agents:

  ```powershell
  (Get-Item "$HOME\.agents\skills\davinci-resolve").Delete()
  ```

- Disable the skill in Google Antigravity:

  ```powershell
  (Get-Item "$HOME\.gemini\config\skills\davinci-resolve").Delete()
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

<details>
<summary>Linux directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```sh
   curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
   ```

2. Preview the plan:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-davinci-resolve --skills-root ~/SKILLS --variable SKILLS
   ```

3. Install the skill:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-davinci-resolve --skills-root ~/SKILLS --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-davinci-resolve --skills-root ~/SKILLS --variable SKILLS --into ~/.gemini/config/skills --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` in `~/.bashrc`:

   ```sh
   echo 'export SKILLS="$HOME/SKILLS"' >> ~/.bashrc
   ```

2. Set `SKILLS` in the current terminal:

   ```sh
   export SKILLS="$HOME/SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```sh
   mkdir -p "$SKILLS"
   ```

4. Clone the skill:

   ```sh
   git clone https://github.com/LevyBytes/AI-SKILL-davinci-resolve "$SKILLS/davinci-resolve"
   ```

5. Create the Claude Code skills folder:

   ```sh
   mkdir -p ~/.claude/skills
   ```

6. Link the skill for Claude Code:

   ```sh
   ln -s "$SKILLS/davinci-resolve" ~/.claude/skills/davinci-resolve
   ```

7. Create the skills folder shared by the other agents:

   ```sh
   mkdir -p ~/.agents/skills
   ```

8. Link the skill for the other agents:

   ```sh
   ln -s "$SKILLS/davinci-resolve" ~/.agents/skills/davinci-resolve
   ```

9. Create the Google Antigravity skills folder:

   ```sh
   mkdir -p ~/.gemini/config/skills
   ```

10. Link the skill for Google Antigravity:

    ```sh
    ln -s "$SKILLS/davinci-resolve" ~/.gemini/config/skills/davinci-resolve
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```sh
  rm ~/.claude/skills/davinci-resolve
  ```

- Disable the skill in the other agents:

  ```sh
  rm ~/.agents/skills/davinci-resolve
  ```

- Disable the skill in Google Antigravity:

  ```sh
  rm ~/.gemini/config/skills/davinci-resolve
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

## Supported Agents

| Agent | Skills folder |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` |
| [Google Antigravity](https://antigravity.google/docs/skills) | `~/.gemini/config/skills` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` |
| [Grok Build](https://docs.grok.com/build/agents-window/skills) (formerly Cursor) | `~/.agents/skills` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` |

## Skill Conformance

This skill meets the [Agent Skills specification](https://agentskills.io/specification), the open standard originally developed by Anthropic, and exceeds its format requirements.

## Contributing

Pull requests are accepted from approved contributors. Open an issue that describes the proposed change; the maintainer reviews the issue and the GitHub account before approval. See [CONTRIBUTING](.github/CONTRIBUTING.md). This is to deal with the unsolicited advertisements and bot spam that now permeate the GitHub community.

## Sources and License

The reference pages are interpreted from the [official documentation](https://www.blackmagicdesign.com/support/family/davinci-resolve-and-fusion). Report errors by opening an issue.

DaVinci Resolve Agent Skill is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
Copyright (c) 2026 David Levy (LevyBytes) and the DaVinci Resolve Agent Skill contributors. Required notices are in [NOTICE](NOTICE).

This skill is part of my [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library, which supports my [SAVMI](https://github.com/LevyBytes/agent-kaizen/blob/HEAD/docs/KAIZEN_SYSTEM.md) framework.
