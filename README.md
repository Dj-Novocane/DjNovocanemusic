# DJ Novocane Website

A static website for GitHub Pages with a private admin page.

| File | What it is |
|---|---|
| `index.html` | The public site (Home, Links, About, The Nest, Kindness Matters, Fan Club, Merch, Custom Songs, Song Ideas) |
| `admin.html` | Your back office: edit everything, approve fan photos, manage song orders and ideas |
| `content.json` | All the site text, links, prices, and images. The admin page edits this file for you |
| `images/` | Images you upload from the admin page land here |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. Leave it in |

**How it works**

- **Site content** (text, links, merch, prices, images) lives in `content.json` in your GitHub repo. The admin page saves changes straight to GitHub, and the site updates about a minute later.
- **Fan submissions** (fan photos, kindness stories, song orders, song ideas) go to a free **Supabase** database. The public can *submit* but can't *read* anything except approved photos and stories. Only you, signed in, can see and manage everything else.

---

## Step 1: Put the site on GitHub Pages

1. Go to github.com and click **New repository**. Name it, for example, `djnovocane`. Make it **Public** (free GitHub Pages needs a public repo).
2. Click **uploading an existing file** and drag in **everything** from this folder, including `.nojekyll` and the `images` folder. Click **Commit changes**.
   - Hidden files like `.nojekyll` may not show up in your file browser. If it doesn't upload, click **Add file → Create new file**, name it `.nojekyll`, leave it empty, and commit.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. Wait 1–2 minutes. Your site will be at `https://YOUR-USERNAME.github.io/djnovocane/`
   and your admin at `https://YOUR-USERNAME.github.io/djnovocane/admin.html`

At this point the site works. The forms will say "not switched on yet" until you finish Step 3.

## Step 2: Create a GitHub token (lets the admin page save changes)

1. On GitHub, click your profile picture → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Name: `DJ site admin`. Expiration: up to you (when it expires, just make a new one).
3. **Repository access → Only select repositories →** pick your site repo.
4. **Permissions → Repository permissions → Contents → Read and write.** Leave everything else alone.
5. Click **Generate token** and copy it. It starts with `github_pat_`.
6. Open your `admin.html`, expand **Set up the GitHub connection**, and fill in your username, repo name, branch `main`, and paste the token. Click **Test Connection**.

The token is saved **only in that browser on that device**. It is never put into any file in the repo. Do this again on each device you want to edit from. Never paste the token anywhere else.

## Step 3: Set up Supabase (fan photos, stories, orders, ideas)

1. Go to supabase.com, sign up (free), and click **New project**. Pick any name and a strong database password (save it somewhere safe).
2. When the project is ready, go to **SQL Editor → New query**, paste **the entire SQL block below**, change `YOUR-EMAIL@example.com` to your real email, and click **Run**. You should see "Success."
3. **Create your admin login:** go to **Authentication → Users → Add user → Create new user**. Use the **same email** you put in the SQL, pick a password, and check **Auto Confirm User**.
4. **Turn off public sign-ups:** go to **Authentication → Sign In / Providers** (may be called *Providers* or *Auth settings*) and turn **off** "Allow new users to sign up." This makes sure nobody else can create an account.
5. **Get your keys:** go to **Project Settings → API** (or **Data API / API Keys**). Copy the **Project URL** and the **anon / public** key (NOT the `service_role` or secret key. That one must never go on your site).
6. In GitHub, open `index.html`, click the ✏️ pencil, find the `CONFIG` block near the top, and paste them in:
   ```js
   SUPABASE_URL: "https://abcdefghijkl.supabase.co",
   SUPABASE_ANON_KEY: "eyJhbGciOi...",
   ```
   Commit. Do **the same in `admin.html`**.
7. Wait a minute, open `admin.html`, and sign in with the email/password from step 3.

### The SQL (paste all of it)

