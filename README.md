# Ahmed Abdullah — Portfolio

Software engineer building native mobile apps and full-stack web products end to end —
product decisions, architecture, UI, and the backend underneath it.

The projects below are closed-source. Each linked repository is a documentation-only
case study: screenshots, tech stack, architecture diagrams, and the specific
engineering problems solved — no source code included.

## Featured Work

<table>
  <tr>
    <td width="33%"><img src="screenshots/tanweer-ios.png" width="100%" /></td>
    <td width="33%"><img src="screenshots/tanweer-android.png" width="100%" /></td>
    <td width="33%"><img src="screenshots/type-faster.png" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><b><a href="https://github.com/lqji/tanweer-ios-showcase">Tanweer — iOS</a></b></td>
    <td align="center"><b><a href="https://github.com/lqji/tanweer-android-showcase">Tanweer — Android</a></b></td>
    <td align="center"><b><a href="https://github.com/lqji/type-faster-showcase">Type Faster</a></b></td>
  </tr>
</table>

## At a Glance

| Project | What it is | Stack | Status |
|---|---|---|---|
| [Tanweer — iOS](https://github.com/lqji/tanweer-ios-showcase) | Quran reader, prayer times & Qiblah, Azkar | Swift, SwiftUI, CoreData, WidgetKit | [Live on the App Store](https://apps.apple.com/om/app/tanweer-enlighten-your-life/id6773591303) |
| [Tanweer — Android](https://github.com/lqji/tanweer-android-showcase) | Pixel-parity port of Tanweer | Kotlin, Jetpack Compose, Hilt, Glance | In final release QA |
| [Type Faster](https://github.com/lqji/type-faster-showcase) | Typing test with Smart Coach + live multiplayer racing | React, Vite, Supabase, Capacitor | Native builds signed, web in dev |

## How I Work

Each case study above documents the same things because they're the things that
actually matter once an app leaves a tutorial and becomes a real product:

- **Cross-platform parity done deliberately.** Tanweer's Android port wasn't a
  reinterpretation of the iOS app — it was rebuilt screen-by-screen against it as a
  living spec, which is what surfaced font-shaping and locale bugs that only show up
  once two independent platforms hit the same edge case.
- **RTL and localization as first-class, not retrofitted.** Both Tanweer and Type
  Faster support Arabic as a fully mirrored, correctly-shaped experience, not a
  flipped stylesheet.
- **Real-time systems with a fallback plan.** Type Faster's multiplayer racing fills
  empty seats with skill-matched bots rather than leaving a lobby waiting on players
  who may never show up.
- **Debugging from evidence, not font tables or documentation alone.** More than one
  bug in these write-ups was only understood by pulling device screenshots and
  inspecting pixels — the fix that looks obvious in hindsight rarely was, on paper.

## Get in Touch

**[github.com/lqji](https://github.com/lqji)**

---

Ahmed Abdullah
