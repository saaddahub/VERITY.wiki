# Verity Wiki

Verity is a Windows performance tool for games and everyday use. It **measures first, changes second, and proves every change** on the machine it runs on. Every change it makes is written to a journal before it is made and can be undone.

> Verity is pre-release software (0.1.x). Install it only on machines you own and are prepared to test on.

## Start here

| Page | For |
|---|---|
| [[Installing]] | Installing, updating and uninstalling |
| [[Getting Started]] | Your first check-up, recording and session |
| [[Screens]] | What each screen in the app does |
| [[Administrator Rights]] | Which features need admin, and the *Restart as administrator* button |
| [[Session Mode]] | Automatic changes while a game runs |
| [[The Lab]] | Testing whether a change really helps |
| [[Undoing Changes]] | Every way to put things back |
| [[Safety and Privacy]] | What Verity never does |
| [[Updates]] | The opt-in update check |
| [[Troubleshooting]] | Common problems and fixes |
| [[FAQ]] | Short answers |
| [[Command Line]] | The `verity` CLI |
| [[Architecture]] | How the service, app and CLI fit together |
| [[Building from Source]] | Developer setup and the release build |

## The loop

1. **Measure:** record how the PC actually performs.
2. **Attribute:** find the specific causes of lost performance, with the data.
3. **Act:** apply only relevant, reversible changes.
4. **Verify:** keep a change only if a controlled test shows a benefit. Otherwise Verity says *no measurable effect*.
