# EverCare Community Support

Website and admin panel for EverCare Community Support, built with Next.js, Tailwind CSS and Supabase.

## Requirements

- Node.js 20+
- A Supabase project

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env.local` and fill in your Supabase values:

   ```
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_ANON_KEY=
   SUPABASE_SERVICE_ROLE_KEY=
   ```

   The service role key is used only on the server (password changes). Never expose it in client code.

3. Create the database tables by running `supabase-migrations.sql` in the Supabase SQL editor.

4. Create an admin user in Supabase under **Authentication → Users**.

## Development

```bash
npm run dev     # http://localhost:3000
npm run build   # production build
npm run start   # run the production build
npm run lint
```

## Admin panel

Go to `/admin` and sign in with the Supabase admin user. From there you can manage the hero section, services, FAQs, statistics, testimonials, team, site settings and contact submissions.

## Project structure

```
app/            Pages, API routes (app/api) and shared components (app/components)
app/admin/      Admin panel pages
lib/            Supabase client and shared types
public/         Images and static assets
```
