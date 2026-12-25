<div align="center">
  <img src="docs/duo-banner.svg" width="100%" alt="DUO: Your old remote, on your schedule. Illustrated workflow." />
  <h1>DUO</h1>
  <p><strong>Give your old air conditioner a schedule.</strong></p>
  <p>Offline Android infrared automation · No account · No cloud</p>
  <a href="README.zh-CN.md">简体中文</a> · <a href="#project-status">Project status</a> · <a href="#feedback">Feedback</a>
</div>

> **Public preview · December 2026** — This is the project introduction, not a downloadable release. The app is in private testing; source and APK are not included here yet.

## Why I built it

I was studying in a shared classroom, and people kept turning off the AC. It was really getting on my nerves.

Then I thought: my phone can already act as an infrared remote. If I can press a button manually, why can't it do that on a schedule? I decided to make an app myself.

That's DUO.

The idea is simple. A perfectly good old air conditioner doesn't need to become a smart appliance just to turn on at five in the morning. If your Android phone has a compatible infrared emitter, why buy another hub?

## What it does

| Feature | What it means |
| --- | --- |
| Local scheduling | Set different times for different AC actions, including selected days. |
| Device profiles | Save and test a compatible remote profile instead of setting it up every time. |
| AC controls | Set temperature, mode, fan speed and supported extras. |
| Clear plan management | See upcoming tasks, search plans, view run history and pause whenever you need. |
| Local backups | Export and restore your settings; restored plans start paused. |
| Offline | No account or network permission required. |

## A look at the design

<img src="docs/duo-ui-concept.svg" width="100%" alt="Illustration of DUO's dashboard and plan settings, not real-device screenshots" />

*Layout concept from the development build, not real-device screenshots.*

## Project status

The current private build is **1.9.8**. Software checks have passed, but compatibility with real phones and AC units is still being validated. The full release also depends on review of the bundled third-party infrared data.

- Android 8.0+ is the target. Your phone must expose a compatible infrared emitter to third-party apps.
- A successful send does not confirm the AC's actual state. Normal lock-screen scheduling depends on the phone's background behavior; after restarting, you must unlock once before tasks can resume.
- Use DUO only on equipment you own or have permission to control. Agree on settings with others in shared spaces.

## Feedback

What phone and AC models would you like DUO to support? [Open an issue](https://github.com/Duo-ee/DUO-preview/issues/new) with your model names and use case (please omit personal information).

If this sounds useful, star or watch this preview to follow the project. I will update this page when the full release is ready.

The original material in this preview is [MIT licensed](LICENSE). This preview does not contain the app, infrared code database or signing materials. Those third-party resources are not relicensed by this announcement.
