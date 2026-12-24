# Universal Round Standings Contract, Streaming Pre-Warm, and Top-Only Trampoline Checks in Luau

**Context / Problem:**
In a multi-minigame party engine where each round tracks a different metric (points, remaining hearts, floor level, or race progress), ad-hoc HUD payloads duplicated formatting logic and risked overlapping mobile touch controls or PlayerList UI. Playtesting also surfaced two 3D edge cases: a ~2-second dark lighting delay when warping to a distant arena, and players accidentally triggering bounce pads from the side.

**Solution / Code:**
```luau
--!strict
-- MinigameTypes.luau: normalized, minigame-agnostic standings contract
export type StandingEntry = {
	Name: string,
	Score: number,
	ValueText: string?,
	Tag: string?,
	Eliminated: boolean?,
}

export type RoundStandings = {
	Title: string,
	Unit: string?,
	ShowGap: boolean?,
	Entries: { StandingEntry },
}

-- Pure formatter shared by live HUD and post-round podium
local function formatValue(score: number, unit: string?): string
	local rounded = math.floor(score + 0.5)
	if unit == "%" then
		return string.format("%d%%", rounded)
	elseif unit == "floor" then
		return string.format("L%d", math.max(1, rounded))
	elseif unit and unit ~= "" then
		return string.format("%d %s", rounded, unit)
	end
	return tostring(rounded)
end
```

**Why It Works / Gotchas:**
- **Single UI contract:** Normalizing both rich `RoundStandings` payloads and legacy `{ Name, Score }` arrays lets one responsive `LiveScoreboard` handle competition tie-ranking (`1, 1, 3`), local-player pinning in 10–12 player lobbies, and `"YOU: #X"` gap summaries across all minigames.
- **Zero-overlap layout verification:** Clamping HUD bounds and asserting 2D bounding-box overlaps across 6 desktop/mobile viewports (`1736x804` down to `667x375` and `740x360`) caught clipping regressions automatically (26/26 unit and layout tests passed, `0` overlaps).
- **Streaming pre-warm & collision gating:** Calling `RequestStreamAroundAsync` during a 3-second pre-warp countdown eliminates distant-arena lighting lag, and checking vertical top-surface landing (`isPlayerOnTopOfTrampoline`) prevents side-walk bounce triggers (`SideWalkJumps = 0`, `TopLandJumps = 1`).

**References:**
- [Roblox `Player:RequestStreamAroundAsync`](https://create.roblox.com/docs/reference/engine/classes/Player#RequestStreamAroundAsync)
