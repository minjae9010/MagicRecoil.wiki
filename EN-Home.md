# MagicRecoil documentation

[Project overview](EN-Overview) · [한국어](KO-Home) · [GitHub Wiki](https://github.com/minjae9010/MagicRecoil/wiki)

For operators connecting recoil to existing guns and developers inspecting the implementation. Choose a task below and follow the relevant reading path.

<!-- toc:start -->
## On this page

- [First-time setup](#first-time-setup)
- [Find a task](#find-a-task)
- [Operator and developer reading paths](#operator-and-developer-reading-paths)
- [Using these guides](#using-these-guides)
<!-- toc:end -->

## First-time setup

1. **[Installation and first shot](EN-Getting-Started)** — verify the environment and minimal spell.
2. **[Recoil logic](EN-Recoil-Logic)** — understand axis multipliers and patterns.
3. **[Gun integration](EN-Integration)** — connect successful fire, ammunition checks, and reload stops.
4. **[Acceptance testing](EN-Testing)** — check mouse compensation, bursts, and weapon switching.

A working recoil spell does not establish that ammunition or reload integration is complete. Preserve and verify the existing gun's successful-fire branch.

## Find a task

| Goal | Guide | What to find |
| --- | --- | --- |
| Install and run the addon | [Getting started](EN-Getting-Started) | JAR location, minimal YAML, console checks |
| Enable horizontal recoil | [Recoil logic](EN-Recoil-Logic) | Zero yaw in vertical, random example, first four valorant shots |
| Look up an option | [Configuration](EN-Configuration) | Defaults, units, valid ranges, operation order |
| Connect an existing gun | [Integration](EN-Integration) | Beam/PP guard names, shot order, reload cancellation |
| Configure hits and connect projectiles | [Hit settings and particle/beam integration](EN-Hit-Detection) | Headshots, directional and distance multipliers, impact callbacks |
| Configure single-shot clicks | [Single-shot click timing](EN-Integration#single-shot-click-timing) | Global click cooldown and a test YAML example |
| Add optional ADS and right-click firing | [Aiming and input](EN-Aiming) | Full settings, Paimon integration, native/repeated input and FOV limits |
| Compare existing gun controls | [Gun-plugin comparison](EN-Input-Comparison) | CrackShot firing queue, repeated-click timeouts and scope implementations |
| Diagnose a failure | [Troubleshooting](EN-Troubleshooting) | Missing yaw, no recoil, resets, strength and spread |
| Review evidence and limits | [Testing](EN-Testing) | Automated, running-server, and human acceptance boundaries |
| Understand packets and state | [Architecture](EN-Architecture) | Relative rotation, class loading, per-player state |
| Build or port the addon | [Development](EN-Development) | Gradle, code map, CI, Wiki synchronization |

## Operator and developer reading paths

**Operators:** getting started → recoil logic → integration → testing. Use configuration while tuning numbers and troubleshooting when behavior is unexpected.

**Developers:** recoil logic → architecture → development → testing. Update both languages and the validation scope when behavior changes.

## Using these guides

Each page starts with a linked table of contents. Language links open the same topic in the other language. Previous/next links follow the recommended reading sequence.

Repository docs are the source of truth and are also published to GitHub Wiki. See [Documentation maintenance](EN-Development#documentation-and-wiki-maintenance) for editing, TOC regeneration, and Wiki export.

---

[Documentation](EN-Home) · [Next: Getting started](EN-Getting-Started)
