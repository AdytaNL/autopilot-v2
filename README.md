# Autopilot V2: from box to desk

**A new Windows laptop goes from the box to the user's desk without anyone from IT touching it.
It registers itself, gets a unique name, installs only what it needs to get started, waits until it is
really ready, and asks for Windows Hello at a calm, fixed moment.**

This repository is the starting point. The chain is built from five small, independent parts on top
of Windows Autopilot device preparation (Autopilot V2) and Intune. Each part does one job, lives in
its own repository, and can be used on its own.

## The problem: the desktop arrives before the laptop is ready

Picture a new colleague on a Monday morning. The laptop arrives in its box. They unpack it, connect
to Wi-Fi and sign in with their work account. Autopilot device preparation takes over, and a few
minutes later they see the desktop. So far, so good.

Then the trouble starts. Half the apps they need aren't there yet. A notification pops up saying something is
installing, then another. Halfway through their first email, Windows asks them to set up a PIN. The computer
still has a name like DESKTOP-something, because the real name only takes effect after a restart.
Ten minutes in, they call the helpdesk: "It doesn't work."

Nothing is broken. This is how device preparation is designed. During setup it installs only the apps
and scripts you select in the device preparation policy. Everything else assigned to the device
group installs after the deployment has finished, and policies may land during or after it
([Microsoft Learn](https://learn.microsoft.com/autopilot/device-preparation/overview)). So the user
reaches the desktop while the laptop is still finishing its own setup.

I wanted that Monday morning to go differently. The laptop should arrive at the desk ready for work,
with nobody from IT standing next to it. So I built the parts that make that happen, one job each.

## The idea: a new colleague's first day

Think of the laptop as a new colleague on their first day at a well-run office. Nobody throws them
in at the deep end. A good first day has a fixed order:

1. **Reception puts them on the staff list.** From now on the building knows they belong here.
2. **They get a name badge.** A proper name, not "the new one", and never the same name as someone
   else.
3. **The post room holds the non-urgent parcels.** Only what they need today goes to their desk. The
   rest waits until they have settled in.
4. **They wait in a comfortable room while their desk is set up.** Someone tells them how long it
   will take. When everything is ready, the door opens.
5. **Then they get their own key.** Not in the middle of the chaos, but once they are at a finished
   desk.

Each step of that first day is one part of the chain. Here they are, in the order the laptop meets
them.

```
 box ──► 1 register ──► 2 name ──► 3 staging ──► 4 overlay ──► restart ──► 5 Hello ──► desk
```

## The five parts

### 1. On the staff list: registration

[autopilot-corporate-identifier-registration](https://github.com/AdytaNL/autopilot-corporate-identifier-registration)

**What it does.** The laptop adds itself to Intune's list of company devices, the **corporate
device identifiers**. For a Windows device, each entry holds the manufacturer, the model and the
serial number.

**Why it's there.** When you block personal devices in Intune, that list decides who gets in. Intune
checks it at the moment a device enrols. A device set up with device preparation that isn't on the
list at that moment counts as personal and is refused.
Keeping that list by hand means a CSV upload for every new device. The common script-based
alternative puts a credential with write access to Intune on every laptop. This part does neither:
the laptop signs a short request and sends it to an Azure Function, a small piece of code in Azure.
That Function writes to Intune with its own identity in Azure, a managed identity. Nothing on the
laptop can sign in to Intune or Graph.

**What you see when it works.** The device is listed under Devices > Enrollment > Corporate device
identifiers in Intune. A device that comes back, for example after a reset, is recognised and
nothing is added twice. The registration README also explains how to make a block on personal
devices work from day one.

### 2. A name badge: naming authority

[intune-naming-authority](https://github.com/AdytaNL/intune-naming-authority)

**What it does.** Every laptop gets a unique, readable computer name during setup, such as
`NB-ABCD-2612A`: the type, the organisation, the month and a letter. A central register in Azure
hands out the names.

**Why it's there.** A name with a running sequence tells you at a glance what a device is and how
old it is. Keeping such a sequence by hand fails as soon as two laptops are set up at the same time:
both pick the same "next free" name. Here, a name is reserved in the register before it is handed
out. Only one request can win a reservation. Ten laptops being set up at the same moment each get
their own name. A laptop that is wiped and set up again months later gets its old name back,
recognised by its serial number. The laptop holds no Intune rights; the Function reads Intune with
its own identity.

**What you see when it works.** The new name takes effect after the restart at the end of the overlay
(part 4). The log `Set-ComputerName.log` on the device shows which name it got.

### 3. Holding the post: staging category

[intune-staging-category](https://github.com/AdytaNL/intune-staging-category)

**What it does.** During setup, the laptop gets the Intune **device category** `Staging`. Think of
it as a "not just yet" sign on the device. Apps that can wait carry an **assignment filter** in
Exclude mode on that category, so Intune skips the laptop for those apps while the sign is
up. The overlay (part 4) takes the sign down: it clears the category as soon as every check is
green, or, as a fallback, when its countdown reaches the last two minutes (`MinimumSeconds`). The apps that were waiting then arrive at the next
check-in.

**Why it's there.** Without it, every app that isn't selected in the policy starts installing just
as the user reaches the desktop and wants to start working. A separate device group can't hold
back apps that are assigned to user groups; a filter can. The Graph work is done by an Azure
Automation runbook with its own identity. The laptop only knows the address of a webhook.

**What you see when it works.** During setup, the Intune device shows the category `Staging`. After
the overlay, the category is empty again and the held-back apps arrive.

### 4. The waiting room: overlay

[autopilot-overlay](https://github.com/AdytaNL/autopilot-overlay)

**What it does.** At the first sign-in, a calm, full-screen "your device is being set up" screen
covers the desktop, with a countdown and a progress bar. The sign-in during OOBE, the first-time
setup screens, carries straight through: no second sign-in. Behind the screen, the laptop finishes
its setup. The overlay waits until every check in one configuration file, `overlay.ini`, is green, or
until a maximum time has passed. Then it removes the `Staging` category and restarts the laptop
once.

**Why it's there.** It keeps the user out of a half-finished desktop. Microsoft's own option for this
phase, the desktop onboarding experience in Company Portal, shows the progress and lets users start
working while setup continues
([Microsoft Learn](https://learn.microsoft.com/autopilot/device-preparation/overview)). The overlay
takes the opposite approach on purpose: ready first, then work. What "ready" means is yours to define in `overlay.ini`. The scripts are the same for
every organisation.

**What you see when it works.** The countdown appears seconds after the first sign-in. When every
check is green, the timer jumps to 2:00. At zero the laptop restarts, and the
overlay does not come back.

### 5. The key to their own desk: Windows Hello

[trigger-whfb](https://github.com/AdytaNL/trigger-whfb)

**What it does.** It starts the Windows Hello for Business setup at a fixed moment: after the restart
that ends the overlay, full screen, once the user has a Primary Refresh Token (PRT), their Entra
sign-in token. If the token doesn't show up, it carries on after 60 seconds at most.

**Why it's there.** Left to itself, Windows asks for a Windows Hello PIN right after sign-in, even
when the laptop is still in the middle of its setup. I switch that off for the device with an Intune
policy and ask the question myself, at a calm moment. Until Windows Hello is set up for that user,
TriggerWHfB comes back at every sign-in.

**What you see when it works.** After the restart, the user signs in and the Windows Hello setup
opens full screen. From then on, it doesn't start again for that user.

## Build the whole chain

Each part works on its own, so you can start with the one that solves your biggest headache. To
build the whole chain, set the parts up in this order: registration, naming authority, staging
category, TriggerWHfB, and the overlay last. The overlay comes last because its `overlay.ini` needs
the `Staging` webhook address and the TriggerWHfB marker.

- **Step by step:** [FULL-CHAIN-SETUP.md](https://github.com/AdytaNL/autopilot-overlay/blob/main/docs/FULL-CHAIN-SETUP.md) walks through all five parts in order, with the Intune settings that tie them together: the groups, the assignments and the device preparation policy.
- **The story behind it:** [Autopilot V2: from box to desk](https://adyta.nl/en/engineering/autopilot-v2-from-box-to-desk/) (English) · [Autopilot V2: van doos tot bureau](https://adyta.nl/engineering/autopilot-v2-van-doos-tot-bureau/) (Nederlands)

| # | Part | What it does |
|---|---|---|
| 1 | [autopilot-corporate-identifier-registration](https://github.com/AdytaNL/autopilot-corporate-identifier-registration) | The device adds itself to Intune's corporate device identifiers, without Intune credentials on the device. |
| 2 | [intune-naming-authority](https://github.com/AdytaNL/intune-naming-authority) | Gives each device a unique, readable computer name; a redeployed device gets its own name back. |
| 3 | [intune-staging-category](https://github.com/AdytaNL/intune-staging-category) | Sets the device category `Staging` during setup, so apps that can wait are held back by an assignment filter; the overlay clears it when it finishes. |
| 4 | [autopilot-overlay](https://github.com/AdytaNL/autopilot-overlay) | A calm full-screen "your device is being set up" screen at first sign-in, until the essential apps and policies are in place; then one restart. |
| 5 | [trigger-whfb](https://github.com/AdytaNL/trigger-whfb) | Starts Windows Hello for Business at a fixed moment after that restart, once the user has a Primary Refresh Token. |

## What you can do now

Hand a sealed box to a new colleague and let them open it at their own desk. The laptop puts itself
on your company list, picks up a proper name, keeps the non-urgent apps for later, waits behind a
calm screen until it is really ready, restarts once, and only then asks for a PIN. The user's first
real look at the desktop shows a laptop that is ready for work. And nobody from IT had to be in the room.

## License

Each part carries its own license in its own repository.

---
Built by [Adyta](https://adyta.nl/en/).
