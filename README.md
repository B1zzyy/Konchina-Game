## 🎴 Konchina – Online Multiplayer Card Game

Konchina is a fast, turn‑based online card game I built to explore real‑time multiplayer gameplay in the browser. It’s played with a standard 52‑card deck and focuses on quick tactical decisions rather than long, complex rounds.

### What the game is about

- **Head‑to‑head play**: Two players join the same room and take turns playing cards from their hand.
- **Simple rules, interesting choices**: You can capture cards from the table by matching values, combining sums, or using special cards like Jacks to clear everything.
- **Race for points**: Every captured card is worth points, and there’s a small bonus for taking the last cards on the table. The deck runs out quickly, so each move matters.

### How it feels to use

- **Join or create a room**: One player creates a room and shares the link; the other joins from any modern browser.
- **Real‑time updates**: Hands, table cards, and scores update instantly for both players, so it feels like you’re sitting at the same table.
- **Clear table layout**: I focused on making the card layout and turn state obvious, so you can understand what’s happening at a glance.
- **Subtle animation**: Cards and state changes are animated just enough to feel responsive without getting in the way of play.

### What I focused on technically

- **Real‑time multiplayer**: Game state is synced live between players so there’s no need to refresh or poll.
- **Game logic**: I implemented the core rules (matching, summation, Jack rule, scoring, deck flow) in a way that’s easy to extend with new mechanics.
- **Modern frontend stack**: The app is built with Next.js, TypeScript, Tailwind CSS, Zustand for state, and Framer Motion for UI polish.

### Why I’m proud of this project

Konchina is a good snapshot of how I like to build frontends: a small but complete product, clear UX, real‑time behavior, and code structured so new features (extra rules, different scoring modes, or more players) would be straightforward to add.