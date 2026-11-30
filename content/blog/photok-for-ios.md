---
title: Photok is now on iOS
description: Photok is finally available for iPhone. How it was built in two months, how it got a new app icon and look, and what is still to come.
date: 2026-11-30
author: Leon Latsch
author_url: https://leonlatsch.dev
tags: [ios, release]
image: /images/blog/photok-for-ios.jpg
---

Photok is finally on iOS. You can get it for free on the [App Store](https://apps.apple.com/app/id6824465126).

This would not have happened without you. Introducing Photok Pro on Android helped make it possible to cover the ongoing costs of development and finally bring Photok to iOS. So if you bought Pro: you are part of the reason this app exists.

Here is how it came together.

## Two months and a cabin in Denmark

The whole thing took about two months.

Before writing any screens, I took my time with the data layer. That is the part that stores and encrypts your files, so it had to be right. I built it slowly and with patience.

Then, to really kick things off, I rented a cabin in the middle of nowhere in Denmark for a week. There I was 100% focused on building the features. I also went on runs and stuff, but mostly it was just me and Photok for iOS.

## An Android developer on iOS

I come from Android, so a lot of this was new to me. New language, new tools, new ways of doing things. Learning iOS and Swift was a big part of these two months.

The iOS app uses the same native UI approach as Android does. On Android that is Jetpack Compose with Material 3, on iOS it is mostly SwiftUI with Liquid Glass. Some parts just need UIKit, for example gesture handling or the custom title in the All Files tab.

<div class="blog-shots">
<img src="/images/blog/photok-for-ios-files.jpg" alt="All Files tab of Photok on iPhone" width="460" height="1000" loading="lazy" />
<img src="/images/blog/photok-for-ios-albums.jpg" alt="Albums tab of Photok on iPhone" width="460" height="1000" loading="lazy" />
<img src="/images/blog/photok-for-ios-settings.jpg" alt="Settings of Photok on iPhone" width="460" height="1000" loading="lazy" />
</div>

The harder question was how the app should *feel*. I wanted the semantics to stay the same, so if you come from Android you know how the app works. At the same time, it should rely on the default iOS UI and UX instead of being an Android app on an iPhone. Multi selection is a good example: it works the way you expect on iOS, but does the same thing as on Android.

Under the hood, the most important part was encryption. Your files are encrypted with your password, just like on Android, and getting that right on a new platform took a lot of care.

## Your old backups still work

One thing I did not want to compromise on was backups. Being 100% backwards compatible was hard, but it works: you can restore a backup from Photok `1.0.0` on Android from 2020 in the iOS app without problems.

It also works in both directions. You can move from Android to iPhone, or from iPhone to Android, with a backup.

<div class="blog-shots">
<img src="/images/blog/photok-for-ios-backup.jpg" alt="Restoring a backup in Photok on iPhone" width="460" height="1000" loading="lazy" />
</div>

## A new app icon, the very long way

A new platform felt like the right moment for a new app icon. I am not a designer, and this really, really made it hard for me. The icon actually took way longer than the iOS app itself: more like six months.

I tried a lot of things. AI image generation. Drawing SVGs by hand. Re-drawing real objects. Nothing felt right. It was extremely hard to decide and to really find an identity for the app.

What helped was settling on one foundational idea first. Use simple shapes, like Google and Apple do in their own icons. On iOS, layer them with a glass effect that gives them depth. On Android, use opacity and soft gradients instead, so the shapes overlap and shine through each other. One motive, rendered for each platform, so it feels at home on both.

So I did what I can do: write code. I built a small tool that, with the help of a coding agent, creates SVG shapes and turns them into app icons. It shows every icon on a real Android and iPhone home screen. I could like or dismiss each one, write feedback, and the next round was built on that. Basically I coded my own logo designer, because I am too bad at graphics myself.

In the end it took **27 rounds** and **more than 200 icon concepts**. Counting every variant for light, dark, tinted and Android, that is around **2,500 icon files**.

![More than 200 icon concepts for Photok, from the old P to the final flower](/images/blog/photok-for-ios-icon-concepts.jpg)

The winner is a flower, like the one from Apple Photos, with a keyhole in the middle. Simple petals, glass on iOS, see-through gradients on Android. Exactly the idea from the start.

![The new Photok icon in light, dark, tinted and on Android](/images/blog/photok-for-ios-icon-final.jpg)

## A new look for Photok

The icon was only the start. With the iOS app, Photok also got a new brand identity. I took the design I made for the Android onboarding and went further with it.

Its centerpiece is the moving, interactive mosaic. It is in the iOS app and on this website, and it is interactive here too, so [go try it out on the main page](/).

<div class="blog-shots">
<img src="/images/blog/photok-for-ios-unlock.jpg" alt="The Photok unlock screen with the mosaic" width="460" height="1000" loading="lazy" />
</div>

## Approved on the first try

After hearing all the horror stories about App Store reviews, I expected the worst. Instead, Apple approved Photok on the first try, after three days of review. I was really stunned.

## What comes next

The iOS app is not yet 100% feature complete, but the most important things are there. Still to come:

- Photok Pro features
- Recovery phrase
- Sorting
- Some other minor things

The app is free, and Photok Pro will come to iOS later.

And Android? Android development continues as usual. The new look, the app icon and the mosaic will come to Android soon, too.

Thanks for supporting Photok and making this possible!
