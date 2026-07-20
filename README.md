# Ahmed Abdullah

Software engineer building native mobile apps and full stack web products end to end, from product decisions down to the backend underneath them.

The projects below are closed source. Each linked repo is a documentation only case study with screenshots, an explanation of the stack, and the specific problems I ran into building it.

## Featured work

<table>
  <tr>
    <td width="33%"><img src="screenshots/tanweer-ios.png" width="100%" /></td>
    <td width="33%"><img src="screenshots/tanweer-android.png" width="100%" /></td>
    <td width="33%"><img src="screenshots/type-faster.png" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><b><a href="https://github.com/lqji/tanweer-ios-showcase">Tanweer for iOS</a></b></td>
    <td align="center"><b><a href="https://github.com/lqji/tanweer-android-showcase">Tanweer for Android</a></b></td>
    <td align="center"><b><a href="https://github.com/lqji/type-faster-showcase">Type Faster</a></b></td>
  </tr>
</table>

## At a glance

Tanweer for iOS is a Quran reader with prayer times and Qiblah direction, built with Swift and SwiftUI. You can download it at https://apps.apple.com/om/app/tanweer-enlighten-your-life/id6773591303

Tanweer for Android is the same app rebuilt in Kotlin and Jetpack Compose, matched to the iOS version screen for screen, currently finishing its release pass.

Type Faster is a typing test with personalized coaching and live multiplayer racing, built with React and Supabase, with native iOS and Android builds already signed. You can try it at https://clartagency.com/type-faster

## How I work

A few things show up across all three of these.

Cross platform work gets built against a real reference, not reinterpreted from scratch, which is what surfaces the small inconsistencies that actually matter.

Arabic and right to left support are treated as part of the core design, not something bolted on afterward.

Real time features are built with a fallback in mind, so something like an empty multiplayer room still works instead of just waiting.

And when something breaks in a way that does not make sense on paper, I would rather pull a real screenshot off a device and look at it than guess.

## Get in touch

github.com/lqji

Ahmed Abdullah
