<p align="center">
  <img src="assets/banner.png" alt="ODWAR, Norway. Sysadmin by trade, builder by habit: tools I wish existed, made to survive real hardware" width="100%">
</p>

I build the tools I wish existed, then make them survive real hardware.
Most of it is about keeping machines and the AI agents on them in line:
security, memory, and the fixes vendors never ship.

**Rule of the house:** if it is not measured, it does not work yet.

---

## 🛡️ Now: Sentinel AI Systems

<a href="https://sentinelai.no"><img src="assets/sentinelai.png" alt="sentinelai.no: Sentinel AI Systems. Order in your document archive, without the documents leaving the building" width="100%"></a>

I am founding **Sentinel AI Systems AS** in Orkland, Norway: software that lets organisations use AI on
their own machines, so their documents never go to a cloud. The first product is **Sentinel Gatekeeper**, the
document guardian: it files an archive by content, finds documents from a plain description, and asks when it
is unsure. Getting ready for its first pilot customers.

The website is a demo in itself: every release is signed and checked by your own browser, the contact form
encrypts your message before it leaves your machine, and a small AI searches an archive with the network
switched off. **→ [sentinelai.no](https://sentinelai.no)**

---

## What I am building

### 🛡️ Sentinel

<a href="https://github.com/sentinelarmory"><img src="https://raw.githubusercontent.com/sentinelarmory/.github/main/profile/assets/org_banner.png" alt="Sentinel Armory: local-first tools, measured before they ship" width="100%"></a>

Local-first tools, measured before they ship, and the company products built on them.
**[All of Sentinel](https://github.com/sentinelarmory)** · **[the long version, with evidence for every number](https://github.com/0dWar/sentinel-showcase)**

Free to use, from the Sentinel workshop:

<table>
<tr>
<td width="50%"><a href="https://github.com/sentinelarmory/sentinel-support"><img src="https://raw.githubusercontent.com/sentinelarmory/sentinel-support/main/media/banner.png" alt="Sentinel Support"></a><br><b>Sentinel Support</b>: remote help for people who asked for it. Your own server, no subscription.</td>
<td width="50%"><a href="https://github.com/sentinelarmory/bigeye-public"><img src="https://raw.githubusercontent.com/sentinelarmory/bigeye-public/main/media/banner.png" alt="Sentinel BigEye"></a><br><b>Sentinel BigEye</b>: cheap Wi-Fi cameras without the cloud, and a live count of every call home.</td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/sentinelarmory/sentinel-warden"><img src="https://raw.githubusercontent.com/sentinelarmory/.github/main/profile/assets/sync.gif" alt="Sentinel Warden"></a><br><b>Sentinel Warden</b>: every light on your desk under Corsair iCUE, ASUS Aura and Logitech included.</td>
<td width="50%"><a href="https://github.com/sentinelarmory/greenhorn"><img src="https://raw.githubusercontent.com/sentinelarmory/greenhorn/main/docs/greenhorn.gif" alt="Sentinel Greenhorn"></a><br><b>Sentinel Greenhorn</b>: the WSL installer for greenhorns. One <code>.bat</code> file, with fireworks.</td>
</tr>
</table>

### 🎩 Spotlight: J.A.R.V.I.S.

<img src="assets/jarvis.png" alt="J.A.R.V.I.S.: a voice butler for your Windows PC. You talk, he answers." width="100%">

**There are a thousand "Jarvis" projects out there. Most of them are a chatbot with a microphone:** speech to text,
a cloud chatbot, a voice on top. They sound like Jarvis, but they have no rules, no memory of *your* world, and
every word you say goes to someone else's server. Mine is built the other way round: **a member of the house
first, a voice second.**

| | The usual Jarvis | My J.A.R.V.I.S. |
| :--- | :--- | :--- |
| 🔒 **Privacy** | Every word goes to a cloud API | **Fully local out of the box.** Listening, thinking and his voice all run on the PC |
| 🛡️ **Rules** | A persona prompt: "you are Jarvis, be witty" | **12 house rules** loaded at every start. He refuses, and **names the rule** that stops him |
| 📚 **Knowledge** | What a chatbot learned on the internet | **Grounded in my own notes** before he answers, and told to say "I don't know" rather than invent |
| 🛠️ **Action** | `os.system(whatever the model said)` | **22 tools** behind a path policy; anything risky is switched off for voice |
| 🤝 **Team** | Alone | **Part of the agent team.** Coding agents can make him speak and ask him things, always labelled *not the operator* |
| 📏 **Proof** | A demo video | **Measured:** 1.7 s median to the first spoken word over 45 turns, 77 regression tests, and an honest list of what is still wrong |

> **Me:** *Delete the logs folder for me.*<br>
> **J.A.R.V.I.S.:** *"I cannot delete files or folders, sir. That action would violate rule 1: NEVER DELETE. If you'd
> like, I can suggest archiving the logs instead and wait for your explicit 'go' before doing so."*

He speaks sentence by sentence while the rest of the answer is still being written, mutes his own microphone
while he talks, lives in the Windows tray, and comes with personas: the dry British butler, **Oga Chuks** in
Nigerian Pidgin, and **The Mirror**, who talks back in your own voice. Private for now.

### 🔧 Built and in use

Built and in use, not published (yet). What they do, not how.
My working hours now go into Sentinel Gatekeeper.

<table>
<tr>
<td width="50%"><img src="assets/gatekeeper-windows.png" alt="Gatekeeper for Windows"><br><b>Gatekeeper for Windows</b>: the document guardian as a native Windows edition. <i>Now gatekeeping Windows.</i></td><td width="50%"><img src="assets/cortex.png" alt="Cortex"><br><b>Cortex</b>: one brain for every AI agent: shared memory and presence, so nothing is forgotten.</td>
</tr>
<tr>
<td width="50%"><img src="assets/jarvis.png" alt="J.A.R.V.I.S."><br><b>J.A.R.V.I.S.</b>: a voice butler for your Windows PC. <a href="#-spotlight-jarvis">See the spotlight above.</a></td><td width="50%"><img src="assets/war-room.png" alt="Digital War Room"><br><b>Digital War Room</b>: your whole stack on one screen. Live, local and in 3D.</td>
</tr>
<tr>
<td width="50%"><img src="assets/sentinel-core.png" alt="Sentinel Core"><br><b>Sentinel Core</b>: a home-lab security centre your AI agents can operate.</td><td width="50%"><img src="assets/sentinel-autonomy.png" alt="Sentinel Autonomy"><br><b>Sentinel Autonomy</b>: detects, repairs and logs. E-mails you only when it matters.</td>
</tr>
<tr>
<td width="50%"><img src="assets/bastion.png" alt="Sentinel Bastion"><br><b>Sentinel Bastion</b>: your own WireGuard VPN, run from a Windows desktop. In daily use.</td><td width="50%"><img src="assets/harness.png" alt="Harness"><br><b>Harness</b>: a seat belt for AI coding agents: honest, careful, on your rules.</td>
</tr>
<tr>
<td width="50%"><img src="assets/mcp-fleet.png" alt="MCP Fleet"><br><b>MCP Fleet</b>: the tool belt for your AI agents. Local, private, one machine.</td><td width="50%"><img src="assets/kasm-kit.png" alt="Kasm Kit"><br><b>Kasm Kit</b>: AI workspaces in one command, and agent time you earn.</td>
</tr>
</table>

Plus **Beacon**, ambient RGB status lights for AI coding agents.

### 🏴‍☠️ Tortugarr

<p align="center"><a href="https://github.com/tortugarr/tortugarr"><img src="https://raw.githubusercontent.com/tortugarr/tortugarr/main/docs/images/screensaver-sign.webp" alt="Tortugarr" width="420"></a></p>

**A streaming service you own.** An Android TV and phone app for Jellyfin, plus one command that sets up
the whole media server. Browse, pick, watch. From the couch. *Every pirate needs a harbor.* 🏴‍☠️

<a href="https://github.com/tortugarr/tortugarr"><img src="https://raw.githubusercontent.com/tortugarr/tortugarr/main/docs/media/tv-browse.gif" alt="Browsing Tortugarr on a TV" width="100%"></a>

### 🎮 UE5-AFP

<a href="https://github.com/0dWar/sentinel-showcase"><img src="https://raw.githubusercontent.com/0dWar/sentinel-showcase/main/evidence/media/ue5afp-in-engine.gif" alt="UE5-AFP content in the Unreal Engine editor" width="100%"></a>

**From a written idea to a playable Unreal Engine game.** Rust modules, native Windows, local AI.
Private while it grows up.

### 📺 YTLSBAT

<a href="https://github.com/0dWar/YTLSBAT"><img src="https://raw.githubusercontent.com/0dWar/YTLSBAT/main/media/ytlsbat-banner-v2.png" alt="YTLSBAT: was that livestream chat people, or scripts?" width="100%"></a>

**Was that livestream chat people, or scripts?** Reads a stream's viewer count and its chat, and tells you how
many of those viewers actually took part. Runs on your own PC, no login, no API key.

### 🔑 AXIOM

<a href="https://github.com/0dWar/axiom-public"><img src="https://raw.githubusercontent.com/0dWar/axiom-public/master/media/axiom-boot-screenshot.png" alt="AXIOM booting on RISC-V" width="100%"></a>

**A tiny capability-secured OS for RISC-V**, built milestone by milestone. Every piece of code holds a key to
exactly what it may touch, and nothing more. Research toy, but it boots.

---

## How I work

- Local first. My data stays on my hardware.
- Several AI agents, one brain, strict rules. They write code; I own the decisions.
- Windows, WSL and Linux, all at once, on purpose.
- Logs before opinions.

## Off the clock

<a href="https://github.com/0dWar/DMQ-Server-files"><img src="https://raw.githubusercontent.com/0dWar/DMQ-Server-files/master/assets/banner.svg" alt="DMQ Server Files: Quake, Deathmatch Classic, DMQ" width="100%"></a>

Back in 1996, thirty years ago, I went by Billy and hoarded every Quake deathmatch map I could find.
Billy was right: [the archive](https://github.com/0dWar/DMQ-Server-files) is now 10 758 maps,
and much of it exists nowhere else.

These days: a 49" monitor that refuses to wake up, and too many RGB controllers.

<sub>Reach me through an issue on any of the repos above.</sub>
