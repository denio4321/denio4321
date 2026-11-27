### Hi, I'm Denio

I build tools for Habbo and for people who write code for Habbo: packet tooling, client extensions, launchers and
bots. I publish them under [deniolabs](https://deniolabs.dev).

Most of my work sits between the game client and the server. I read how a client is put together, find stable places
to hook into it, and turn that into something other developers can build on.

---

### Habbui

**[Habbui](https://github.com/denio4321/habbui)** · [habbui.deniolabs.dev](https://habbui.deniolabs.dev)

An SDK for building extensions for the new Habbo HTML5 client. The client is the old AIR client transpiled to
JavaScript and rendered with Pixi v8, and Habbui runs inside it:

- **Packets.** Reads and edits traffic before the client's RC4 encryption and before incoming messages are parsed.
  Same API as G-Node (`Extension`, `HPacket`, `HMessage`), so existing G-Earth extensions port by changing the import.
  The packet log uses the G-Earth format, with the exact structure the client reads instead of a guess.
- **Room.** Lists the furni and avatars being drawn and attaches Pixi graphics, images, HTML or panels to them. They
  follow the camera and the zoom.
- **UI.** Draggable, resizable panels and labels pinned to objects, on top of any Pixi v8 app.
- **Studio.** A Chrome extension in the spirit of G-Earth (packet logger, injector, room inspector) where modules are
  turned on and off at runtime and clean up after themselves.

The client's internal names are obfuscated and change with every build, so Habbui never depends on them. It finds
what it needs through the public names that survive and by reading the shape of the client's own code.

---

### Stack

**Habbui**

| | |
| --- | --- |
| Language | TypeScript, no runtime dependencies |
| Rendering | Pixi v8 (WebGL / WebGPU), Shadow DOM for the HTML layer |
| Build | esbuild (ESM with subpath exports + IIFE build), `tsc` for types |
| Tests | `node:test` |
| Distribution | npm, Chrome extension (Manifest V3, `MAIN` world), userscripts |
| Infra | GitHub Actions (CI and Pages), GitHub Pages, Cloudflare DNS |

**Everything else**

| | |
| --- | --- |
| Languages | TypeScript / JavaScript, Rust, Python, C#, Java, ActionScript |
| Habbo | G-Earth and its extension APIs (G-Node, G-Python), Flash/AIR and HTML5 clients, Habbo protocol |
| Apps | Node.js services and bots, .NET desktop launchers, browser extensions |
| Infra | Cloudflare (DNS, R2), GitHub Actions |

---

If something I make is useful to you: [ko-fi.com/denio4321](https://ko-fi.com/denio4321)
