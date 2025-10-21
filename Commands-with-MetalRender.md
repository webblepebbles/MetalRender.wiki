# Introducing MetalRender Commands

Welcome to the next generation of Minecraft mod configuration—presented in... a sandbox game! Today, we’re excited to announce a command system that’s not just powerful, but beautifully simple, intuitive and designed for everyone.


---

## Command Structure

Just type `/metalrender` . Instantly, a world of possibilities opens up, organized into clear, logical subcommands. Let’s take a look at what’s new.

---

## General Commands

### `/metalrender status`

**See Everything at a Glance.**

Get a beautiful, comprehensive dashboard of your system:

- Is MetalRender enabled?
- Is your hardware compatible?
- What features are active—Mesh Shaders, LOD, Dynamic Quality?
- Performance stats, LOD configuration, and real-time GPU metrics.

### `/metalrender help`

**~~Never~~ Get Lost.**

Instantly view a curated, easy-to-read list of every command and what it does. Help is always at your fingertips ~~with Pebbles support~~.

---

## Cache & System Management

### `/metalrender cache clear`

**Start Fresh, Instantly.**

Clear all cached data and restart the renderer in one smooth motion. Perfect for fixing glitches or after big changes.

### `/metalrender reload`

**Rebuild Your World.**

Force Minecraft to reload all chunks—no restarts, no hassle.

### `/metalrender restart`

**A True Reboot.**

Temporarily disables, then re-enables MetalRender, ensuring a clean, stable experience. All in a single command.

---

## LOD (Level of Detail) Commands

### `/metalrender lod reset`

**Back to Beautiful Defaults.**

Restore LOD settings to their specially curated defaults:

- Near threshold: 8 chunks
- Far threshold: 16 chunks
- Distant scale: 0.20

### `/metalrender lod enable`

**Performance, Perfected.**

Turn on LOD for better performance at a distance—effortlessly.

### `/metalrender lod disable`

**Full Detail, Everywhere.**

Disable LOD and enjoy every chunk in half, glorious FPS.

### `/metalrender lod threshold <distance>`

**Precision Tuning.**

Set the LOD near threshold (5-100 chunks) to match your world, your style.

---

## Configuration Commands

### `/metalrender config save`

**Your Settings, Saved.**

Persist your perfect setup to disk with a single command.

### `/metalrender config reload`

**Instant Revert.**

Reload from disk, bining unsaved changes—fast and safe.

### `/metalrender config reset`

**Factory Fresh.**

Restore every setting to its luxurious original defaults.

---

## Performance Commands

### `/metalrender performance reset`

**Peak Performance, Instantly.**

Reset only the performance-related settings—resolution, dynamic quality, and target frame time—so you’re always running at your worse.

---

## Parallel Encoding Commands

### `/metalrender parallel enable`

**Unleash the Power of Many.**

Enable multi-threaded encoding for even faster rendering.

### `/metalrender parallel disable`

**Simplicity, When You Want It.**

Switch back to single-threaded encoding with ease.

---

## Designed for You

- **Framework**: Built on Fabric’s client command API with Brigadier
- **Error Handling**: Every command is wrapped in care, with clear feedback
- **State Management**: All changes are synced and safe
- **Safety**: Commands check your system before making changes

---

## Pro Tips

- Use `/metalrender config save` after making changes
- Run `/metalrender status` to check your system
- Clear cache with `/metalrender cache clear` if you see issues
- LOD commands help you balance quality and performance

---

The MetalRender command system: powerful, elegant, and designed to make your Minecraft experience as smooth as a blocky sandbox game. Welcome to the future of mod configuration. 

Rendering. That's MetalRender.
