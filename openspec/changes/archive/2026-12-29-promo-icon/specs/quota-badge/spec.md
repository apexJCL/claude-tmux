## ADDED Requirements

### Requirement: Promo Icon

While the displayed account's promo marker (`~/.cache/claude-tmux/promo`, or `promo-<name>`; see quota-reporting) holds an epoch second at most 86,400 seconds old, the `week` label SHALL end in `<raised> `, where `<raised>` is U+F013F (nf-md-chevron_double_up), in the badge's text colour. For an account without a 5-hour window it SHALL take the place of the label's last two padding cells, so the width doesn't change; otherwise it SHALL be appended, and the gauge SHALL span the longer label. `session` SHALL NOT change. The badge SHALL NOT read Claude Code's own files.

#### Scenario: Account without a 5-hour window

- **GIVEN** a fresh marker, 5-hour usage `-1` and 7-day usage 26%
- **WHEN** `week` renders
- **THEN** the icon sits at the right edge, and the width and the centred `26%` are as without it

#### Scenario: Account with a 5-hour window

- **GIVEN** a fresh marker and 7-day usage 41% resetting on 21 September
- **WHEN** `week` renders
- **THEN** the label reads ` <logo> 41% │ <calendar> 09/21 <raised> `

#### Scenario: Promo of another account

- **GIVEN** a fresh marker for `personal` only
- **WHEN** `work` is displayed
- **THEN** the badge has no icon

#### Scenario: Stale or malformed marker

- **GIVEN** a marker older than 86,400 seconds, or one that isn't a number
- **WHEN** the badge renders
- **THEN** it has no icon
