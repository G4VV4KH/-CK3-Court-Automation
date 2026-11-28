# Court Automation

## At a glance

- 🟢 **Version 0.3.2** · Targets CK3 **1.21.0.3**.
- 🟢 **Standalone:** no other mod required.
- 🟢 Fill vacancies, maintain court and knight rosters, or set vacancy policies in bulk.
- 🟢 **Languages:** English, French, German, Japanese, Korean, Polish, Russian, Simplified Chinese and Spanish.
- 🟢 Optional Court Jester exclusion; conservative AI assistance enabled by default.
- 🔴 Creates characters without a recruitment fee. Court positions retain normal salaries.
- 🔴 Automatic knight recruitment clears and locks personal knight filters while enabled.
- 🔴 Covers vanilla court positions, including merchant associates and the Roman Censor when available. Adventurer camp offices and mod-added positions are outside its scope.

## A court ready to serve

As your realm grows, give each vacancy to the courtier best suited to it.

## Fill and maintain your court

**Fill court now** and **Court Init** fill vacancies with the best eligible candidates, specialised positions first. Existing holders keep their jobs.

If nobody qualifies, a random courtier is created with mandatory qualifications; low aptitude is possible. Positions fill to normal capacity. Favored Minister needs an existing eligible councillor; Garuda needs an actual knight within the knight limit.

**Keep court filled** suspends native policies, fills vacancies even while paused, then checks daily for unlocks, dismissals and deaths. Turning it off restores each included position's prior policy, including mixed settings.

## Leave the Court Jester to you

**Exclude the Court Jester** (default: unchecked) skips Court Init, Fill court now, Keep court filled and bulk policy changes for this position. Serving jesters stay; manual/native appointments remain available.

Excluding it while Keep court filled is on restores its pre-automation native policy. The exclusion follows your player character through inheritance.

## Native vacancy policies

Under **Advanced: native policies**, choose no automation, suggestions, best candidate, or best candidate with a notification if nobody qualifies. Bulk changes skip excluded positions.

Turn off Keep court filled to change policies in bulk. An excluded jester keeps a separate native policy.

## Keep your knights filled

**Keep knights filled** recruits missing knights and checks daily. It resets minimum prowess to zero, clears house, dynasty and vassal-rank restrictions, and enables all permission checkboxes. These controls stay locked while enabled.

Random newcomers must serve and may be weak. Mandatory cultural, religious and other requirements apply. Existing individual knight statuses stay unchanged. Recruitment starts after filter reset, even while paused.

Turning this off unlocks the filters without restoring their old values. **Bare Knights** remains a one-time recruitment decision while places are empty and no filter reset is pending.

## Plan your court budget

Salary estimates show monthly base costs and increases for included vacancies, by currency. An excluded jester vacancy adds nothing; an existing salary stays included. Personal discounts can change results; paid tasks are excluded.

## Help for AI courts

A game rule enables conservative AI help: up to two missing knights and one affordable court candidate yearly. Existing eligible candidates take precedence; normal AI decides appointments. Favored Minister and Garuda are excluded.

## Getting started

1. Enable Court Automation and play a landed ruler or the owner of a merchant company.
2. Open **Court → Court positions → Court tools**.
3. Use **Fill court now**, enable either maintenance option, or check **Exclude the Court Jester** to handle that position separately.
4. Open **Advanced: native policies** for bulk changes while Keep court filled is off. Court Init and Bare Knights also remain in Decisions.

## Compatibility and load order

No other mod is required. Normal ruler and DLC unlocks apply.

The mod modifies `gui/window_court.gui` and `gui/window_knights.gui`. Other replacements need a compatibility patch; load order alone cannot combine them. Changed eligibility, salaries, capacities or knight rules can affect results. No general overhaul compatibility is guaranteed.

## Saves and known limits

Removing the mod does not undo characters, appointments or native settings. Turn off Keep court filled first to restore saved policies. Turning off Keep knights filled leaves filters reset.

