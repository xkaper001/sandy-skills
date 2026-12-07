# Sandy Skills

Maintainer-curated skills for **authorised** penetration testing, one plugin per tool. Every skill is a standard [Agent Skills](https://agentskills.io/specification) folder (`SKILL.md`), so the same commit installs in Sandy, Claude Code, Codex, and any agent `npx skills` supports.

| Plugin | Risk | Tools | Skills |
|---|---|---|---|
| `core` | passive | any | scope-check, evidence-review, finding-writeup |
| `nmap` | active | nmap ≥ 7.80 | nmap-scan-planning, nmap-xml-triage, nmap-nse-selection |
| `whatweb` | active | whatweb ≥ 0.5 | whatweb-fingerprinting, whatweb-results-triage |

## Install

```bash
# Sandy: automatic. Sandy installs the plugin for every tool it detects on the tools host.

# Any agent, through the open skills CLI
npx skills add OWNER/sandy-skills                         # pick interactively
npx skills add OWNER/sandy-skills --skill nmap-xml-triage -a claude-code

# Claude Code
/plugin marketplace add OWNER/sandy-skills
/plugin install nmap@sandy

# Codex
codex plugin marketplace add OWNER/sandy-skills
codex plugin add nmap@sandy
```

Browse everything at the skills website (`siteUrl` in `sandy.registry.yaml`, planned as `skills.<sandy-domain>`).

## Layout

```
sandy.registry.yaml                 marketplace name, repo, website URL   (hand-written)
plugins/<tool>/sandy.plugin.yaml    plugin version, tools, risk          (hand-written)
plugins/<tool>/skills/<skill>/      SKILL.md + references/               (hand-written)

.claude-plugin/marketplace.json     Claude Code + npx skills             (generated)
.agents/plugins/marketplace.json    Codex                                (generated)
plugins/<tool>/plugin.json          portable / Codex manifest            (generated)
plugins/<tool>/.claude-plugin/plugin.json   Claude Code manifest         (generated)
dist/index.json(.sig)               signed Sandy registry index          (release only)
dist/site/                          website, serves index.json too       (release only)
```

## Adding or changing a skill

1. Create `plugins/<tool>/skills/<skill-name>/SKILL.md`. The folder name is the skill name: lowercase, digits and single hyphens.
2. Frontmatter needs `name`, `description` (say what it does **and** "Use when …"), `license`, and `metadata` with `sandy.plugin`, `sandy.risk` (`passive`, `active` or `intrusive`) and `sandy.tools`.
3. Start the body with the standard `## Authorised use` section (copy it from any skill; `tools/lint.ts` holds the canonical text).
4. Bump `version` in the plugin's `sandy.plugin.yaml` (patch for wording, minor for new skills, major for renames/removals).
5. Run `bun run build && bun run lint && bun test`, and commit the generated files.

New tool? Copy `plugins/whatweb/`, change `sandy.plugin.yaml`, and make sure the tool `id` matches Sandy's catalog id so Sandy can map it to the host inventory.

## Content rules (enforced by `tools/lint.ts`)

- Markdown only: no `scripts/`, binaries, executables or symlinks in v1.
- No exploit payloads, credentials or tokens.
- Example IPs come from documentation ranges (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24, or private ranges); example domains are `example.com` / `example.net`.
- `allowed-tools` may not pre-approve shell access for active or intrusive skills.
- A plugin's `risk` is at least as high as its riskiest skill.
- PRs must bump the version of any plugin whose files changed.

## Releases and signing

On every push to `main`, `.github/workflows/release.yml`:

1. tags each plugin version that has no tag yet (`nmap@0.2.0`),
2. builds `dist/index.json`, listing every file with its SHA-256 and the tag it is served from,
3. signs it with Ed25519 (`SANDY_INDEX_SIGNING_KEY`, held in the protected `release` environment) and adds a GitHub artifact attestation,
4. builds the website and deploys it, with `index.json` and `index.json.sig` at the site root, to GitHub Pages.

Sandy verifies the signature against a pinned public key, then checks each downloaded file's hash.

### One-time setup

```bash
bun tools/sign.ts keygen ./keys     # prints the public key to pin in Sandy
# store keys/signing.key as the SANDY_INDEX_SIGNING_KEY secret in the "release" environment, then delete it
```

Then set `repo`, `owner`, `siteUrl` and `rawBase` in `sandy.registry.yaml`, replace `OWNER` in `.github/CODEOWNERS`, enable GitHub Pages (source: GitHub Actions) with your custom domain, and point the domain's DNS at GitHub Pages.

## Checks

| Command | What it checks |
|---|---|
| `bun run lint` | Agent Skills spec + offsec content policy |
| `bun run check` | generated manifests are committed and current |
| `bun test` | lint rules, index hashes, signing, website output |
| CI `validate.yml` | the above, plus `claude plugin validate`, `npx skills add --list`, and a Codex marketplace load |

## Licence

Apache-2.0. See [SECURITY.md](SECURITY.md) for disclosure and takedown requests.
