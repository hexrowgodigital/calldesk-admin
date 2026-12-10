# CallDesk Admin

The admin page for the JMJ CallDesk telecalling app. It's one file, `index.html`, served by GitHub Pages. Admins and managers log in with their **JMJ CRM key** (the Access_Key from the CRM Staff tab, the same one the WhatsApp CRM extension uses), or with their mobile number (or email) and PIN.

**What it does**
- **Live monitor:** who's online, on a call, idle or not logged in, plus today's calls, connected calls and talk time for each person. It refreshes every 30 seconds. "Transfer follow-ups" shares an absent telecaller's follow-ups out to the people who are working.
- **Staff & PINs:** add staff, edit them or switch them off; set PINs; save each person's CRM Access_Key; sign someone out of the app on every phone.
- **Leads:** upload Excel or CSV files. Numbers are matched on the last 10 digits across all campaigns: DND and Death leads are skipped, existing leads are merged and reopened, and new leads are shared out by each person's calls per day. You can search, filter, reassign and retag leads.
- **Lead groups** (in Leads): named groups of leads, filled from an upload or by ticking leads. Each group is either
  - **given to one telecaller**: every open lead in it is theirs, including leads added later; or
  - **assign as they call**: the leads wait in the group, and each telecaller gets the next one when they tap *Call next* or finish a call, one at a time. A lead taken but not dialled within 2 hours goes back to the group; once dialled it stays with that person. You can limit a group to certain people, and High-priority groups are handed out first.
- **Templates & campaigns:** WhatsApp templates, campaigns, the idle-alert time, the talk-time goal and working hours.
- **Campaign members** (Templates & campaigns → Members, or each person's Campaigns on the Staff page): a campaign with members hands out its leads **as members call**. Its leads that nobody has called yet wait unassigned. Each member gets the next one when they tap *Call next* or finish a call, High-priority campaigns first. When you add members you can also pull the campaign's uncalled leads back from people into the pool. New uploads into such a campaign wait for its members.
- **JMJ attendance sheet** (Staff page → Edit): the first time someone works in the app each day (8 AM – 8 PM), they're marked *Check In* on the attendance sheet under their first name, unless the sheet already has a row for them that day. At 8 PM, everyone still checked in (from the form or the app) is checked out automatically. You can change the name used or switch it off per person; admins are off by default. The live monitor shows "✓ sheet" once they're marked.

**How it's secured**
- The page holds only Supabase's publishable key, which is designed to be public.
- CRM key login (`admin_login_crm`): the database asks the JMJ CRM (n8n `whoami`) whether the key is valid and the person is Active in the Staff tab. Only CRM Role = Admin, or someone who is already an admin or manager in CallDesk, gets in. 30 wrong keys in 15 minutes pause key logins.
- PIN login (`admin_login`) checks the PIN inside the database. Only admins and managers get in, and 10 wrong PINs lock that number for 15 minutes.
- Every change goes through `admin_*` database functions that check the login session. Sessions end after 12 hours without use.
- Managers can manage telecallers. Only admins can add or change admins and managers.
- The database functions are in `supabase-telecaller-setup.sql`, sections 8 to 12 (10 lead groups, 11 campaign members, 12 attendance sheet), in the telecaller app's folder. Until section 10 is run, the page works as before without groups.

**Changing the page**
Edit `index.html` on GitHub and commit. GitHub Pages republishes it in about a minute.
