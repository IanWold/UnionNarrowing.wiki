| ID | Kind | Category | Default | What it does | Fix |
|---|---|---|---|---|---|
| UN0001 | Suppression | | | Suppresses CS8509 on a switch expression whose unhandled cases earlier code ruled out | |
| UN0011 | Suppression | | | Suppresses CS8846, the same warning when an arm with a `when` clause might cover what's missing | |
| UN0012 | Suppression | | | Suppresses CS8655 (null not handled) when earlier code ruled out null | |
| UN0013 | Suppression | | | Suppresses CS8847, the same warning when an arm with a `when` clause might cover null | |
| UN0008 | Suppression | | | Suppresses IDE0072 (populate switch expression) on a switch over a union or closed hierarchy | |
| UN0009 | Suppression | | | Suppresses IDE0010 (populate switch statement) on a switch that handles every remaining case | |
| [UN0002](Analyzers#un0002-cases-fall-through-to-a-throwing-default) | Analyzer | Reliability | Warning | A throwing default (or final `else`, or a `throw` after the switch) catches cases the switch doesn't otherwise handle | [Name the cases](Analyzers#name-the-cases-un0002) |
| [UN0003](Analyzers#un0003-default-union-holds-no-case) | Analyzer | Reliability | Info | A default union value, which holds no case | |
| [UN0004](Analyzers#un0004-switch-arm-case-or-test-cant-match) | Analyzer | Style | Info | An arm, case label or type test can't match, because earlier code ruled out its cases | Remove it |
| [UN0005](Analyzers#un0005-switch-on-or-test-the-union-not-its-value) | Analyzer | Usage | Info | A switch or test on `union.Value` that could be on the union itself | Switch on the union |
| [UN0006](Analyzers#un0006-array-of-unions-holds-elements-with-no-case) | Analyzer | Reliability | Info | An array whose elements are, or are reset to, default unions | |
| [UN0007](Analyzers#un0007-union-member-can-be-left-holding-no-case) | Analyzer | Reliability | Info | A union member (or a member of a struct with a union inside) that some constructor can leave as default | [Make it required](Analyzers#make-it-required-un0007) |
| [UN0010](Analyzers#un0010-union-can-come-back-as-default) | Analyzer | Reliability | Info | A call that can fall back to a default union | |
| [UN0014](Analyzers#un0014-boxed-union-never-matches-a-case) | Analyzer | Usage | Warning | A type test, cast, `Equals` or `GetType()` on a boxed union, as though it were what it holds | [Look at what it holds](Analyzers#look-at-what-it-holds-un0014) |
| [UN0015](Analyzers#un0015-union-formatted-as-text-shows-its-type-name) | Analyzer | Usage | Info | A union formatted as text, which shows its type name | [Format its Value](Analyzers#format-its-value-un0015), [Override ToString](Analyzers#override-tostring-un0015-un0019) |
| [UN0016](Analyzers#un0016-throwing-default-only-catches-cases-added-later) | Analyzer | Reliability | Info | A throwing default on a switch that handles every case | Remove it |
| [UN0018](Analyzers#un0018-default-struct-holds-a-union-with-no-case) | Analyzer | Reliability | Info | The default of a struct or tuple with a union inside, which holds no case | |
| [UN0019](Analyzers#un0019-records-tostring-shows-a-union-members-type-name) | Analyzer | Usage | Info | A record whose generated `ToString` prints a union member as its type name | [Override ToString](Analyzers#override-tostring-un0015-un0019) |
| CS8509, CS8846, CS8655, CS8847 | Code fix | | | | [Add missing arms](Analyzers#add-missing-arms-cs8509-cs8846-cs8655-cs8847) |
| IDE0010 | Code fix | | | | [Add missing cases](Analyzers#add-missing-cases-ide0010) |
| CS0161, CS1643, CS0165 | Code fix | | | | [Add a throwing default](Analyzers#add-a-throwing-default-cs0161-cs1643-cs0165) |

The analyzers report at Info, so they show up as suggestions in the editor, except two warnings: UN0002, because the default it reports hides a case the switch is missing, which is what CS8509 would otherwise say, and UN0014, because the code it reports never does what it looks like. To see the others in builds, to make them fail a build, or to turn one off, set their severity in `.editorconfig`:

```ini
[*.cs]
dotnet_diagnostic.UN0003.severity = warning
dotnet_diagnostic.UN0006.severity = warning
dotnet_diagnostic.UN0016.severity = none
```
