# Ticket-Sliced MCP E2E Loops, Pure Lobby-Scaling Modules, and Strict Tie-Only Roulettes

**Context / Problem:**
After a live 3-player playtest on a multiplayer party game, fixed round tuning left 2–4 player lobbies feeling empty, tie-break voting could accidentally pick non-tied maps, and manual verification missed spec drift (such as post-recovery i-frame timing and OOB respawns).

**Solution / Code:**
Slice playtest feedback into sequenced GitHub tickets and run a closed agent loop (`ticket spec` → `rojo build` + unit tests → live Studio MCP E2E playtest with printed metrics → parallel two-axis code review: Standards vs. Spec → fix → re-playtest). Isolate lobby-size math into a pure-function module (`MinigameScaling`) and restrict tie-break selection strictly to `maxVotes` candidates:

```lua
--!strict
-- Pure tie-only selector: plays horizontal RouletteReel only when #tied > 1
local function pickWinner(counts: {[string]: number}): (string, boolean)
	local maxVotes, tied = -1, {}
	for id, n in counts do
		if n > maxVotes then
			maxVotes, tied = n, { id }
		elseif n == maxVotes then
			table.insert(tied, id)
		end
	end
	return tied[math.random(#tied)], #tied > 1
end
```

**Why It Works / Gotchas:**
- **Pure-function extraction unlocks headless unit tests:** Moving bomb counts (`1/2/3`), fuse timers (`60→45→35→25s`), and hazard weights into a pure `MinigameScaling` module lets `23/23` unit tests run without booting the 3D engine.
- **Parallel two-axis review catches spec drift early:** Splitting AI code review into *Standards* (strict typing, cleanup hygiene) and *Spec* (exact `2.0s` i-frames, UI overflow, OOB respawn) surfaces behavioral regressions before cloud save.
- **Streaming & tie-break edge cases:** Relocating the voting arena beyond fog requires `ModelStreamingMode = Persistent` so clients never lose geometry; verifying `RouletteReel` on 3-way ties, mid-spin cancellation (`0` ticks after cancel), and clear-winner skips prevents animation desyncs.
- **Verified outcome:** `23/23` unit tests pass, `3` live MCP E2E minigame playtests completed with `0` runtime errors and `Lingering=false`, `440/440` ice tiles tagged, and `12/12` raycast-valid spawns.
