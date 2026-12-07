# FAQ

**Are my files really never uploaded?**
Right. Every tool runs in the app on your device. There is no ToolCrate server. The source is public under the Business Source License 1.1 precisely so this is verifiable: https://github.com/appcules/toolcrate

**Does it work offline?**
Yes — fully. After installation, no network is used at all.

**Is it really free?**
Yes. ToolCrate is a free product from Appcules, and the source is public under the Business Source License 1.1 (versions v0.4.0 and earlier remain MIT).

**Which platforms are supported?**
Windows, macOS, and Linux (Debian/Ubuntu .deb, Fedora/RHEL .rpm). The same tools also run as a static web app served locally.

**Why does my OS warn me about an "unknown developer"?**
The installers are not yet code-signed/notarized. The warnings are about the missing certificate, not about the app. See the [[Installation Guide]] for the exact click-through. Signing is planned as the product grows.

**I found a bug / I want a tool that doesn't exist yet.**
Open an issue with the Bug report or Feature request template: https://github.com/appcules/toolcrate/issues — or start a [Discussion](https://github.com/appcules/toolcrate/discussions). The roadmap is driven by what people actually ask for.

**Can I add my own tool?**
Yes — a tool is a single `ToolRegistry.register({...})` call. See `ADDING_TOOLS.md` in the repo.