# QuickStage for Claude Code

AI virtual staging for real-estate listing photos, inside Claude Code. The plugin connects Claude Code to the hosted QuickStage server at `https://www.quickstage.io/api/mcp` and adds skills that walk you through choosing photos, room types and styles, staging them with your existing QuickStage credits, checking results, QuickFix corrections, Curb Appeal and Twilight exteriors, and MLS-sized exports with a Virtually Staged or Digitally Altered label.

## What you need

- Claude Code
- A QuickStage email with staging credits or an active QuickStage subscription. The plugin uses the same staging credits and QuickFix balance as the website; it can't buy credits or change plans.
- Each photo as a direct HTTPS link that returns the image itself (JPEG, PNG or WebP), with no login or redirect. Signed links work. Local files can't be sent to QuickStage from Claude Code; upload those on quickstage.io instead.

## Install

```sh
claude plugin marketplace add aviq777/quickstage-virtual-staging
claude plugin install quickstage@quickstage
```

## Sign in

Start Claude Code, run `/mcp`, choose `plugin:quickstage:quickstage` and authenticate. A browser window asks for your QuickStage email and the 6-digit code QuickStage emails you. From a shell you can run `claude mcp login plugin:quickstage:quickstage` instead. Claude never needs the code in chat.

## Use

- Ask in plain words: "Stage these two empty bedrooms in Scandinavian style: <links>", or run `/quickstage:stage-property-photo <links>`.
- Exteriors: "Make this front photo a twilight shot: <link>". The same skill handles it.
- Balances: `/quickstage:balance`.

Claude checks your balance, shows one plan (photos, room types, styles, credits) and starts nothing until you approve it. Each photo uses one staging credit as reported by QuickStage. Staging and QuickFix tools still ask permission before running.

## Skills

| Skill | What it does |
| :- | :- |
| `stage-property-photo` | The full workflow for interiors and exteriors: balance, photos, room type and style, one approved plan, jobs, results, QuickFix, MLS export, and the exterior caveats to check before and after |
| `balance` | Slash command that shows your QuickStage email, staging credits and QuickFix balance |

The `stage-property-photo` skill is generated from the ChatGPT plugin's skill and must not be edited by hand.

## Good to know

- Results are AI-generated. Compare each one with the original and disclose virtual staging as your listing rules require. QuickStage doesn't certify MLS compliance or publish listings.
- Curb Appeal and Twilight can change plantings, lawn, sky, lighting, trim and fence details, and even walkways, driveways, paving edges, windows and window grids. QuickFix works only on interior furnishings.
- Photos you stage are sent to QuickStage and its image-processing providers. Privacy: https://www.quickstage.io/privacy. Support: https://www.quickstage.io/support. Terms: https://www.quickstage.io/terms.
