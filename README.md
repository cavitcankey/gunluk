# Günlük

> **Planla. Gerçekleştir. Hisset. Kaydet. Kendini tanı.**
> *Plan. Do. Feel. Record. Know yourself.*

A personal mobile app that brings daily planning and journaling together in one calm place.

**Status:** in active development, not yet released.

## Why Günlük

A to-do list records what you finished. Günlük is meant to also hold how the day felt.

It aims to accompany you rather than judge you: no pressure over unfinished tasks, and no long forms to fill in.

## Features

Android is a target platform and has not yet been verified on a physical device.

### Working and verified on iPhone

- Daily tasks: add, edit, complete and delete
- Optional time and priority for each task
- Moving between days and picking a date
- Unfinished tasks carry over to the next day, and can also be moved by hand
- Daily reflection with automatically saved drafts
- Journal entries and tasks stored locally on your device (SQLite)
- Turkish and English interface, with device language detection and in-app switching
- Light and dark appearance

### Planned for the first release

- Free-form notes you can write at any time
- Mood and energy check-ins
- A browsable archive of past reflections
- Voice recordings
- Optional task alarms
- A gentle evening invitation to reflect on your day
- Five more languages

## Languages

- **Available:** Turkish, English
- **Planned:** Spanish, German, French, Italian, Portuguese (Brazil)

## Design principles

- Mature, modern and calm, without feeling empty or childish
- Encouraging, never guilt-inducing
- Little clutter, quick everyday actions
- Consistent in light and dark, and across iPhone and Android screen sizes

## Privacy approach

- Core features are designed to work offline
- Journal and task data is stored locally on your device
- The first release has no cloud sync and no AI features

## Technology

- React Native and Expo
- TypeScript (strict mode)
- Expo Router
- SQLite via `expo-sqlite`
- `expo-localization` and `expo-notifications`

## Development goals

- Target platforms: iOS and Android, from one codebase
- A complete and stable core before anything else
- Possible later additions, not part of the first release: recurring tasks, subtasks, app lock, cloud sync, and optional AI insights offered only with explicit permission

## Türkçe

**Günlük**, günlük görevlerini planlayıp takip ederken gününü, düşüncelerini ve duygularını da kaydedebileceğin kişisel bir mobil uygulamadır. Yargılamaz, baskı kurmaz. Uygulama henüz geliştirme aşamasındadır ve yayınlanmamıştır.

---

This repository is a public introduction to the project. The source code is not published here.

© 2026 Günlük. All rights reserved.
