# claude-config

Shared Claude Code skills, plugins, and configuration for the Exceeds AI org.

## Skills

### architecture-diagram

Create professional, dark-themed architecture diagrams as standalone HTML files with SVG graphics. Based on [Cocoon AI's architecture-diagram-generator](https://github.com/Cocoon-AI/architecture-diagram-generator).

**Usage in Claude Code:**
```
/architecture-diagram
```

Or describe your system and ask Claude to create an architecture diagram.

## Installation

### Claude Code CLI (local)

Symlink or copy the skills into your global Claude skills directory:

```bash
# Clone this repo
git clone https://github.com/Exceeds-AI/claude-config.git ~/claude-config

# Symlink skills
ln -s ~/claude-config/skills/architecture-diagram ~/.claude/skills/architecture-diagram
```

### claude.ai (cloud)

1. Download the zip from [Releases](https://github.com/Exceeds-AI/claude-config/releases) or create one:
   ```bash
   cd skills && zip -r architecture-diagram.zip architecture-diagram/
   ```
2. Go to **claude.ai > Settings > Capabilities > Skills**
3. Click **+ Add** and upload the zip

### Organization-wide (claude.ai)

Upload the skill zip to an **Organization Project's Knowledge** section to make it available to all org members.
