<p align="center">
  <img src="logo/light.svg" alt="Aurelia" width="200">
</p>

<h1 align="center">Aurelia</h1>

<p align="center">
  <strong>AI-powered concierge desk for the world’s most exclusive hotels.</strong><br>
  Humans stay in the loop. Guests stay in the magic.
</p>

<p align="center">
  <em>Interactive product prototype · case study for Enter</em>
</p>

---

## What this is

**Aurelia** is a take-home product concept: a concierge **command center** where AI does the legwork—holds, provider follow-ups, draft messages—while the human concierge **decides what goes out**. Nothing is booked and nothing is sent without them.

This repository is a **self-contained, clickable prototype** (no install, no backend). It tells one end-to-end story in depth—the **Hartwells**—and lets you jump across edge cases from a built-in scenario picker.

**Built by [Matheus Martins](https://github.com/mtzu) (Mati)** as a design & product case for **Enter**.

---

## Quick start

```bash
# Clone, then open in any browser
open index.html
```

Or serve locally if you prefer:

```bash
python3 -m http.server 8080
# → http://localhost:8080
```

On the login screen, **any password continues**—it’s a visual state, not real auth.

**Concepts & decision** (wireframes + rationale): [`/concepts-decision/`](concepts-decision/) — e.g. `http://localhost:8080/concepts-decision/` when serving locally.

---

## The story you’re walking through

**Guests:** James & Eleanor Hartwell · VIP · arriving Friday · 4 nights  
**Moment:** Sunday sunset cruise—private (€1,400, over budget) vs shared (€700)  
**Concierge:** Camille at the desk  
**AI:** Aurelia places holds, chases the spa, drafts copy, schedules nudges

The flow is intentionally split into three beats:

| Step | Name | What you feel |
|------|------|----------------|
| **1** | **Discover** | Aurelia surfaces *what needs you*—options, risks, drafts—not a wall of tasks. |
| **2** | **Intervene** | You add context (anniversary, preferences), edit or rework the draft, then **send and hand back**. |
| **3** | **Continue** | Aurelia runs the playbook; you only return when guests reply, holds slip, or providers fail. |

Use the **Prototype** bar at the bottom to switch steps, flip between **Desk** and **Guest app**, and try **Desktop / Mobile** layouts.

---

## Prototype controls

The floating dock is your remote control:

- **1 · Discover / 2 · Intervene / 3 · Continue** — main narrative steps  
- **Desk / Guest app** — same state, two surfaces (concierge vs in-stay phone UI)  
- **Scenario menu** (`Main flow ▾`) — branch without breaking the illusion:

  - **Guest replies** — authorize €1,400, pick €700, or ask something else  
  - **Provider replies** — spa confirms (cruise still pending, or spa + cruise both booked)  
  - **Inconveniences** — no reply, hotel covers overage, provider releases the cruise, spa clash  
  - **States** — empty queue, Aurelia working, hold expired, stale draft, offline send  

**Restart** resets the case; collapse **−** tucks the dock away for screenshots.

---

## What we’re exploring (product ideas)

- **Triage, not tickets** — queue grouped as *Needs you*, *Waiting on others*, *Handled by Aurelia*  
- **Recommendations with teeth** — “Aurelia’s pick” on the private cruise, with explicit tradeoffs (budget, privacy, authorization)  
- **Human send gate** — drafts are visible, editable, re-workable; only the concierge ships to guests  
- **Profile-aware drafting** — notes (e.g. 10th anniversary) reshape the message and the recommendation  
- **Time-aware automation** — extend hold Wed, flag missing reply Thu, release Thu 18:00—surfaced as a timeline, not black box  
- **Guest parity** — guest app reflects desk state: message, authorize flow, stay tab, nothing booked until they choose  

---

## Design & craft notes

- **Type:** Noto Serif + Geist  
- **Theme:** Light / dark (header control), respects `prefers-reduced-motion`  
- **Motion:** Lottie wordmark on login & logo hover (`logo/`)  
- **A11y:** Skip link, live regions, focus traps in drawers, semantic structure  
- **Form factor:** Responsive desk; optional phone chrome for mobile desk + full guest app  

Assets live under `logo/` (`light.svg`, `dark.svg`, symbol variants).

---

## Scope & honesty

This is a **prototype**, not production software:

- No real AI, PMS, or messaging—states are scripted  
- Nav tabs *Guests / Arrivals / Providers* are shell only; **Desk** + Hartwell case carry the demo  
- Login and provider edges are **design states** to discuss behavior, not security claims  

Hero photography on the login screen: [Planet Volumes](https://unsplash.com) (Unsplash).

---

## Repo layout

```
aurelia/
├── index.html      # entire experience (HTML, CSS, JS)
├── concepts-decision/
│   └── index.html  # Enter case · explore / decide / execute / metrics write-up
├── og.jpg          # Open Graph / social preview (1024×576)
├── favicon.png     # app icon (512×512)
├── logo/           # brand marks
└── README.md
```

**Live site:** [aurelia-mati.vercel.app](https://aurelia-mati.vercel.app/) (Open Graph image at `/og.jpg`). After changing meta tags, refresh caches with [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/) or Slack’s link unfurl if previews look stale.

---

<p align="center">
  <sub>
    Aurelia · prototype by <strong>Mati</strong> (Matheus Martins) · Enter case study
  </sub>
</p>