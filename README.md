# Smithay for Programming Dumbasses

## First: What the Hell is Wayland?

Before we talk about Smithay, you need to understand what Wayland actually is.

Wayland is a **display protocol** for Linux. Translation: it's the system that decides how windows, menus, and everything you see on your screen actually gets drawn.

Think of it like this: your apps don't directly paint pixels on your monitor. They need a middleman to coordinate everything. Wayland is that middleman.

### The Basic Idea

Here's how it works:

1. **Your app** wants to show a window
2. **Wayland compositor** (the boss) says "okay, here's some memory to draw in"
3. **Your app** draws its window content
4. **Wayland compositor** takes all the windows from all apps and combines them into the final image on your screen

The compositor handles everything: window positioning, animations, effects, multiple monitors, all of it.

### Wayland vs X11: What's Different?

**X11 (the old way)**:
- Apps talk to an **X Server** that sits between them and the screen
- X Server does WAY too much - it handles networking, security, drawing, everything
- Apps can spy on each other (security nightmare)
- Super complicated architecture from the 1980s

**Wayland (the new way)**:
- Apps talk directly to the **compositor** (which is simpler and does one job)
- Better security - apps are isolated from each other
- Smoother graphics because there's less overhead
- Modern design that makes sense

### What Even Is a Compositor?

A compositor is the program that:
- Takes windows from all your apps
- Decides where they go on screen
- Handles input (keyboard, mouse, touch)
- Manages multiple monitors
- Does animations and effects
- Basically runs your entire graphical desktop

Examples: GNOME's Mutter, KDE's KWin, Sway, Hyprland.

---

## Now: What the Hell is Smithay?

Smithay is a **Rust library for building Wayland compositors**. Translation: it's the toolkit you use when you want to make your own window manager/desktop environment for Linux, but in Rust.

Think of it like this: Wayland says "here's how displays should work" but doesn't give you the code. Smithay says "here's a ton of Rust code that handles all the annoying parts so you can focus on making your compositor actually do cool stuff."

## Why Should I Care?

If you want to build a Wayland compositor (the thing that manages all windows on screen), you have three options:

1. **Use wlroots** (C library) - stable, battle-tested, what Sway uses
2. **Write everything from scratch** - enjoy your next 5 years of pain
3. **Use Smithay** - modern Rust library with good abstractions

Smithay is for people who want the safety and ergonomics of Rust while building compositors.

## The Basic Idea

Here's the flow:

1. **Smithay** handles all the low-level Wayland protocol garbage
2. **Your code** decides the actual behavior (tiling? floating? animations?)
3. **Smithay** provides callbacks for "a client wants to create a window" or "user pressed a key"
4. **Your code** responds to those events
5. **Smithay** handles actually rendering everything

It's an event-driven architecture. Smithay gives you the plumbing, you write the logic.

## Key Concepts You Need to Know

**Backend**: How Smithay talks to the actual hardware. Options:
- **Winit**: For testing (runs your compositor in a window)
- **Udev/DRM**: For real hardware (direct GPU access)
- **X11**: For running your Wayland compositor inside X11 (testing)

**State**: Your compositor's state. Smithay uses a `State` trait that you implement. This is where all your compositor logic lives.

**Dispatch**: Smithay's event loop system. Events come in, get dispatched to handlers, your code responds.

**Space**: Smithay's abstraction for managing windows (or "surfaces"). You can have multiple spaces for multiple monitors or workspaces.

**Output**: A physical monitor. Your compositor needs to manage these.

**Surface**: A window/region from a client app that contains drawable content.

**Renderer**: The thing that actually draws pixels. Smithay supports OpenGL and Vulkan renderers.

## The Smithay Architecture

```
┌─────────────────────────────────────┐
│   Your Compositor Code              │
│   (implements State trait)          │
├─────────────────────────────────────┤
│   Smithay                           │
│   - Protocol handlers               │
│   - Space management                │
│   - Input handling                  │
│   - Rendering abstractions          │
├─────────────────────────────────────┤
│   Backend (Winit/Udev/DRM)         │
├─────────────────────────────────────┤
│   Hardware (GPU, display, input)    │
└─────────────────────────────────────┘
```

## How Do I Actually Use This?

### Step 1: Choose Your Backend

For development, start with **Winit**. It lets your compositor run in a window so you can test without logging out.

```rust
use smithay::backend::winit::WinitEventLoop;
```

For production, use **Udev** which talks directly to your GPU:

```rust
use smithay::backend::udev::UdevBackend;
```

### Step 2: Create Your State

Your compositor state holds everything:

```rust
struct MyCompositor {
    space: Space,
    // your windows, config, etc.
}

impl State for MyCompositor {
    // implement required methods
}
```

### Step 3: Handle Events

Smithay will call your code when stuff happens:

