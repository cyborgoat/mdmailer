---
name: mdmailer
description: Set up mdmailer in a source checkout or email project, configure branding in mdmailer.config.json, and draft, preview, or export Markdown emails as HTML, EML, or PNG.
---

# mdmailer

Use this skill in a fresh workspace or an existing email project. Use the audience, message, language, branding, and output formats the user provides. Draft with the starter branding when the user has no brand assets.

## Set up mdmailer automatically

**Set up mdmailer for the user before drafting, previewing, or exporting.** Start with the checks below and complete any missing setup yourself. Reuse what is available, apply the supplied branding, and continue through the requested preview or export. Request approval only for a specific action that requires it in the current environment.

1. Check `node --version` and `npm --version`. mdmailer requires Node.js 24 or later. If Node.js or npm is missing or Node.js is too old, activate a compatible runtime through an available version manager. If a compatible version is missing, use the manager to install one when authorized, then recheck both commands. If you cannot provision the runtime, report the specific blocker.
2. In a source checkout, reuse installed workspace dependencies if available. Otherwise run `npm ci` from the repository root. Run `npm run build` there if the CLI is missing or needs to be rebuilt from the current source. Run the built CLI from `packages/cli` so starter templates and their images resolve from the expected directory:

   ```sh
   cd packages/cli
   node dist/cli.js --help
   ```

3. In a standalone email project, run from the project directory. Reuse a working local or global CLI if available. If neither is available, run the command below yourself. `npm exec` fetches the published `@goatcheese/mdmailer` package into its cache and runs it without a separate installation step.

   ```sh
   npm exec --yes --package=@goatcheese/mdmailer -- mdmailer --help
   ```

   Use the same CLI invocation for setup, preview, and export. If the user supplied no project and the current folder is for other work, create a dedicated email folder. If no config applies, run `npm exec --yes --package=@goatcheese/mdmailer -- mdmailer init` with terminal allocation disabled to scaffold the current directory. Substitute the working local or global CLI if you found one.
