# Classic FPS Movement — Documentation

> This repository contains the documentation for the **Classic FPS Movement** plugin for Unreal Engine. The plugin itself is available on Fab.

Version 1.0 · Unreal Engine 5.8 · Windows

Classic FPS Movement adds fast, skill-based movement in the style of classic arena shooters
to any Unreal Engine character:

- **Air strafing**: gain speed in the air by holding a strafe key and turning the mouse.
- **Bunnyhopping**: jump right when you land and keep all your speed, with no ground friction.
- **Auto bunnyhop**: hold jump to re-jump on every landing. Can be switched off.
- **Jump buffer**: a jump pressed shortly before landing still counts.
- **Crouch jumping**: jump while crouched, and crouch in the air to clear higher ledges.
- **Surfing**: slide along steep slopes without losing speed.
- **Presets**: Classic, Arcade and Realistic, each applied with one click.
- **Debug speedometer HUD** for tuning and capturing footage.
- **Ready-to-play demo**: a character, a Game Mode and a test map with a showcase course (run-up,
  gap jumps, a kicker ramp, a crouch-jump ledge and a chain of surf ramps) plus separate test areas:
  a long straight, ramps, gaps, height tests and surf ramps.

Everything is a single C++ component, `Classic FPS Movement Component`. It is a subclass of the
standard Character Movement Component, so collision, crouching, stepping, slopes, root motion and
the rest of the engine's movement features keep working as before. Every setting can be edited
in the Details panel and from Blueprint.

---

## Contents

