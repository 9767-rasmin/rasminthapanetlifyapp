# StudentSpend — Student Expense Tracker

A beginner-friendly single-page website built with HTML, CSS, JavaScript, Supabase Auth and the existing `expenses` table.

## Run it
1. Extract the ZIP.
2. Open this folder in VS Code.
3. Install the Live Server extension.
4. Right-click `index.html` → Open with Live Server.
5. Create an account or sign in.

## Supabase setup
This project is configured for the existing Supabase project `my-react-app`.
It uses the public publishable key in browser code (never a service-role key).
The app uses the existing `workspaces` and `expenses` tables and their Row Level Security policies.

## Important notes
- Expense records are stored in Supabase.
- Monthly allowance is saved in this browser's local storage per signed-in user; it is not yet synced between devices.
- If email confirmation is enabled, confirm the signup email before signing in.
- Set the correct Site URL and allowed redirect URLs under Supabase Authentication → URL Configuration for your local and deployed website.
