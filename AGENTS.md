<!-- projekt: ha-unifi-mcp -->
# AGENTS.md — ha-unifi-mcp

Denna mapp är ett eget **projekt**.

- Uppgifter, överlämning och kvitton: Linear-ärendet. Regler för alla agenter: `agent-config/AGENTS.md`.
- Git-hooks (hemlighetsskydd) kommer från `agent-config/config/hooks` via `core.hooksPath`.
- Delade skills: repot `agent-skills`.

Ändra i en egen worktree från `origin/main`, aldrig i den delade mappen. Allt projektmaterial, analys och data
hör hemma här.

<!-- städpolicy:genererad ur agent-catalog/agent-policy.md sha256:d14faffdad1b -->
Skapande lämnar inget efter sig. En agent glömmer — därför finns också
`~/bin/agent-cleanup.sh`, som körs vid varje sessionsslut och en gång per dygn.

- Skapa inga `*.bak*`/`*.backup`-kopior bredvid originalet. Använd git, eller en
  kopia i `~/.agent-scratch/<uppgift>/`.
- När uppgiften är klar: ta bort temporära filer, worktrees, scratch och
  testresurser som du själv har skapat.
- Gammalt material som ska sparas flyttas **alltid** till arkivet på 4 TB-disken i Karlstad:
  `karlstad-proxmox.tailb6ed4a.ts.net:/mnt/vault/archive`, enbart över SSH och alltid via
  `agent-archive` — aldrig en lokal mapp, aldrig en kopia bredvid originalet. Samma mål gäller
  för alla agenter (Claude, Codex, Hermes, OpenCode, Gemini, Cursor, Antigravity).
  Det raderas aldrig direkt.
- Flytta bara: kopiera först, verifiera (storlek + checksumma) och radera källan sist.
- Arkivera aldrig filer som kan innehålla hemligheter (`.claude.json*`, `.env`,
  tokens). Radera dem efter retention i stället.
- Home Assistant: ta en HA-backup före ändringen, inga `.bak` i `/config`. Ta bort
  helpers, scripts och automationer som du har skapat för test. Allt agenten skapar
  får `st_review` tills en människa tar bort etiketten; ren testskaffållning får
  `st_test` och tas bort inom 3 dagar.
- Avsluta varje uppgift med en lista "Städat / Kvar och varför".
