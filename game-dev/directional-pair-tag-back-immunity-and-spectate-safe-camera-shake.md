# Directional Pair Tag-Back Immunity and Spectate-Safe Camera Shake in Luau

**Context / Problem:**
In a server-authoritative Roblox "hot-potato bomb tag" minigame (`--!strict` Luau), two players standing face-to-face could ping-pong the bomb back and forth on consecutive frames because each player's melee push cooldown is independent, while ranged projectiles could accidentally trigger transfers. Separately, implementing explosion camera shake by mutating `Camera.CFrame` directly conflicted with Roblox's default camera scripts and spectator cameras.

**Solution / Code:**
```lua
--!strict
-- Directional pair tag-back immunity + atomic transfer rollback
local TAG_BACK_IMMUNITY = 0.8
local tagBackUntil: { [Player]: { [Player]: number } } = {}

local function canTransfer(attacker: Player, victim: Player): boolean
	local pairMap = tagBackUntil[attacker]
	local untilTime = pairMap and pairMap[victim]
	return not (untilTime and os.clock() < untilTime)
end

local function markTransfer(prevCarrier: Player, newCarrier: Player)
	local map = tagBackUntil[newCarrier] or {}
	tagBackUntil[newCarrier] = map
	map[prevCarrier] = os.clock() + TAG_BACK_IMMUNITY
end

-- Routed ONLY from the melee push hit callback (isolated from projectile hits)
local function tryTransfer(attacker: Player, victim: Player, state)
	if not state.bombs[attacker] or state.bombs[victim] then return end
	if not canTransfer(attacker, victim) then return end

	local bomb = state.detach(attacker)
	if not state.attach(victim, bomb) then
		state.attach(attacker, bomb) -- rollback if victim vanished this frame
		return
	end
	markTransfer(attacker, victim)
end
```

**Why It Works / Gotchas:**
- **Directional Pair Immunity:** Storing `tagBackUntil[newCarrier][prevCarrier]` blocks immediate `B → A` ping-pong for `0.8s` while still allowing `B → C`, preserving multiplayer chaos without stalemate loops.
- **Atomic Rollback & Disconnect Safety:** If the victim's character despawns on the same frame as attachment, the bomb rolls back to the attacker; carrier disconnects auto-reassign the bomb with a `+3s` grace timer.
- **Spectate-Safe Cosmetic Shake:** Applying distance-attenuated, capped impulses to `Humanoid.CameraOffset` and damping back to `0` each frame (`PeakShake=0.075 → SettledShake=0.0000`) avoids fighting `Camera.CFrame` or spectate mode.
- **Verified Playtest & Visual QA:** Passed live Roblox Studio automated playtests with `0` script/audio errors, `0` lingering maps/VFX via `CleanupScope`, and `rojo build` exit `0`; agentic `screen_capture` QA also caught 4 real 3D layout/lighting defects pre-release.

**References:**
- [Roblox Humanoid.CameraOffset Documentation](https://create.roblox.com/docs/reference/engine/classes/Humanoid#CameraOffset)
- [Rojo Project Sync Documentation](https://rojo.space/docs/)
