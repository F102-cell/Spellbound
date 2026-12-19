Play the game here:

https://f102-cell.github.io/Spellbound/game.html?v=4.6&build=character-customization-v2

The Enemy Guide on the main menu shows each enemy's appearance and attack style.
The Royal Treasury skill tree contains five tiers of purchasable skills.

Online matchmaking, ready-up, private parties, and synchronized PvP require the
Supabase schema in [`supabase-schema.sql`](./supabase-schema.sql) to be applied
to the project. Public matches and invited parties support team PvP (1v1, 2v2,
3v3, and 4v4), free-for-all (2-8 players), and co-op survival (2-4 players).
PvP players complete an Easy survival stage before combat; teams are randomized
for team matches, while every free-for-all player is an opponent. Co-op players
share enemy waves at a selected difficulty from Easy through Impossible.
Friendly fire is off by default and can be enabled for team PvP or co-op.
Variable-size lobbies start when the host starts a ready lobby with at least two
players. Leaving a live match for the main menu applies a 10-minute multiplayer
penalty. Multiplayer leaderboards track total wins separately for each mode.

Community posts and live chat also require a signed-in account and the schema's
community table permissions. Leaderboard updates use Supabase Realtime.

## Code map

The game is a single-page app in [`game.html`](./game.html): styles are in the
`<style>` block, interface markup follows it, and the game logic is in the
inline `<script>`. Keep changes near the owning section rather than adding a
second copy of the same UI or behavior.

- Change the game version and shared-link build label at `GAME_VERSION` and `GAME_BUILD`; keep the play link above in sync with `GAME_VERSION`.
- Adjust main-menu button positions in `homeMenuLayout`.
- Community tabs and their panels are in the `community-sidebar` markup; `showCommunityView` maps each tab to its panel.
- Community score loading and rendering are handled by `loadLeaderboard` and `loadOnlineLeaderboards`.
- Multiplayer behavior and storage require the Supabase setup described above and in [`supabase-schema.sql`](./supabase-schema.sql).