```sql
-- =========================================================
-- DJ Novocane site: tables, security rules, and storage
-- Change YOUR-EMAIL@example.com below before running.
-- =========================================================

-- ---------- Who is an admin ----------
create table if not exists public.admins (email text primary key);
insert into public.admins (email) values ('YOUR-EMAIL@example.com') on conflict do nothing;
alter table public.admins enable row level security;   -- no policies = not readable through the API

create or replace function public.is_admin() returns boolean
language sql stable security definer set search_path = public as $$
  select exists (
    select 1 from public.admins
    where lower(email) = lower(coalesce(auth.jwt() ->> 'email', ''))
  );
$$;
grant execute on function public.is_admin() to anon, authenticated;

-- ---------- Tables ----------
create table if not exists public.fan_photos (
  id          uuid primary key default gen_random_uuid(),
  created_at  timestamptz not null default now(),
  status      text not null default 'pending' check (status in ('pending','approved','rejected')),
  name        text not null check (char_length(name) between 1 and 60),
  handle      text check (char_length(handle) <= 40),
  caption     text check (char_length(caption) <= 140),
  image_path  text not null check (image_path like 'fan/%'),
  consent     boolean not null default false
);

create table if not exists public.kindness_stories (
  id          uuid primary key default gen_random_uuid(),
  created_at  timestamptz not null default now(),
  status      text not null default 'pending' check (status in ('pending','approved','rejected')),
  name        text check (char_length(name) <= 80),
  story       text not null check (char_length(story) between 1 and 3000)
);

create table if not exists public.song_orders (
  id               uuid primary key default gen_random_uuid(),
  created_at       timestamptz not null default now(),
  status           text not null default 'new' check (status in ('new','in_progress','delivered','cancelled')),
  name             text not null check (char_length(name) <= 80),
  email            text not null check (char_length(email) <= 120),
  phone            text check (char_length(phone) <= 30),
  tier             text check (char_length(tier) <= 120),
  subject          text not null check (char_length(subject) <= 200),
  occasion         text check (char_length(occasion) <= 60),
  details          text not null check (char_length(details) <= 8000),
  mood             text check (char_length(mood) <= 60),
  genre            text check (char_length(genre) <= 80),
  instruments      text check (char_length(instruments) <= 200),
  vocals           text check (char_length(vocals) <= 40),
  references_text  text check (char_length(references_text) <= 300),
  needed_by        date,
  file_path        text check (file_path is null or file_path like 'orders/%'),
  notes            text
);

create table if not exists public.song_ideas (
  id          uuid primary key default gen_random_uuid(),
  created_at  timestamptz not null default now(),
  status      text not null default 'new' check (status in ('new','reviewed')),
  starred     boolean not null default false,
  name        text check (char_length(name) <= 80),
  title       text not null check (char_length(title) <= 200),
  about       text not null check (char_length(about) <= 4000),
  genre       text check (char_length(genre) <= 120),
  lyrics      text check (char_length(lyrics) <= 4000),
  consent     boolean not null default false
);

-- ---------- Permissions ----------
grant usage on schema public to anon, authenticated;
grant select, insert on public.fan_photos, public.kindness_stories to anon, authenticated;
grant insert on public.song_orders, public.song_ideas to anon, authenticated;
grant select, update, delete on public.fan_photos, public.kindness_stories, public.song_orders, public.song_ideas to authenticated;

alter table public.fan_photos       enable row level security;
alter table public.kindness_stories enable row level security;
alter table public.song_orders      enable row level security;
alter table public.song_ideas       enable row level security;

-- Fan photos: anyone can submit (always as pending), anyone can see APPROVED ones, admin can do anything
create policy "submit fan photo"   on public.fan_photos for insert to anon, authenticated with check (status = 'pending' and consent = true);
create policy "see approved photos" on public.fan_photos for select to anon, authenticated using (status = 'approved');
create policy "admin fan photos"   on public.fan_photos for all to authenticated using (public.is_admin()) with check (public.is_admin());

-- Kindness stories: same pattern
create policy "submit story"        on public.kindness_stories for insert to anon, authenticated with check (status = 'pending');
create policy "see approved stories" on public.kindness_stories for select to anon, authenticated using (status = 'approved');
create policy "admin stories"       on public.kindness_stories for all to authenticated using (public.is_admin()) with check (public.is_admin());

-- Song orders: anyone can submit, ONLY admin can read
create policy "submit order" on public.song_orders for insert to anon, authenticated with check (status = 'new' and notes is null);
create policy "admin orders" on public.song_orders for all to authenticated using (public.is_admin()) with check (public.is_admin());

-- Song ideas: anyone can submit, ONLY admin can read
create policy "submit idea" on public.song_ideas for insert to anon, authenticated with check (status = 'new' and starred = false and consent = true);
create policy "admin ideas" on public.song_ideas for all to authenticated using (public.is_admin()) with check (public.is_admin());

-- ---------- File storage (private bucket) ----------
insert into storage.buckets (id, name, public, file_size_limit, allowed_mime_types)
values ('fan-uploads', 'fan-uploads', false, 10485760,
        array['image/jpeg','image/png','image/webp','audio/mpeg','audio/mp4','audio/m4a','audio/x-m4a','audio/aac','audio/wav','audio/x-wav'])
on conflict (id) do nothing;

-- Anyone can upload into fan/ or orders/
create policy "public upload" on storage.objects for insert to anon, authenticated
  with check (bucket_id = 'fan-uploads' and (storage.foldername(name))[1] in ('fan','orders'));

-- Anyone can view a photo ONLY if its fan_photos row is approved
create policy "view approved fan photos" on storage.objects for select to anon, authenticated
  using (bucket_id = 'fan-uploads' and exists (
    select 1 from public.fan_photos p where p.image_path = storage.objects.name and p.status = 'approved'));

-- Admin can view and delete everything in the bucket
create policy "admin uploads" on storage.objects for all to authenticated
  using (bucket_id = 'fan-uploads' and public.is_admin())
  with check (bucket_id = 'fan-uploads' and public.is_admin());
```

