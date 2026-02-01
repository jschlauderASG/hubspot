# HubSpot Website Integration

This repo is set up to connect to a HubSpot CMS portal so you can
fetch, edit, and sync website assets from this environment.

## Prerequisites

- Node.js 18+ (for the HubSpot CLI)
- A HubSpot private app token with CMS access

## Setup

1. Install the HubSpot CLI:

   ```bash
   npm install -g @hubspot/cli
   ```

2. Create a local config file (kept out of git):

   ```bash
   cp hubspot.config.sample.yml hubspot.config.yml
   ```

3. Edit `hubspot.config.yml` and fill in:
   - `portalId` for your HubSpot portal
   - `personalAccessKey` using your private app token

## Sync your website assets

Use these commands after you know the remote folder/theme you want to
edit. Replace the placeholders with your actual paths.

```bash
# Fetch existing files from HubSpot to local
hs fetch "REMOTE_PATH" "src/REMOTE_PATH"

# Watch local changes and sync to HubSpot
hs watch "src/REMOTE_PATH" "REMOTE_PATH"

# One-off upload (optional)
hs upload "src/REMOTE_PATH" "REMOTE_PATH"
```

## Next steps

Share your HubSpot portal ID and the remote folder/theme you want to
work on, and I can wire up the fetch/watch commands for you.