1. [Try the demo](#1-try-the-demo)
2. [Use it with your own character](#2-use-it-with-your-own-character)
   - [A. Blueprint character: reparent (recommended)](#a-blueprint-character-reparent-recommended)
   - [B. C++ character](#b-c-character)
   - [C. Start from scratch](#c-start-from-scratch)
3. [Crouch input](#3-crouch-input)
4. [Settings reference](#4-settings-reference)
5. [Presets](#5-presets)
6. [Speedometer HUD](#6-speedometer-hud)
7. [Blueprint functions](#7-blueprint-functions)
8. [Building surf ramps](#8-building-surf-ramps)
9. [FAQ and troubleshooting](#9-faq-and-troubleshooting)
10. [Limitations](#10-limitations)

---

## 1. Try the demo

1. Enable the plugin: **Edit → Plugins**, search for *Classic FPS Movement*, tick it and restart
   the editor.
2. In the Content Browser, open the settings (gear icon, top right) and enable
   **Show Plugin Content**.
3. Open **Plugins → Classic FPS Movement Content → Maps → Lvl_ClassicFPSDemo** and press **Play**.

The demo map overrides the Game Mode by itself, so you don't need to change your project settings.

Demo controls:

| Action | Key |
|---|---|
| Move | W A S D |
| Look | Mouse |
| Jump | Space, or mouse wheel up or down |
| Crouch | Left Ctrl (hold) |

**How to bunnyhop:** run forward and jump. In the air, release W. Hold **A** while turning the
mouse smoothly left, then switch to **D** while turning right, alternating on every jump. Keep the
jump key held (auto bunnyhop) or press it right as you land. The speedometer shows your
horizontal speed.

**How to surf:** jump onto one of the steep ramps on the surf course. Hold the strafe key that
points **into** the ramp (A on a ramp to your left, D on a ramp to your right) and steer with the
mouse. Don't press W.

---

## 2. Use it with your own character

There are three ways to connect it. Pick the one that matches your project.

### A. Blueprint character: reparent (recommended)

Use this for any Blueprint character based on `Character`, including the First Person and Third
Person template characters.

1. Open your character Blueprint.
2. Click **Class Settings** in the toolbar.
3. In the Details panel, under **Class Options → Parent Class**, choose **Classic FPS Character**.
4. Click **Compile**, then **Save**.

That's all. The character's movement component is now a `Classic FPS Movement Component`. The
character keeps its own meshes, camera, animations, input and logic. You can confirm this by
selecting **Character Movement** in the Components panel: the Details panel now shows the
**Classic FPS Movement** categories.

What you get after reparenting:

- Air strafing, bunnyhopping, the jump buffer and auto bunnyhop. The character's existing jump
  input works as it is; there is nothing to rewire.
- Jumping while crouched.
- Surfing.
- Your existing input stays in charge. **Use Built-In Controls** is off by default, so the plugin
  adds no input of its own.

What is still up to you:

- **Crouch input.** Most templates have no crouch key. See [Crouch input](#3-crouch-input).
- **Movement values.** Reparenting keeps the values your Blueprint already had for inherited
  settings such as Jump Z Velocity or Max Walk Speed Crouched. Select **Character Movement**
  and pick a **Preset** to apply tuned values in one click.

> **Do not** enable **Use Built-In Controls** on a character that already has its own input
> bindings. Both input setups would then react to the same keys at the same time.

### B. C++ character

**Option 1: derive from `AClassicFPSCharacter`.** This is the simplest route and gives the same
result as reparenting.

```cpp
#include "ClassicFPSCharacter.h"

UCLASS()
class AMyCharacter : public AClassicFPSCharacter
{
    GENERATED_BODY()
public:
    AMyCharacter(const FObjectInitializer& ObjectInitializer);
};

AMyCharacter::AMyCharacter(const FObjectInitializer& ObjectInitializer)
    : Super(ObjectInitializer)
{
}
```

If you override `Jump()`, `StopJumping()` or `CanJumpInternal_Implementation()`, call `Super`.
The base class uses them to report jump presses to the component and to allow crouched jumps.

**Option 2: keep your own base class** and only swap the movement component:

```cpp
#include "ClassicFPSMovementComponent.h"

AMyCharacter::AMyCharacter(const FObjectInitializer& ObjectInitializer)
    : Super(ObjectInitializer.SetDefaultSubobjectClass<UClassicFPSMovementComponent>(
          ACharacter::CharacterMovementComponentName))
{
}
```

Add `"ClassicFPSMovement"` to your module's `PublicDependencyModuleNames` in `*.Build.cs`.

With option 2, jumps pressed in the air (the jump buffer) are detected automatically. Two more
steps make it feature-complete:

1. **Auto bunnyhop (holding jump).** Assign your Enhanced Input jump action to **Jump Input
   Action** on the movement component. Alternatively, call `NotifyJumpInputPressed()` and
   `NotifyJumpInputReleased()` from your jump input handlers.
2. **Jumping while crouched.** The engine does not allow it by default. Override
   `CanJumpInternal_Implementation()`:

```cpp
bool AMyCharacter::CanJumpInternal_Implementation() const
{
    const UClassicFPSMovementComponent* Movement =
        Cast<UClassicFPSMovementComponent>(GetCharacterMovement());
    if (Movement && Movement->ShouldAllowCrouchedJump())
    {
        return JumpIsAllowedInternal();
    }
    return Super::CanJumpInternal_Implementation();
}
```

### C. Start from scratch

To begin with the ready-made demo character:

1. In the Content Browser, go to **Plugins → Classic FPS Movement Content → Blueprints**.
2. Duplicate `BP_ClassicFPSCharacter` and `BP_ClassicFPSGameMode` into your project's Content
   folder. Then point the Game Mode's **Default Pawn Class** to your copy of the character.
3. Set your Game Mode in **Project Settings → Maps & Modes → Default GameMode**, or per level
   in **World Settings → GameMode Override**.

The demo character has **Use Built-In Controls** enabled. It needs no input assets: WASD, mouse,
jump and crouch are created in code at runtime. To use your own keys, assign your own
**Input Mapping Context** and **Input Actions** in the **Classic FPS Movement | Input** category.
Any field you leave empty falls back to the built-in default.

Alternatively, create a new Blueprint class with **Classic FPS Character** as the parent and
add a Camera component. Set the camera's location to about Z = 64 and enable **Use Pawn Control
Rotation** on it. Then tick **Use Built-In Controls**.

---

## 3. Crouch input

`Classic FPS Character` handles crouching for you in two cases:

- **Use Built-In Controls** is enabled. Left Ctrl is then bound automatically.
- **Crouch Input Action** (category **Classic FPS Movement | Input**) is set. This works even
  when built-in controls are off. The action must also be mapped to a key in an Input Mapping
  Context that your character adds.

Otherwise, call **Crouch** when the key is pressed and **Un Crouch** when it is released, from
your own input event. Crouching requires **Can Crouch** to be enabled on the movement component
(**Nav Movement → Movement Capabilities**). It is on by default for `Classic FPS Movement
Component`.

**View height.** When **Lower View When Crouching** is on, the camera smoothly follows the
crouched eye height on the ground. In the air the view stays steady, so crouch jumping does not
jerk the camera.

---

## 4. Settings reference

Select the **Character Movement** component. All settings are under **Classic FPS Movement**.
Speeds are in units (cm) per second.

### General

| Setting | Default | Description |
|---|---|---|
| Use Classic Movement | On | Master switch. Turn it off to get standard engine movement, which is handy for comparison. |

### Presets

| Setting | Description |
|---|---|
| Preset | Choosing a preset immediately overwrites the values below. Ctrl+Z undoes it. See [Presets](#5-presets). |

### Ground

| Setting | Default | Description |
|---|---|---|
| Max Ground Speed | 600 | Top running speed. Replaces Max Walk Speed while classic movement is on. |
| Ground Acceleration | 10 | How fast you reach top speed. Full speed takes about 1 / value seconds. Keep it higher than Ground Friction. |
| Ground Friction | 6 | How quickly you slow down. Higher stops snappier, lower slides more. |
| Stop Speed | 250 | Below this speed, friction acts as if you were moving at this speed, so slow movement stops cleanly. |

### Air

| Setting | Default | Description |
|---|---|---|
| Air Acceleration | 10 | How strongly strafe input pushes you in the air. Higher gives faster speed gain and sharper air turns. |
| Air Speed Cap | 75 | You only accelerate while your speed along the input direction is below this value. A small value is what makes air strafing work. |
| Max Air Speed | 0 | Hard limit for horizontal speed gained by strafing. 0 means no limit. Launch pads and explosions are not affected. |

There is no friction or braking in the air: releasing all keys keeps your speed.

### Bunnyhop

| Setting | Default | Description |
|---|---|---|
| Enable Bunnyhop | On | Jumping on landing skips ground friction, so speed is preserved. |
| Auto Bunnyhop | On | Holding jump re-jumps on every landing with perfect timing. |
| Jump Buffer Time | 0.1 s | A jump pressed this long before landing still counts as perfectly timed. |
| Bunnyhop Speed Loss | 0 % | Percentage of horizontal speed lost on every hop. |
| Jump Input Action | None | Optional. Only for characters **not** based on Classic FPS Character. See [section 2B](#b-c-character). |

### Crouch

| Setting | Default | Description |
|---|---|---|
| Allow Jump While Crouched | On | Lets you jump while crouched. You stay crouched in the air. |

Crouching in the air shrinks the capsule towards its centre and lifts the feet. The difference
between the standing and **Crouched Half Height** decides how much higher a crouch jump reaches.

### Surf

| Setting | Default | Description |
|---|---|---|
| Enable Surf | On | Slopes too steep to stand on can be surfed without losing speed. |
| Max Surf Angle | 75° | Slopes between Walkable Floor Angle (44° by default) and this angle are surfable. Steeper ones act as walls. |
| Surf Air Acceleration | 100 | Replaces Air Acceleration while surfing. |
| Surf Friction | 0 | Fraction of speed lost per second while surfing. For example, 0.1 removes about 10 % per second. |

### Standard settings that still matter

These are regular Character Movement settings that classic movement uses:

- **Jump Z Velocity**: jump height.
- **Gravity Scale**.
- **Max Walk Speed Crouched**.
- **Crouched Half Height**.
- **Walkable Floor Angle**.
- **Max Step Height**.

### Classic FPS Character settings

Select the character itself (the root of the Blueprint, also called *self*):

| Setting | Default | Description |
|---|---|---|
| Use Built-In Controls | Off | Creates WASD, mouse, jump and crouch input in code. Only for characters without their own input. |
| Mouse Sensitivity | 1 | Look sensitivity for built-in controls. |
| Input Mapping Context, Move / Look / Jump Input Action | None | Replace the built-in input with your own assets. Empty fields use the built-in defaults. |
| Crouch Input Action | None | Crouch action. Works with or without built-in controls. |
| Lower View When Crouching | On | Smooth camera height change on crouch. The view stays steady in the air. |
| Crouch View Interp Speed | 15 | How fast the view moves when crouching. 0 makes it instant. |

---

## 5. Presets

| | Classic | Arcade | Realistic |
|---|---|---|---|
| Feel | Balanced, close to classic arena shooters | Faster and more forgiving | Heavier and grounded; bunnyhopping is discouraged |
| Max Ground Speed | 600 | 750 | 450 |
| Ground Acceleration | 10 | 14 | 6 |
| Ground Friction | 6 | 5 | 8 |
| Air Acceleration | 10 | 30 | 3 |
| Air Speed Cap | 75 | 100 | 40 |
| Max Air Speed | no limit | no limit | 700 |
| Auto Bunnyhop | On | On | Off |
| Jump Buffer Time | 0.1 s | 0.2 s | 0.05 s |
| Bunnyhop Speed Loss | 0 % | 0 % | 15 % |
| Surf | On (accel 100) | On (accel 150) | Off |
| Jump Z Velocity | 420 | 480 | 420 |
| Max Walk Speed Crouched | 300 | 375 | 225 |

Presets also reset **Gravity Scale** to 1 and **Stop Speed** to 250.

To switch presets during gameplay (for example, from a settings menu), call **Apply Preset**.

---

## 6. Speedometer HUD

`Classic FPS Debug HUD` shows the following:

- **Horizontal speed.** It turns green above max ground speed.
- **Top speed.** It resets after you stand still for a few seconds.
- **Vertical speed.**
- **State**: GROUND, AIR or SURF.

To use it, set **HUD Class** to *Classic FPS Debug HUD* in your Game Mode. Its position, scale,
font and colours can be changed in a Blueprint subclass. It is meant for tuning and capturing
footage, not as a final game HUD.

---

## 7. Blueprint functions

Get the component with **Get Character Movement**, then **Cast To ClassicFPSMovementComponent**.
On a Classic FPS Character, you can call **Get Classic FPS Movement** instead.

| Function | Description |
|---|---|
| Apply Preset | Applies Classic, Arcade or Realistic values at runtime. |
| Is Surfing | True while sliding on a surf slope. |
| Is Surf Surface (Hit) | True if a hit surface can be surfed with the current settings. |
| Is Jump Input Held | True while the jump key is held. |
| Notify Jump Input Pressed / Released | Report jump input manually. Only for custom characters; see [section 2B](#b-c-character). |

Every setting can be read and written from Blueprint, so you can build power-ups, zones with
different friction, slow-motion areas and similar gameplay.

---

## 8. Building surf ramps

Any static mesh with simple collision works.

- **Angle.** The surface must be steeper than **Walkable Floor Angle** (44° by default) and
  flatter than **Max Surf Angle** (75° by default). Around 50–60° feels best.
- **Shape.** A wedge or triangular prism with two sloped faces is the classic shape.
- **Length.** Long ramps with a slight downward tilt along their length let players build speed
  from gravity. The **LONG SURF** course in the demo map is built this way.
- **Collision.** Use simple convex collision. Gaps or seams between collision pieces can stop
  you abruptly.

---

## 9. FAQ and troubleshooting

**Speed doesn't increase when strafing.**
Make sure you're not holding W in the air. Use only A or D and turn the mouse in the same
direction as the key. Check that **Use Classic Movement** is on and **Air Speed Cap** is small
(around 30–100).

**Bunnyhops lose speed.**
Check **Bunnyhop Speed Loss**. If you time the jump manually, try a larger **Jump Buffer Time**
or bind jump to the mouse wheel.

**Holding jump doesn't auto-bunnyhop (custom C++ character not based on Classic FPS Character).**
Assign **Jump Input Action** on the movement component. See [section 2B](#b-c-character).

**Can't jump while crouched (custom C++ character).**
Add the `CanJumpInternal_Implementation` override from [section 2B](#b-c-character).

**Crouch does nothing.**
Make sure **Can Crouch** is enabled and something calls Crouch / Un Crouch. See
[Crouch input](#3-crouch-input).

**Every input happens twice, or movement feels doubled.**
**Use Built-In Controls** is on while your character also has its own input. Turn it off.

**The character is too fast or too slow after reparenting.**
Select **Character Movement** and choose a **Preset**. Your Blueprint may have had its own values
for inherited settings.

**I slide off steep slopes instead of standing on them.**
That's surfing. Raise **Walkable Floor Angle** so the slope counts as walkable, or turn off
**Enable Surf**.

**Where do I find the plugin content?**
In the Content Browser, open settings (gear icon) → **Show Plugin Content**.

---

## 10. Limitations

- **Single player.** Multiplayer prediction and replication of the classic movement settings
  are not supported in version 1.0.
- **Windows (Win64)** is the tested platform.
- Movement is frame-rate dependent in the same way as the engine's standard movement. Use the
  engine's **Max Simulation Time Step** settings if you need tighter consistency at low frame
  rates.

---

Classic FPS Movement · Copyright (c) 2026 Vadik Dev. All Rights Reserved.