**To add another admin later:** run `insert into public.admins (email) values ('their@email.com');` and create their user under Authentication → Users.

---

## Using the admin page

- **Site Content:** every section of the site has its own form. Change text, add/remove/reorder links, merch, tiers, schedule, and more.
  - **Upload** next to an image field puts the image into your repo's `images/` folder.
  - **Preview** opens the site in a new tab with your unsaved changes (a yellow "PREVIEW" tag shows at the bottom). Images you just uploaded can take about a minute to appear.
  - **Publish** saves to GitHub. The live site updates in about 1 minute.
  - **Advanced: Raw JSON** lets you edit `content.json` directly if you ever need to.
- **Fan Photos / Kindness Stories:** new submissions show as **Pending**. Click **Approve** to put them on the site, **Reject** to hide them, or **Delete** to remove them for good.
- **Song Orders:** click any order to see everything they wrote, open their attachment, change the status (New → In Progress → Delivered), and keep private notes. **Export CSV** downloads the list.
- **Song Ideas:** star the good ones, mark them read, filter, and export.
- The tab badges show how many items are waiting.

**Icons available** for socials and link buttons: `tiktok, instagram, spotify, applemusic, youtube, venmo, paypal, cashapp, facebook, x, soundcloud, twitch, music, shop, star, heart, mail, link, idea`.

**Internal links** you can use in any URL field: `#home #links #about #nest #kindness #fanclub #merch #custom-song #song-ideas #privacy #terms`.
Tip: put `https://YOUR-USERNAME.github.io/djnovocane/#links` in your TikTok and Instagram bios. That's your link-in-bio page.

---

## Optional extras

**Get an email when a new song order comes in.** In Supabase go to **Database → Webhooks → Create a new hook**, table `song_orders`, event **Insert**, type **HTTP Request**, and point it at a free automation tool's webhook URL (Zapier, Make, or Pipedream) that sends you an email. Or just check the badge on the Song Orders tab.

**Custom domain (like djnovocane.com).** Buy the domain, then in GitHub **Settings → Pages → Custom domain** enter it and follow GitHub's DNS instructions (a `CNAME` record pointing to `YOUR-USERNAME.github.io`). Check **Enforce HTTPS** once it's available. Nothing in the code needs to change.

**Payments.** If you take money for custom songs through Venmo, use a **Venmo business profile** or a PayPal/Stripe payment link. Personal Venmo accounts aren't meant for selling goods and services.

---

## Good to know

- Supabase's free tier pauses a project after about a week with **no activity**. Regular visitors keep it awake. If it ever pauses, log in to Supabase and click **Restore**.
- Photos are resized in the visitor's browser before upload (max 1600px) to keep storage small. The free tier includes 1 GB of file storage.
- Fan photos are stored in a **private** bucket. Pending photos can't be viewed by the public. They only appear once you approve them.
- If someone uploads a photo but the form fails partway, a stray file can be left in storage. You can clear those any time in Supabase → Storage.
- Keep your GitHub token and Supabase password private. The Supabase **anon** key in the HTML is meant to be public. The security rules above are what protect your data.
