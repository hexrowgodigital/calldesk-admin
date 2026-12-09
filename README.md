# CallDesk Admin

Admin and manager login page for the JMJ CallDesk telecalling app. One file, `index.html`, published with GitHub Pages.

- **Live monitor:** who is online, on a call, idle or absent, with today's calls and talk time; move an absent telecaller's follow-ups to others.
- **Staff & PINs:** add staff, set PINs and CRM keys, switch someone off, sign them out of their phone.
- **Leads:** Excel/CSV upload with duplicate merge (DND/Death never touched), split by calls per day, bulk reassign and retag.
- **Templates & campaigns:** WhatsApp templates, campaigns, idle alert, talk-time goal, working hours.

**Logging in:** paste your JMJ CRM key (the Access_Key from the CRM Staff tab, the same one the WhatsApp CRM extension uses). Only Role = Admin in the CRM, or an admin/manager here, gets in. Mobile number or email + PIN also works.

Login is checked inside the database; every change goes through admin functions that check the session (see `supabase-telecaller-setup.sql`, sections 8 and 9, in the app repo). The page holds only Supabase's publishable key, which is meant to be public.