4. Check that Chrome can run in the current environment. Follow the [browser setup](#browser-setup) if an export fails to launch Chrome.

## Manual setup

Use these steps when the user asks for manual setup instructions. Start by installing Node.js 24 or later with npm, then confirm both are available with `node --version` and `npm --version`.

### From a source checkout

1. From the repository root, install the workspace dependencies and build the CLI.

   ```sh
   npm ci
   npm run build
   cd packages/cli
   ```

2. Edit `mdmailer.config.json` in that directory using the [branding example](#configure-branding). Keep the logo files it references or update the paths to your own assets.
3. From `packages/cli`, export the starter newsletter to verify the setup. The command writes HTML, EML, and PNG to `emails/`.

   ```sh
   node dist/cli.js templates/news.md --config mdmailer.config.json --output emails
   ```

### From the published package

1. In the directory where you keep your email projects, install the CLI and run the setup wizard in an interactive terminal.

   ```sh
   npm install @goatcheese/mdmailer
   npx mdmailer init
   ```

2. Enter `team-mail` as the project name and select a theme. Edit `team-mail/mdmailer.config.json` using the [branding example](#configure-branding) and replace the placeholder logo at `team-mail/assets/logo.svg`.
3. Enter the project directory and export the starter newsletter.

   ```sh
   cd team-mail
   npx mdmailer templates/news.md --output emails
   ```

## Browser setup

Every export format needs headless Chrome. mdmailer looks for Puppeteer's Chrome and then a system Chrome or Chromium before attempting a download. If the browser is installed in a custom location, set `PUPPETEER_EXECUTABLE_PATH` to the executable's absolute path before running mdmailer. If Chrome cannot launch, check that the executable can run in the current environment. If the download fails, check network access and Puppeteer's download settings or use an installed browser.

## Configure branding

In a source checkout, edit `packages/cli/mdmailer.config.json` for shared checkout branding. To keep branding local to one email project, create that project's own `mdmailer.config.json`. The CLI checks `--config <file>`, the current directory's `mdmailer.config.json`, then `~/.mdmailer/mdmailer.config.json`. From `packages/cli`, use `--config mdmailer.config.json` to select the checkout config explicitly:

```sh
node dist/cli.js preview templates/news.md --config mdmailer.config.json
```

Use this structure when creating or editing the config. Update the example values with your branding and place the referenced logo beside the config under `assets/`, or point `logoUrl` at an HTTPS image.

```json
{
  "organization": {
    "name": "Your Organization",
    "logoUrl": "assets/logo.svg"
  },
  "theme": {
    "primaryColor": "#1A73E8",
    "footerText": "© 2026 {{organization}}",
    "tagline": "Your tagline",
    "preset": "classic"
  }
}
```

- Supply `organization.name`, `organization.logoUrl`, `theme.primaryColor`, and `theme.footerText`. The footer replaces `{{organization}}` with the organization name. `theme.primaryColor` sets the `classic` accent.
- Set `theme.preset` to `classic`, `navy-gold`, or `forest-cream`. Remove `theme` from the starter draft to let the config choose the default. Use `organization.logoUrlOnDark` for an optional logo on contrast themes.
- Optional footer settings include `theme.social` (an array of `{ "label": "Website", "url": "https://example.com" }` objects), `theme.address`, and `theme.unsubscribeUrl`. `theme.fontFamily` accepts a font stack, and `theme.contentWidth` accepts a positive width in pixels.
- Resolve both logo paths relative to the config file. Resolve Markdown images and host photos from the directory where the CLI runs. Check that local assets exist and hosted assets are reachable.
- Reuse the selected config and apply the branding details the user supplied. Keep existing branding when the request leaves it unspecified. Use the same `--config` for preview and export when selecting a file explicitly.

## Draft and export

1. Edit the user's draft if one exists, or use the matching starter as a reference and save a new Markdown draft. English starter filenames use `<type>.md` and Chinese filenames use `<type>.zh.md`. Use the user's content and images in the finished draft.
2. If the user wants to review changes live, start a preview with the draft path and share the local URL. The preview refreshes on Markdown and config saves and supports **Desktop** and **Mobile** views.

   ```sh
   npm exec --yes --package=@goatcheese/mdmailer -- mdmailer preview update.md
   ```

3. Export the requested formats and use the same config and theme as the preview. For a general request to create an email, export HTML, EML, and PNG to `emails/`.

   ```sh
   npm exec --yes --package=@goatcheese/mdmailer -- mdmailer update.md --output emails
   ```

See the CLI reference for template fields and configuration examples. [English](https://github.com/cyborgoat/mdmailer/blob/main/packages/cli/README.md) · [简体中文](https://github.com/cyborgoat/mdmailer/blob/main/packages/cli/README.zh-CN.md)

## Authoring rules

- Frontmatter requires `type` (`news`, `notification`, `meeting`, `event`, `invitation`, `webinar`) and `lang` (`en` or `zh`). `lang` only changes built-in labels; write the content in the requested language.
- Themes: `classic`, `navy-gold`, `forest-cream`; any type can use any theme. If `theme:` is omitted, the config's `theme.preset` applies, then `classic`. `--theme <preset>` overrides for one run.
- Quote clock times and hex colors; prefer ISO dates (`2026-10-15`).
- Notifications use `headline` and `banner`. Meetings, events, invitations, and webinars use `startsAt`, `time`, `location`, `hosts`, and `agenda`, plus `joinUrl` (or `rsvpUrl` for invitations).
- Hosts: `name`, `role` (job title), `bio` (experience), `photo`.
- Old type names are rejected: `release-notes`/`digest` → `news`, `announcement` → `notification`, `workshop` → `meeting`.

## Verify

- When checking a fresh source checkout, export the starter to a temporary folder. From `packages/cli`, run:

  ```sh
  mdmailer_check_dir=$(mktemp -d)
  node dist/cli.js templates/news.md --config mdmailer.config.json --output "$mdmailer_check_dir"
  ls "$mdmailer_check_dir"
  ```

- `--output <folder>` is required (`--output .` for the current directory). All of `.html`, `.eml`, `.png` are written by default; `--format html,eml,png` picks a subset and leaves other existing files alone.
- Confirm the output files exist and check the content, including the QR codes above the footer. Folder mode processes `.md` files in filename order and stops at the first error, leaving earlier outputs in place.
- Return the output paths. The EML is for the user to open, address, and send manually.
