# Character Select and Character Creation

What the player sees on the two screens between logging in and entering the
world, and the one rendering rule those screens depend on.

For the camera, see [`camera-system.md`](camera-system.md). For the options
window, which is reachable from here too, see
[`options-window.md`](options-window.md).

---

## The screens

**Character select** lists the characters on the account, with the selected one
standing in the scene. The bar along the bottom carries **Create**, **Menu**,
**Connect** and **Delete**.

**Character creation** opens over that scene from **Create**. It shows a live 3D
preview of the character on the left, and on the right the class buttons, the
name field, the stat block for the selected class, and OK / Cancel. Picking a
class re-poses the preview immediately.

## Both screens draw 3D and 2D in the same frame

This is the part worth knowing, because getting it wrong produces a very
particular and very confusing symptom.

These screens are not pure interface. Each one renders **a 3D scene and a 2D
interface in the same frame**, and the two use different projections:

- the 3D preview is drawn through `BeginOpengl()`, which installs a **perspective**
  projection and its own sub-viewport;
- the 2D interface is drawn through `BeginBitmap()`, which installs an
  **orthographic** projection over the whole window, in **pixel** coordinates.

**Any code that renders 3D and then wants to draw interface must call
`BeginBitmap()` before it does.** `EndOpengl()` does not restore the 2D state —
it is an empty function, and it is not a "close what BeginOpengl opened" call
despite the name.

### The symptom when that call is missing

Interface elements drawn while the perspective projection is still active have
pixel-space vertices pushed through a perspective matrix. They land far
off-target, usually entirely off-screen, sometimes leaving a sliver of text
clipped against an edge.

**They still work.** Hit-testing runs off `CInput` in pixel space and never
consults the GL projection, so the buttons remain exactly where the mouse
expects them. Clicking blind on the character creation screen will still change
the selected class, and the preview will still re-pose — while nothing but the
preview is drawn.

So the signature is: **input works, drawing does not.** If you see that on a
screen that mixes 3D and interface, suspect a missing `BeginBitmap()` before you
suspect missing textures, a bad resolution, or the graphics driver. Reported as
issue [#568](https://github.com/sven-n/MuMain/issues/568) and fixed for the
character creation screen by PR
[#575](https://github.com/sven-n/MuMain/pull/575).

### Compared with the original Season 6 client

The original client presented these controls normally — character creation was
never a screen players had to click blind on. The difference is not that the
original was doing something cleverer, but that this client **manages the 2D and
3D projections explicitly**, as separate states that have to be handed back and
forth by name. That is what makes the handoff something a change can forget to
do. The behaviour the player should see is the original behaviour; the rule above
is what this renderer needs in order to produce it.