```rust
// A client wants to create a window
fn commit_surface(&mut self, surface: &WlSurface) {
    // Your logic here
}

// User pressed a key
fn keyboard_key(&mut self, key: KeyEvent) {
    // Handle keyboard input
}
```

### Step 4: Render Loop

Every frame, you tell Smithay to render:

```rust
space.render_output(
    renderer,
    output,
    age,
    clear_color,
    log
)?;
```

Smithay handles the actual drawing.

## Key Smithay Modules

**`smithay::wayland::compositor`**: Core Wayland compositor protocol handling

**`smithay::desktop`**: High-level desktop abstractions (Space, Window, etc.)

**`smithay::backend`**: Backend implementations (Winit, Udev, etc.)

**`smithay::reexports::wayland_server`**: The underlying Wayland server library

**`smithay::backend::renderer`**: Rendering abstractions (OpenGL, Vulkan)

**`smithay::input`**: Input device handling

**`smithay::utils`**: Utility types (Rectangle, Point, etc.)

## The "Just Tell Me What I Need" Version

**To build a basic compositor**:
1. Add `smithay` to Cargo.toml
2. Choose Winit backend for testing
3. Create a struct that implements `State`
4. Set up event loop with `WinitEventLoop`
5. Handle the main events (surface commits, input)
6. Render each frame

**To build something production-ready**:
1. Do everything above but with Udev backend
2. Add DRM (Direct Rendering Manager) handling
3. Handle seat management (multiple keyboards/mice)
4. Implement workspace/output management
5. Add IPC for external control
6. Cry because compositors are hard

## Common "Wait, What?" Moments

**"Why is there so much boilerplate?"**: Compositors are complex. Smithay handles most of it, but you still need to wire things up.

**"Where's the example I can just copy?"**: Check `anvil` in the Smithay repo. It's a full reference compositor.

**"How do I handle [specific protocol extension]?"**: Smithay has modules for most extensions. Check the docs or look at anvil.

**"Why isn't my window showing?"**: Did you add it to a Space? Did you commit the surface? Did you actually render?

**"How do I debug this?"**: Use `WAYLAND_DEBUG=1` environment variable. Smithay also has logging via the `log` crate.

**"Can I use this on stable Rust?"**: Yes! Smithay works on stable.

## Smithay vs. Alternatives

**vs. wlroots**: wlroots is more mature and has more compositors using it. Smithay is newer but gives you Rust's safety guarantees.

**vs. writing raw Wayland**: Please don't. Smithay saves you months of suffering.

**vs. forking existing compositor**: If you just want tweaks, fork. If you want to learn or build something unique, Smithay.

## Important Protocols to Know

Smithay handles these, but you should understand them:

- **wl_compositor**: Core window creation
- **xdg_shell**: Desktop window management (normal app windows)
- **wlr_layer_shell**: For panels, overlays (not in core Wayland)
- **xdg_decoration**: Window decorations (borders, title bars)
- **zwp_linux_dmabuf**: Zero-copy buffer sharing (performance)

## Getting Started Resources

- **Smithay GitHub**: https://github.com/Smithay/smithay
- **Smithay Docs**: https://smithay.github.io/smithay/
- **Anvil**: Reference compositor in the Smithay repo - READ THIS CODE
- **Wayland Book**: https://wayland-book.com - understand Wayland first
- **Smithay Matrix Chat**: https://matrix.to/#/#smithay:matrix.org - ask questions here

## Project Structure Tips

```
my-compositor/
├── src/
│   ├── main.rs          # Event loop setup
│   ├── state.rs         # Your State implementation
│   ├── handlers/        # Protocol handler implementations
│   ├── input.rs         # Input handling logic
│   ├── render.rs        # Rendering logic
│   └── config.rs        # Configuration
├── Cargo.toml
└── README.md
```

## Essential Dependencies

```toml
[dependencies]
smithay = "0.3"  # Check for latest version
smithay-drm-extras = "0.3"  # For DRM backend helpers
slog = "2.7"     # Logging (Smithay uses this)
slog-stdlog = "4.1"
```

## Performance Tips

- Use **damage tracking** - only redraw what changed
- Implement **direct scanout** when possible - bypass compositor for fullscreen apps
- Use **zero-copy buffers** (DMA-BUF) for GPU-accelerated content
- Profile with `perf` - compositors need to be fast

## TL;DR

Wayland = modern way Linux displays stuff on screen. The compositor is the boss that manages all windows.

Smithay = Rust library for building Wayland compositors. It handles 90% of the Wayland protocol complexity so you can focus on window management logic and features. Start with the Anvil example compositor, understand the State trait, handle events, and render each frame. It's still complex because compositors are inherently complex, but Smithay makes it way less painful than doing it from scratch.

Now go forth and build the next cool Linux desktop environment! 🚀

P.S. - Seriously, read the Anvil code. It's your Rosetta Stone.
