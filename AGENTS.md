# Developing the plugin marketplace

Read [CLAUDE.md](CLAUDE.md) for the existing Claude catalog conventions. This repository also
ships `.agents/plugins/marketplace.json`, the Codex catalog named `jdinkla-codex-marketplace`.

Keep the two catalog names stable and apply each host's schema to its own file. Codex entries
use remote source descriptors for separately hosted factories; do not copy their code here.
Only add a Codex entry after the referenced plugin has a `.codex-plugin/plugin.json` manifest
and adapted runtime instructions. Include installation/authentication policies and category.
Validate JSON and the plugin package; Claude validation does not validate the Codex catalog.