Preferences and saved court policies follow your player character through inheritance. An error stops the affected automatic action; inspect your court before retrying.

Each vacancy gets the best remaining candidate in a fixed order. Mutually exclusive jobs can compete for the same person.

## Feedback and support

Report CK3 version, enabled mods, ruler culture/government, control or decision used, and affected position or knight requirement.

[Report an issue on GitHub](https://github.com/G4VV4KH/-CK3-Court-Automation/issues)

Email: g4vv4kh@gmail.com

### [Want to support my work? Donate on Ko-fi 💛](https://ko-fi.com/g4vv4kh)

## Find this mod elsewhere

- [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3814028714)
- [Paradox Mods](https://mods.paradoxplaza.com/mods/162080/Any)
- [Nexus Mods](https://www.nexusmods.com/crusaderkings3/mods/408)
- [GitHub](https://github.com/G4VV4KH/-CK3-Court-Automation)

## My other mods

### Standalone mods

- [Parley: The Negotiating Table](https://steamcommunity.com/sharedfiles/filedetails/?id=3811090081) — negotiate diplomatic agreements.
- [Marriage Calculation Assistant](https://steamcommunity.com/sharedfiles/filedetails/?id=3811100163) — compare and sort marriage candidates.
- [Your Own Hegemony](https://steamcommunity.com/sharedfiles/filedetails/?id=3811201582) — found a custom hegemony.
- [Vassalization Extended](https://steamcommunity.com/sharedfiles/filedetails/?id=3813943691) — choose Forced Vassalization terms without a county limit.
- [Nomad Autorefill](https://steamcommunity.com/sharedfiles/filedetails/?id=3814793283) — automatically reinforce nomadic Men-at-Arms using herd or gold.
- [Tax Collection Automation](https://steamcommunity.com/sharedfiles/filedetails/?id=3815381275) — automatically assign tax collectors and optimize tax jurisdictions.
- [Council Assignment Automation](https://steamcommunity.com/sharedfiles/filedetails/?id=3815689627) — automate council appointments and optimize councillor assignments.
- [Strategist Assistant](https://steamcommunity.com/sharedfiles/filedetails/?id=3827659479) — plan armies, recruitment and wars.
- [Title Domination](https://steamcommunity.com/sharedfiles/filedetails/?id=3828276945) — proclaim uncreated titles through diplomacy and war.
- [Accolade Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3836819350) — choose accolade attributes or knights first and set rank limits.
- [Traitor Trials](https://steamcommunity.com/sharedfiles/filedetails/?id=3843236809) — judge defeated rebels after a war.
- [Siege Reworked](https://steamcommunity.com/sharedfiles/filedetails/?id=3847315392) — storm forts, lead sorties and negotiate surrender.

### Compatibility patches

- [[compatch] CAA + CA](https://steamcommunity.com/sharedfiles/filedetails/?id=3816373375) — use Council Assignment Automation and Council Autopilot together.
- [[compatch] SA + NA](https://steamcommunity.com/sharedfiles/filedetails/?id=3846587662) — use Strategist Assistant and Nomad Autorefill in the same Military window.

## Credits

Mod-specific code, interface additions, translations, and publication text were generated with AI. Cover artwork was generated with AI.

Court-window integration adapts CK3 interface definitions by Paradox Interactive.

## Gallery

Authentic in-game screenshots supplied by the mod's author.

![Court tools in the Court panel](publishing/media/GALLERY/01-court-tools.jpg)

![Automation policies for the available court positions](publishing/media/GALLERY/02-automation-policy.jpg)

![Court Init with current salaries and the staffing estimate](publishing/media/GALLERY/03-court-init-salaries.jpg)

![Bare Knights recruitment decision](publishing/media/GALLERY/04-bare-knights.jpg)

## Contributing

See [developer notes](dev.md) for implementation and verification details.
