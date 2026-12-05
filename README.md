# Cave Rocket web setup

This folder is a static Vercel deployment for the game. Multiplayer rooms use Supabase Realtime presence and broadcast; no database tables or server code are required for the current room/race prototype.

## Connect Supabase

1. Create a Supabase project.
2. In the project dashboard, copy the Project URL and the **publishable** key.
3. Put those values in `config.js` as `supabaseUrl` and `supabasePublishableKey`.
4. Keep the key type `sb_publishable_...` (or the legacy public `anon` key). Never use `sb_secret_...` or `service_role` in this browser game.
5. In Supabase, make sure Realtime is enabled. This game uses public channels named `cr-<room code>`; anyone who knows a room code can join it.

For local play, serve this folder over HTTP (for example, run `npx serve .` from this directory), then open the local URL in two browser windows and join the same room code. Direct `file://` opening is not supported because the page loads the Supabase browser SDK as an ES module.

## Deploy to Vercel

1. Import the Git repository into Vercel.
2. Use the repository root as the project **Root Directory** (`.`).
3. Use the **Other** framework preset, with no build command and `.` as the output directory.
4. Deploy and open the resulting URL.

The Supabase publishable key is intended for client-side use, but room messages are currently client-authoritative. Do not use race results for prizes or paid competition until an authoritative server validates movement, finishes, and rewards. Add rate limits or private, authenticated rooms before opening the rooms to a large public audience.

## Costs

Supabase currently lists a free Realtime tier with 2 million messages and 200 peak connections; projects on the free plan can pause after a week of inactivity. Vercel's Hobby plan is for personal, non-commercial use, so a monetized deployment needs a commercial plan or a different host.
