# Design System

## Creative North Star

**Everything leans toward today.**

The voice follows a second idea, **"a helpful co-pilot"**: the interface stays out of the way of the work. Personality comes from lively colour, motion and copy, and it is strongest at the moments that matter (a todo completed, Today cleared, Today empty, a period ending).

**Don't** make it look like a corporate project-management tool. The design must not slide into a generic SaaS template.

## Theme, Components

- **The Theme-First Rule.** Use a theme token when one fits the meaning; otherwise pick from the Tailwind palette; arbitrary values only as a last resort.
- **The shadcn-First Rule.** Every component is a shadcn/ui component from `src/features/shared/components/ui`. If shadcn has the component but the project doesn't, install it. Build a custom component only when shadcn has nothing that fits, and compose it from shadcn parts and theme tokens. Never use Base UI directly.
- **Never edit `ui/`.** Files in `src/features/shared/components/ui` stay as shadcn ships them, so updates can overwrite them safely. Customize through theme tokens, `src/styles/app.css`, `className` where the component is used, or a project component that wraps the shadcn one.
- **Light and Dark Theme are both first class citizen.**

## Layout

- **Every screen works on phone and desktop.** No device is locked to one job. Phone layouts show one thing at a time and switch with tabs or navigation rather than shrinking a desktop layout.
- **Flat design.** Depth comes from tonal layering, not shadows. Dialogs and popovers use their shadcn defaults; a stronger shadow appears only on something being dragged.
- **The Distinct Layers Rule.** Background, grouping surface and card must be distinguishable in every theme.

### Forms

Forms use TanStack Form with shadcn fields.

## Accessibility

The app meets **WCAG 2.2 AA** in both themes.

- **Contrast.** Text 4.5:1 (large text 3:1). Icons, borders, checkbox outlines and focus rings 3:1 against what they sit on.
- **Focus is styled once, in the theme.** A solid 2 px outline with a 2 px offset on every `:focus-visible` element, set in the base layer of `app.css` with a `--ring` that passes 3:1 on background, surface and card. Never restyle focus per component or per usage. Sticky headers and bottom sheets never cover the focused element.
- **Touch targets.** On touch screens (`pointer-coarse:`) every interactive element has a 44 × 44 px tap area; with a mouse, at least 24 px. The visible size may stay smaller. Get it where the component is used (layout, spacing, or a hit-area class on `className`) or in a wrapper component. Tap areas never overlap.
- **Every drag has a non-drag path.** A one-tap "Move to…" action, plus Move up / down / to top for reordering. Keyboard dragging jumps between drop positions. Announcements name the item and where it went ("'Buy milk' moved to This week, position 2"), never ids.
- **Hover only adds.** Hover never reveals a control. Anything shown on hover also shows on focus (`focus-within`) and is always visible on touch screens.

## Motion

Motion carries the energetic personality: quick, springy, small.

- **Tools.** CSS/Tailwind transitions for state changes (hover, press, colour, opacity). The `motion` library for what CSS does badly: cards changing position, exits, staggered lists and celebrations.
- **Exits** are about 30% shorter than enters and use ease-in. Distances stay small: 8–16 px slides, scale between 0.96 and 1. Nothing that blocks input lasts over 300 ms.

| Token       | Duration   | Easing                                       | Used for                               |
| ----------- | ---------- | -------------------------------------------- | -------------------------------------- |
| Fast        | 120–150 ms | ease-out                                     | Hover, press, colour, checkbox fill    |
| Base        | 200 ms     | ease-out `cubic-bezier(0.2, 0, 0, 1)`        | Popovers, menus, dialog enter          |
| Slow        | 300 ms     | ease-out; spring (bounce 0.15–0.2) for cards | Bottom sheets, cards changing position |
| Celebration | 400–900 ms | spring / ease-out                            | Celebrations only                      |

### Celebrations

Scaled to the achievement (`PRODUCT.md`). The words are in `VOICE.md`.

| Moment        | What it looks like                                                                                                                         |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Todo done     | Small: the checkbox fills with a short ring or burst (~400 ms); the card dims and strikes through. Never blocks the next action.           |
| Today cleared | Big, in place in Today: a short, light confetti or sparkle burst (under 1 s) with the celebration line. No modal, no full-screen takeover. |
| A period ends | No extra effect: the recap opens with a staggered entrance, the same for every period.                                                     |

### Reduced motion

When the system's Reduce motion setting is on (`prefers-reduced-motion: reduce`): slides, zooms and springs become fades of 150 ms or less; confetti and sparkles are dropped; cards jump into place with a brief highlight. Celebration lines and colour changes stay. There is no in-app setting.

## Responsive and mobile

- **Breakpoints** are Tailwind's defaults. Design from 360 px up. Phone layout below `md` (768 px), desktop layout from `lg` (1024 px); in between, each screen picks the one that fits (the board keeps its one-Bucket pager until `lg`). Check every screen at 360, 768 and 1280 px.
- **Phone patterns.** One thing at a time. Peers (like Buckets) switch with a sticky tab switcher plus a swipeable pager. Action menus and "Move to…" open as a bottom sheet (shadcn Drawer) on phones and a dropdown or popover on desktop. Editing dialogs become a full-height bottom sheet on phones and a centred dialog on desktop. The main action sits in the bottom thumb zone. Top-level navigation is decided with the app shell.
- **Gestures.** Long-press (~250 ms) starts a drag to reorder within the visible list. Horizontal swipe only pages between peers. No swipe actions on cards, no custom pull-to-refresh, no pinch or multi-finger gestures. Every gesture has a visible button that does the same.
