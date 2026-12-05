# Leaderboard setup

The game now asks for a name before starting and records each completed score.
Without a backend configuration it shows scores saved in the current browser only.
To share one leaderboard across all visitors, connect a Supabase project:

1. Create a Supabase project and open its **SQL Editor**.
2. Run the contents of [`leaderboard.sql`](leaderboard.sql).
3. In `index.html`, add this before the main game `<script>` block (the one that starts with `// images are stored once and reused everywhere`):

   ```html
   <script>
   window.BOK_LEADERBOARD = {
     url: 'https://YOUR-PROJECT.supabase.co',
     anonKey: 'YOUR-SUPABASE-ANON-KEY'
   };
   </script>
   ```

   Use the project's **Project URL** and **anon/public key** from Supabase settings. Never put a `service_role` key in this page.
4. Deploy the updated `index.html` and reload the page.

Names and scores are public on the leaderboard. The public insert policy is
suitable for a casual game, but browser-submitted scores can be spoofed. A
trusted competition would need server-side score validation and abuse controls.
