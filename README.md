# CallDesk Admin

The admin page for the JMJ CallDesk telecalling app. It's one file, `index.html`, served by GitHub Pages. Admins and managers log in with their **JMJ CRM key** (the Access_Key from the CRM Staff tab, the same one the WhatsApp CRM extension uses), or with their mobile number (or email) and PIN.

**What it does**
- **Live monitor:** who's online, on a call, idle or not logged in, plus today's calls, connected calls and talk time for each person. It refreshes every 30 seconds. "Transfer follow-ups" shares an absent telecaller's follow-ups out to the people who are working.
- **Staff & PINs:** add staff, edit them or switch them off; set PINs; save each person's CRM Access_Key; sign someone out of the app on every phone.
- **Leads:** upload Excel or CSV files. Numbers are matched on the last 10 digits across all campaigns: DND and Death leads are skipped, existing leads are merged and reopened, and new leads are shared out by each person's calls per day. You can search, filter, reassign and retag leads.
- **Templates & campaigns:** WhatsApp templates, campaigns, the idle-alert time, the talk-time goal and working hours.

**How it's secured**
- The page holds only Supabase's publishable key, which is designed to be public.
- CRM key login (`admin_login_crm`): the database asks the JMJ CRM (n8n `whoami`) whether the key is valid and the person is Active in the Staff tab. Only CRM Role = Admin, or someone who is already an admin or manager in CallDesk, gets in. 30 wrong keys in 15 minutes pause key logins.
- PIN login (`admin_login`) checks the PIN inside the database. Only admins and managers get in, and 10 wrong PINs lock that number for 15 minutes.
- Every change goes through `admin_*` database functions that check the login session. Sessions end after 12 hours without use.
- Managers can manage telecallers. Only admins can add or change admins and managers.
- The database functions are in `supabase-telecaller-setup.sql`, sections 8 and 9, in the telecaller app's folder.

**Changing the page**
Edit `index.html` on GitHub and commit. GitHub Pages republishes it in about a minute.
