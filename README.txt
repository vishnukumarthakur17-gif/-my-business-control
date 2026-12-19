MY BUSINESS CONTROL — DEPLOY NOTES

1. This is a separate dashboard app. It does not replace or edit either live website.
2. Supabase project is separate from the DEVA staff portal:
   https://rlrsacfzvnfflyaeyxyk.supabase.co
3. Owner email is restricted in the UI and in database RLS policies:
   vishnukumarthakur17@gmail.com
4. Before deploying, add the final dashboard URL to Supabase Auth > URL Configuration > Redirect URLs.
   Set Site URL to the deployed dashboard URL.
5. Deploy this folder as a NEW Vercel project named my-business-control. Do not import it into the DEVA or Sukoon website projects.
6. Current functionality: owner magic-link login, edit stored business profile, service/prices/area, manually add enquiries, update enquiry status.
7. Important limitation: website publishing/sync and automatic website form collection are NOT connected in this first version.
8. Never add Supabase secret/service-role keys to frontend. The included publishable key is designed for frontend use with RLS.
