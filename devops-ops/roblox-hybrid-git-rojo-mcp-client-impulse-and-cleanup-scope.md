# Hybrid Git + Rojo + Studio MCP Workflow, Client-Applied Impulse, and CleanupScope in Luau

**Context / Problem:**
Building a multiplayer physics-driven minigame engine in Roblox hits three recurring bottlenecks: (1) server-owned ragdolls (`BasePart:SetNetworkOwner(nil)`) introduce 150–300ms rubber-banding on knockback, (2) Studio-only editing breaks Git version control and deterministic code review, and (3) consecutive minigame rounds leak `RBXScriptConnection`s, cloned maps, and `task.delay` threads.

**Solution / Code:**
Split code and 3D scene ownership cleanly: author `--!strict` Luau modules in Git synced via `rojo serve`, while building 3D greybox maps and running automated playtest verification through Roblox Studio MCP. For lag-free combat and leak-free match loops, combine server-validated state with client-applied impulses and a deterministic `CleanupScope`:

```luau
--!strict
-- Server-Validated State + Client-Applied Impulse + Deterministic CleanupScope
local function applyKnockback(
	victim: Player,
	impulse: Vector3,
	ragdollDuration: number,
	roundScope: CleanupScope
)
	if isInvulnerable(victim) then
		return
	end
	setInvulnerable(victim, 1.0)
	toggleR6Ragdoll(victim.Character, true)

	-- Victim client enters Enum.HumanoidStateType.Physics and calls
	-- HumanoidRootPart:ApplyImpulse(impulse) locally (avoids 150-300ms rubber-banding)
	KnockbackRemote:FireClient(victim, impulse, ragdollDuration)

	roundScope:Add(task.delay(ragdollDuration, function()
		toggleR6Ragdoll(victim.Character, false)
	end))
end
```

**Why It Works / Gotchas:**
- **Zero-lag physics without trusting the client for hit detection:** The server remains authoritative over cooldowns, latency-tolerant hitboxes (`<= 9 studs`), `1.0s` i-frames, and `Motor6D` ↔ `BallSocketConstraint` toggling, while offloading the instantaneous `ApplyImpulse` call to the victim client that already owns its character physics.
- **Deterministic lifecycle cleanup:** Registering every event connection, `task.delay` thread, cloned map, and temporary VFX instance in a per-round `CleanupScope` and calling `scope:Clean()` on round end or player disconnect eliminated leaks across 5 consecutive full match loops (`0` lingering map clones or client VFX, `0` runtime errors).
- **Phase-gated Hybrid MCP + Rojo discipline:** Enforcing strict Phase Exit Criteria (no advancing until a live 1-client or 2-client Local Server Studio playtest passes via MCP) prevents compounding physics and state-machine bugs while keeping all Luau source cleanly diffable in Git.
- **Modern API alignment:** Use `UserInputService.PreferredInput` (replacing `TouchEnabled`), `InputContext`/`InputAction` bindings, client-rendered 60fps projectiles with `ViewportPointToRay`, and 3D `AudioPlayer` + `AudioEmitter` + `Wire` graphs for spatial audio.
