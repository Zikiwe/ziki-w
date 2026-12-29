ZIKI W — NEW SUPABASE-CONNECTED STARTER

FILES
1. index.html — website structure
2. style.css — visual design
3. app.js — authentication and marketplace frontend
4. config.js — your Supabase URL and public key
5. README.txt — setup instructions and database SQL

IMPORTANT
This is a real Supabase-connected foundation, not demo mode. Authentication, profile creation, seller approval, product submissions, image uploads, approved product browsing, notifications, adverts and basic admin review require the SQL below. Payment collection, automatic membership charging, checkout settlement, dispute workflows, moderation actions, seller contact display and email/domain verification are not yet implemented. Do not advertise those as live until integrated and tested.

STEP 1 — SUPABASE
Create a new Supabase project. Wait until its database is ready. In Project Settings > API, copy the Project URL and the Publishable key (or legacy anon/public key). Never use the service_role/secret key in the website.

STEP 2 — DATABASE
Open SQL Editor > New query in Supabase. Paste and run the complete SQL below. It creates the tables, policies, storage bucket and founder-claim function.

STEP 3 — CONFIG
Open config.js in SPCK. Replace only the two placeholder values with your Project URL and public Publishable/anon key. Keep the quotation marks. Save.

STEP 4 — FOUNDER ACCESS
Before running the SQL, replace the text FOUNDER_SETUP_CODE_CHANGE_THIS with a long private code of your own choosing (at least 24 random characters). Keep it private. After you create your own account and log in, open Profile and tap Founder setup. Enter the private code you inserted into the SQL script. This claim succeeds only if no admin exists. Do not share the code.

STEP 5 — AUTH EMAIL
For easiest initial testing, Supabase Authentication > Providers > Email must be enabled. If email confirmation is enabled, confirm the signup email before logging in. For a published website, configure the correct Site URL and Redirect URLs in Authentication > URL Configuration.

STEP 6 — SPCK
Extract the ZIP. Open the extracted ZIKI_W_NEW folder as a project in SPCK. Preview index.html with internet access. If the preview environment blocks authentication redirects, test from a hosted HTTPS URL before launch.

DATABASE SQL (RUN AS ONE SCRIPT)
--------------------------------
create extension if not exists pgcrypto;

create table if not exists public.profiles (
 id uuid primary key references auth.users(id) on delete cascade,
 full_name text not null default '', role text not null default 'user' check (role in ('user','admin')),
 seller_status text not null default 'inactive' check (seller_status in ('inactive','pending','approved','suspended')),
 created_at timestamptz not null default now()
);

create table if not exists public.listings (
 id uuid primary key default gen_random_uuid(), seller_id uuid not null references public.profiles(id) on delete cascade,
 title text not null, description text default '', price numeric(12,2) not null check(price>0), category text not null,
 image_urls text[] not null default '{}', status text not null default 'pending' check(status in ('pending','approved','rejected','removed')), created_at timestamptz not null default now()
);
create table if not exists public.adverts (
 id uuid primary key default gen_random_uuid(), advertiser_id uuid references public.profiles(id) on delete set null,
 advertiser_name text not null default 'ZIKI W advertiser', title text not null, body text not null default '',
 status text not null default 'pending' check(status in ('pending','approved','rejected','expired')),
 starts_at timestamptz not null default now(), ends_at timestamptz not null default (now()+interval '7 days'), created_at timestamptz not null default now()
);
create table if not exists public.orders (
 id uuid primary key default gen_random_uuid(), buyer_id uuid not null references public.profiles(id),
 seller_id uuid references public.profiles(id), total numeric(12,2) not null check(total>=0), status text not null default 'pending', created_at timestamptz not null default now()
);
create table if not exists public.notifications (
 id uuid primary key default gen_random_uuid(), user_id uuid references public.profiles(id) on delete cascade,
 title text not null, body text not null, is_broadcast boolean not null default false, created_at timestamptz not null default now()
);

alter table public.profiles enable row level security;
alter table public.listings enable row level security;
alter table public.adverts enable row level security;
alter table public.orders enable row level security;
alter table public.notifications enable row level security;

create or replace function public.is_admin() returns boolean language sql stable security definer set search_path=public as $$ select exists(select 1 from public.profiles where id=auth.uid() and role='admin') $$;

create or replace function public.handle_new_user() returns trigger language plpgsql security definer set search_path=public as $$ begin insert into public.profiles(id,full_name) values(new.id,coalesce(new.raw_user_meta_data->>'full_name','')); return new; end; $$;
drop trigger if exists on_auth_user_created on auth.users;
create trigger on_auth_user_created after insert on auth.users for each row execute procedure public.handle_new_user();

