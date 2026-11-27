# LEVELUP RECHARGE — production starter

A real Next.js application structure for deployment on Vercel, using Supabase for authentication and data. This is source code, not a deployed service. Payment and authorised recharge fulfilment are intentionally disabled until real provider accounts, credentials, contracts and server-side integrations are configured.

## Stack
- Next.js App Router + TypeScript
- Vercel hosting (free `*.vercel.app` address initially)
- Supabase Auth, Postgres and Row Level Security
- Google OAuth for customer/admin sign-in

## Local setup
1. Install Node.js 20+ and run `npm install`.
2. Create a Supabase project and copy `.env.example` to `.env.local` with its project URL and anon key.
3. Run `supabase/schema.sql` in the Supabase SQL Editor.
4. In Supabase Authentication > Providers, enable Google and configure Google OAuth client credentials and the callback URL shown by Supabase.
5. Add `http://localhost:3000/auth/callback` to the Supabase allowed redirect URLs.
6. Run `npm run dev` and open `http://localhost:3000`.

## Admin account
The SQL trigger assigns `super_admin` only when the authenticated Google account email is exactly `thomasriba870@gmail.com`. The admin page checks the server-authenticated user and the database role. Do not rely on client-side email checks. If the account already existed before the trigger was installed, promote its matching profile row manually in the Supabase SQL editor after verifying the account owner:

```sql
update public.profiles p set role='super_admin'
from auth.users u
where p.id=u.id and lower(u.email)='thomasriba870@gmail.com';
```

## Deploy to Vercel
1. Push this folder to a private GitHub repository.
2. Import it into Vercel; select Next.js.
3. Add the same `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, and `NEXT_PUBLIC_SITE_URL` environment variables in Vercel. `NEXT_PUBLIC_SITE_URL` should be your Vercel URL.
4. Add the Vercel callback URL to Supabase's allowed redirect URLs and configure Google OAuth's authorised redirect URI to the Supabase callback URL.
5. Deploy.

## Production work still required
- Configure Google OAuth in Supabase and verify the admin account.
- Build admin CRUD forms and audited server-side mutation routes (the admin dashboard currently displays games and orders).
- Select an authorised recharge aggregator for each game; implement server-to-server player lookup, nickname confirmation, fulfilment, retries and webhook reconciliation. Do not use unofficial APIs or mark an ID verified without a successful provider response.
- Select and onboard to a payment gateway suitable for the actual business operator; implement signed webhook verification, idempotency, refunds and reconciliation. Do not store card/UPI credentials.
- Implement checkout and order creation only after the above integrations are ready. The current checkout buttons are deliberately disabled.
- Add support contact details, privacy policy, terms, refund policy, operational monitoring and backups.
- Review platform/payment-provider age and business eligibility requirements; have an eligible adult/business operator complete any required contracts and account verification.

## Important security notes
- Never put a Supabase service-role key, payment secret, or recharge-provider key in a `NEXT_PUBLIC_` variable or browser code.
- RLS is enabled. Public users can read active catalogue data and customers can read only their own orders.
- Before launch, add rate limiting, bot protection, admin audit logs, webhook signature checks, error monitoring and a security review.
