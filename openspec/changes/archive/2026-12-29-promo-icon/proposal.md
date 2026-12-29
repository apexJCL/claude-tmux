## Why

Anthropic sometimes extends usage limits for a while (2x until January 3, 2027). The badge gave no hint of it.

## What Changes

- The reporter leaves a per-account marker while Claude Code caches a non-empty flag named like `tengu_rate_limit_promo_notices`.
- The `week` badge ends in a double chevron while that marker is fresh.

The flag is undocumented and its text is free-form, so only its presence is used: no multiplier or end date is parsed, and `/usage` has the details. A name match on `rate_limit` alone could leave the icon on for good, and `tengu_penguin_mode_promo` stays set after its promo, hence both words. The reporter does the reading, so the badge only tests for a small file on each redraw. An outline (underline and side edges in a complementary colour) was tried first and looked odd in the bar.

## Capabilities

### Modified Capabilities
- `quota-reporting`: adds the promo marker.
- `quota-badge`: adds the promo icon.

## Impact

`bin/claude-tmux-status`, `bin/tmux-claude-widget`, `tests/run.sh`, `docs/screenshots/`, `README.md`. No new dependencies.
