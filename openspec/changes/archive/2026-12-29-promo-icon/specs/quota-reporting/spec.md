## ADDED Requirements

### Requirement: Promo Marker

On each run the reporter SHALL read the feature flags Claude Code caches in `.claude.json` (in `CLAUDE_CONFIG_DIR`, or in `$HOME` when that is unset or empty): `cachedFeatureFlags`, else `cachedGrowthBookFeatures`. A promo is running when any flag's name contains both `rate_limit` and `promo` and its value is not null, `false`, `0`, or an empty string, list or object. The flags are undocumented, so the reporter SHALL NOT interpret the value any further.

While a promo is running, the reporter SHALL write the current epoch second to `~/.cache/claude-tmux/promo` (`promo-<name>` for any account but `personal`), through a temporary file and a rename. When none is, it SHALL delete that file. When the flags cannot be read, it SHALL leave the file as it was.

#### Scenario: Promo flag set

- **GIVEN** `cachedGrowthBookFeatures.tengu_rate_limit_promo_notices` is a non-empty list, whatever its text
- **WHEN** the reporter runs for `personal` at epoch second `T`
- **THEN** `~/.cache/claude-tmux/promo` contains `T`

#### Scenario: Flag renamed

- **GIVEN** the `work` account's only promo flag is `tengu_new_rate_limit_promo`, set to `true`
- **WHEN** the reporter runs for `work`
- **THEN** `~/.cache/claude-tmux/promo-work` is written

#### Scenario: Promo over

- **GIVEN** a marker, and a promo flag that is missing, `false` or an empty list
- **WHEN** the reporter runs
- **THEN** the marker no longer exists

#### Scenario: Unrelated flags

- **GIVEN** only `tengu_penguin_mode_promo` and `tengu_rate_limit_options` are set
- **WHEN** the reporter runs
- **THEN** there is no marker

#### Scenario: Flags unreadable

- **GIVEN** a marker, and a `.claude.json` that is missing or not valid JSON
- **WHEN** the reporter runs
- **THEN** the marker is left as it was