create or replace function public.protect_profile_privileges() returns trigger language plpgsql security definer set search_path=public as $$ begin if auth.uid() is not null and not public.is_admin() then if new.role is distinct from old.role or (new.seller_status is distinct from old.seller_status and not (old.seller_status='inactive' and new.seller_status='pending')) then raise exception 'You cannot change protected account permissions'; end if; end if; return new; end; $$;
drop trigger if exists protect_profile_privileges on public.profiles;
create trigger protect_profile_privileges before update on public.profiles for each row execute function public.protect_profile_privileges();

create policy "profiles readable by signed in users" on public.profiles for select to authenticated using(true);
create policy "users update own profile limited fields" on public.profiles for update to authenticated using(id=auth.uid()) with check(id=auth.uid() and role='user');
create policy "admin manages profiles" on public.profiles for all to authenticated using(public.is_admin()) with check(public.is_admin());
create policy "approved listings public read" on public.listings for select using(status='approved' or seller_id=auth.uid() or public.is_admin());
create policy "approved sellers create listings" on public.listings for insert to authenticated with check(seller_id=auth.uid() and exists(select 1 from public.profiles p where p.id=auth.uid() and p.seller_status='approved'));
create policy "seller update own listings" on public.listings for update to authenticated using(seller_id=auth.uid() or public.is_admin()) with check(seller_id=auth.uid() or public.is_admin());
create policy "admin deletes listings" on public.listings for delete to authenticated using(public.is_admin());
create policy "approved adverts public read" on public.adverts for select using(status='approved' or advertiser_id=auth.uid() or public.is_admin());
create policy "signed in users submit adverts" on public.adverts for insert to authenticated with check(advertiser_id=auth.uid());
create policy "admin manages adverts" on public.adverts for all to authenticated using(public.is_admin()) with check(public.is_admin());
create policy "buyer or admin reads orders" on public.orders for select to authenticated using(buyer_id=auth.uid() or seller_id=auth.uid() or public.is_admin());
create policy "buyer creates orders" on public.orders for insert to authenticated with check(buyer_id=auth.uid());
create policy "user reads own or broadcast notifications" on public.notifications for select to authenticated using(user_id=auth.uid() or is_broadcast or public.is_admin());
create policy "admin publishes notifications" on public.notifications for insert to authenticated with check(public.is_admin());

-- One-time founder claim. Change the code below BEFORE running this script.
create table if not exists public.founder_claim (id boolean primary key default true check(id), code_hash text not null, claimed boolean not null default false);
insert into public.founder_claim(id,code_hash,claimed) values(true,encode(digest('FOUNDER_SETUP_CODE_CHANGE_THIS','sha256'),'hex'),false) on conflict(id) do nothing;
revoke all on public.founder_claim from anon,authenticated;
create or replace function public.claim_founder(setup_code text) returns void language plpgsql security definer set search_path=public as $$ declare c public.founder_claim%rowtype; begin if auth.uid() is null then raise exception 'Log in first'; end if; select * into c from public.founder_claim where id=true for update; if not found or c.claimed or c.code_hash<>encode(digest(setup_code,'sha256'),'hex') then raise exception 'Invalid or already-used founder code'; end if; if exists(select 1 from public.profiles where role='admin') then raise exception 'An administrator already exists'; end if; update public.profiles set role='admin' where id=auth.uid(); update public.founder_claim set claimed=true where id=true; end; $$;
grant execute on function public.claim_founder(text) to authenticated;

insert into storage.buckets(id,name,public,file_size_limit,allowed_mime_types) values('product-images','product-images',true,5242880,array['image/jpeg','image/png','image/webp']) on conflict(id) do nothing;
create policy "public reads product images" on storage.objects for select using(bucket_id='product-images');
create policy "user uploads own product images" on storage.objects for insert to authenticated with check(bucket_id='product-images' and (storage.foldername(name))[1]=auth.uid()::text);
create policy "owner or admin deletes product images" on storage.objects for delete to authenticated using(bucket_id='product-images' and ((storage.foldername(name))[1]=auth.uid()::text or public.is_admin()));

END SQL

CURRENT LIMITS / SAFETY
This first package provides live authentication and a secure starting database, not a fully audited production marketplace. The current frontend supports account creation/login/password reset, approved seller listing submissions with image upload, public approved listings, basic orders/notifications display, admin listing/ad review and broadcast announcement creation. Seller activation approval currently needs an admin-side profile update in Supabase (seller_status='approved'); payment, automatic free-first-100 tracking, ₦500 renewals, Paystack/OPay, checkout, refunds, complete dispute/moderation tools and secure seller contact flows need a separately tested backend/payment integration. Never put payment secret keys in config.js.
