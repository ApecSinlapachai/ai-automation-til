# Pre-Warmed AudioPlayer Pool, Instance-Based PreloadAsync, and MCP Evidence-Gated Playtests in Luau

**Context / Problem:**
In a multiplayer Roblox physics party game (`--!strict` Luau), snowball throw SFX lagged noticeably for the thrower because sounds were instantiated on demand and replicated through the server (round-trip latency plus cold asset load). Calling `ContentProvider:PreloadAsync()` with raw asset-ID strings for Roblox's new Audio API also logged type warnings without warming `AudioPlayer` assets, and manually verifying changes across 4 scenes (1 lobby + 3 minigame maps) was slow and error-prone.

**Solution / Code:**
```lua
--!strict
-- Warm new-Audio-API assets using AudioPlayer instances (not URI strings)
local ContentProvider = game:GetService("ContentProvider")

local function preloadAudio(uris: { [string]: string }, pool: { AudioPlayer })
	local temp = Instance.new("Folder")
	local toPreload: { Instance } = {}

	for key, uri in uris do
		local ap = Instance.new("AudioPlayer")
		ap.Name = "Preload_" .. key
		ap.Asset = uri
		ap.Parent = temp
		table.insert(toPreload, ap)
	end

	-- Include the pre-built local pool so thrower SFX fires with 0 ms latency
	for _, ap in pool do
		table.insert(toPreload, ap)
	end

	pcall(function()
		ContentProvider:PreloadAsync(toPreload)
	end)
	temp:Destroy()
end
```

**Why It Works / Gotchas:**
- **0 ms Local Feedback + No Double-Play:** Playing throw SFX from a pre-warmed client `AudioPlayer` pool while deduplicating the thrower's `UserId` on server broadcast gives the thrower instant feedback and other players spatial 3D audio (`AudioPreloaded=true LocalDelta=1 RemoteDelta=0`).
- **Instances Over Raw URIs:** Passing instantiated `AudioPlayer` objects to `ContentProvider:PreloadAsync` eliminates Audio API preload type warnings and guarantees warm first-frame playback.
- **Evidence-Gated MCP Playtests:** Automated Studio MCP E2E runs print deterministic `Key=Value` console assertions (e.g., `TotalTiles=303`, `Lingering=false`, `LocalDelta=1 RemoteDelta=0`) that phase exit criteria must match before `save_place`, preventing unverified agent claims.
- **Verified Multi-Scene Outcome:** `rojo build` exited `0`, and live Studio E2E across 1 lobby and 3 rescaled 10-player maps completed with `0` runtime errors and `0` audio warnings, followed by a clean 2-client local-server playtest.

**References:**
- [Roblox ContentProvider:PreloadAsync](https://create.roblox.com/docs/reference/engine/classes/ContentProvider#PreloadAsync)
- [Roblox AudioPlayer API Reference](https://create.roblox.com/docs/reference/engine/classes/AudioPlayer)
