# Autopilot V2: from box to desk

**A new Windows laptop goes from the box to the user's desk without an IT person touching it.
It registers itself, gets a unique name, installs only what is needed to start, waits until it is
really ready, and asks for Windows Hello at a calm, fixed moment.**

This repository is the starting point. The chain is built from five small, independent parts on top
of Windows Autopilot device preparation (Autopilot V2) and Intune. Each part does one job, lives in
its own repository, and can be used on its own.

## The chain

| # | Part | What it does |
|---|---|---|
| 1 | [autopilot-corporate-identifier-registration](https://github.com/AdytaNL/autopilot-corporate-identifier-registration) | The device adds itself to Intune corporate device identifiers, without Intune credentials on the device. |
| 2 | [intune-naming-authority](https://github.com/AdytaNL/intune-naming-authority) | Gives each device a unique, readable computer name; a redeployed device gets its own name back. |
| 3 | [intune-staging-category](https://github.com/AdytaNL/intune-staging-category) | Sets the device category `Staging` during setup, so apps that can wait are held back by an assignment filter, and clears it at the end. |
| 4 | [autopilot-overlay](https://github.com/AdytaNL/autopilot-overlay) | A calm full-screen "your device is being set up" screen at first sign-in, until the essential apps and policies are in place; then one restart. |
| 5 | [trigger-whfb](https://github.com/AdytaNL/trigger-whfb) | Starts Windows Hello for Business at a fixed moment after that restart, once the user has a Primary Refresh Token. |

```
 box ──► 1 register ──► 2 name ──► 3 staging ──► 4 overlay ──► restart ──► 5 Hello ──► desk
```

## Build the whole chain

- **Step by step:** [FULL-CHAIN-SETUP.md](https://github.com/AdytaNL/autopilot-overlay/blob/main/docs/FULL-CHAIN-SETUP.md) walks through all five parts in order, with the Intune settings that tie them together.
- **The story behind it:** [Autopilot V2: from box to desk](https://adyta.nl/en/engineering/autopilot-v2-from-box-to-desk/) (English) · [Autopilot V2: van doos tot bureau](https://adyta.nl/engineering/autopilot-v2-van-doos-tot-bureau/) (Nederlands)

## License

Each part carries its own license in its own repository.

---
Built by [Adyta](https://adyta.nl/en/).
