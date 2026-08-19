# MONEYLEND — Setup Guide

## 1. Create a Supabase project
1. Go to https://supabase.com and create a free project.
2. Once created, go to **Project Settings > API**. Copy the **Project URL** and the **anon public** key.
3. Open `config.js` and paste them in:
   ```js
   const SUPABASE_URL = "https://YOUR_PROJECT_REF.supabase.co";
   const SUPABASE_ANON_KEY = "YOUR_ANON_PUBLIC_KEY";
   ```

## 2. Set up the database
1. In Supabase, go to **SQL Editor > New query**.
2. Paste the entire contents of `supabase-schema.sql` and run it.
   This creates the `profiles` and `loan_applications` tables with row-level
   security so applicants can only see their own data, and admins can see everything.

## 3. Create the document storage bucket
1. Go to **Storage > Create bucket**. Name it exactly `loan-documents`. Keep it **private**.
2. Go to the bucket's **Policies** tab and add two policies:
   - **Upload**: allow `INSERT` for authenticated users where
     `auth.uid()::text = (storage.foldername(name))[1]`
   - **Admin read**: allow `SELECT` for authenticated users where the
     requesting user's profile role is `admin` (see commented SQL at the
     bottom of `supabase-schema.sql` for the exact policy expression).

## 4. Create your admin account
1. Open `index.html` in a browser and register a normal account with your email.
2. Check your email and confirm it (Supabase sends a confirmation link by default).
3. Back in Supabase, go to **SQL Editor** and run:
   ```sql
   update profiles set role = 'admin' where email = 'youradmin@example.com';
   ```
4. Now log in at `admin.html` with that account — you'll see the applications dashboard.

## 5. Host it
Any static host works since there's no server to run — Netlify, Vercel,
GitHub Pages, or Cloudflare Pages all support drag-and-drop deploys of
these files (`index.html`, `admin.html`, `styles.css`, `app.js`,
`admin.js`, `config.js`).

## Before accepting real applications
This build handles accounts, applications, file uploads, and admin review —
but going live with real loan applicants in Nigeria has legal requirements
this template doesn't cover:
- **CBN licensing** for lending activities, and compliance with the
  **Federal Competition and Consumer Protection Commission (FCCPC)**
  digital lending guidelines.
- **NDPR** (Nigeria Data Protection Regulation) compliance for handling
  applicants' personal and financial data.
- A real privacy policy, terms of service, and disclosed APR/fees — the
  "12% rate" in the current copy is a placeholder and needs a real,
  disclosed calculation.
- Email verification and password-reset flows are Supabase defaults, but
  you should still add rate-limiting on the application form to prevent abuse.
