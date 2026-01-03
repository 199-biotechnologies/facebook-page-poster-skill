# Facebook Page Photo Poster

A Claude Code skill for automated Facebook Page photo posting with AI-generated Gen Z-style captions.

## Features

- AI-powered image analysis using Claude's vision capabilities
- Gen Z-style caption generation with appropriate emojis and hashtags
- Scheduling support (immediate, delayed, or background posting)
- Configurable audience targeting and tone guidelines
- Post logging and tracking

## Prerequisites

- [Claude Code CLI](https://claude.com/claude-code) installed
- Playwright browser automation plugin enabled
- Facebook logged in via browser session
- Photos ready to post

## Installation

1. Copy `facebook-post.md` to your Claude Code commands directory:
   ```bash
   cp facebook-post.md ~/.claude/commands/
   ```

2. Copy `audience-template.md` to your project and customize it:
   ```bash
   cp audience-template.md ~/your-project/facebook-audience.md
   ```

3. Update the path in `facebook-post.md` to point to your audience config file.

## Usage

```bash
# In Claude Code CLI
/facebook-post "Your Facebook Page Name"
```

Then follow the interactive prompts to:
1. Select photo folder
2. Choose number of photos to post
3. Set start time
4. Pick scheduling option

## Configuration

Edit `audience-template.md` to customize:
- Target audience demographics
- Caption tone and style
- Emoji preferences
- Posting schedule guidelines

## Files

- `facebook-post.md` - Main skill definition
- `audience-template.md` - Audience and caption guidelines template

## License

MIT
