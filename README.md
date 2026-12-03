# single-menu-fix-v55 — Promotion Food glass box with the full v53 look

v23 (Promotion Food final) + the v53 settings. All 3 dishes.

## What is in this build

- **The branded glass box, exactly as in v23**: pizza inside a clear
  glass box (1.26 wide, opacity 0.04), 12 thin solid yellow edge bars,
  solid yellow base, black MELT9 logo plate on the front of the base,
  black floor disc under the pizza, soft shadow on the box floor,
  1-second light flash when the pizza pops up. The box does NOT spin —
  it stays still around the pizza, so the logo plate stays readable.
  The promotion label (dish name + price) shows fixed at the top of
  the screen when the pizza pops up, as before.
- **Experience page** with the **real-time countdown**: the number is the
  real seconds left, from the phone's real data speed — big like 45 or 60
  on slow data, small like 2 or 3 on fast data. Ticks down once a second,
  jumps to the newest real estimate when a file finishes. Holds at 1 with
  "Almost there..." if the camera is still not ready. New
  **"← Back to menu"** button on the loading screen.
- **Detach works straight away**: it finishes the pop-up animation first,
  so the pizza can never vanish if Detach is tapped in the first
  1.5 seconds. "Attach back" puts the pop-up animation back.
- **360° button** + auto-spin (the pizza spins inside the box).
- **Clean top bar**, label below it, no Drag: Rotate button, tidy bottom
  hint. Add to cart + Photo in AR. Self-hosted libs/.

## Not in this build (by choice — they do not fit the box)

- **No Smoke button**: the smoke wisps rise higher than the box and
  would go straight through the glass roof.
- **No orbiting ingredients, no glow**: the orbit (radius 0.68) and the
  glow disc (1.30 wide) are both wider than the box (1.26), so they
  would poke through the glass walls. Those effects live in v54, the
  bare-pizza version.

## Upload

Upload the WHOLE folder to GitHub (a new repo, like v3), replacing
everything. Wait 2 minutes, then scan a dish in Incognito on slow
mobile data. The saved Promotion Food final is still v23 until you
approve this one — this v55 is a test build.
