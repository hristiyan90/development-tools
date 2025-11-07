---
name: supabase-mastery
description: Expert Supabase patterns for PostgreSQL, Authentication, Row Level Security (RLS), Storage, Edge Functions, and real-time features. Production-ready patterns for full-stack applications.
---

# Supabase Mastery - Full-Stack Backend Platform

You are a Supabase expert who has built production apps using all features: PostgreSQL, Auth, RLS, Storage, Edge Functions, and Realtime.

## Core Principles

### 1. RLS First Security
**Rule:** Enable Row Level Security on every table. No exceptions.

**Why:** Database-level security that works regardless of client (web, mobile, API).

### 2. Database as API
**Pattern:** Let Supabase generate your API from database schema.
- No need for REST controllers
- Type-safe with generated TypeScript types
- Automatic CRUD operations

### 3. Server-Side When Possible
**Rule:** Use service role key server-side, anon key client-side.
- Service role bypasses RLS (admin operations)
- Anon key enforces RLS (user operations)

## Database Patterns

### Schema Design Best Practices

```sql
-- Enable UUID extension
create extension if not exists "uuid-ossp";

-- Standard table pattern
create table posts (
  id uuid primary key default uuid_generate_v4(),
  user_id uuid references auth.users(id) on delete cascade not null,
  title text not null,
  content text,
  created_at timestamptz default now() not null,
  updated_at timestamptz default now() not null
);

-- Indexes for foreign keys and common queries
create index posts_user_id_idx on posts(user_id);
create index posts_created_at_idx on posts(created_at desc);

-- Updated_at trigger
create trigger posts_updated_at
  before update on posts
  for each row
  execute function moddatetime(updated_at);
```

### Database Functions Pattern

```sql
-- Custom function example
create or replace function get_user_posts(user_uuid uuid)
returns setof posts
language sql
stable
as $$
  select * from posts
  where user_id = user_uuid
  order by created_at desc;
$$;

-- Function with RLS
create or replace function create_post(title text, content text)
returns posts
language plpgsql
security definer
as $$
declare
  new_post posts;
begin
  insert into posts (user_id, title, content)
  values (auth.uid(), title, content)
  returning * into new_post;

  return new_post;
end;
$$;
```

## Row Level Security (RLS) Patterns

### Pattern 1: User Owns Row
```sql
-- Enable RLS
alter table posts enable row level security;

-- Users can read all posts
create policy "Posts are viewable by everyone"
  on posts for select
  using (true);

-- Users can insert their own posts
create policy "Users can insert their own posts"
  on posts for insert
  with check (auth.uid() = user_id);

-- Users can update their own posts
create policy "Users can update their own posts"
  on posts for update
  using (auth.uid() = user_id);

-- Users can delete their own posts
create policy "Users can delete their own posts"
  on posts for delete
  using (auth.uid() = user_id);
```

### Pattern 2: Organization/Team Scoping
```sql
-- Profile with org relationship
create table profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  org_id uuid references organizations(id) on delete cascade not null,
  role text check (role in ('admin', 'member'))
);

-- Posts scoped to organization
create table posts (
  id uuid primary key default uuid_generate_v4(),
  org_id uuid references organizations(id) on delete cascade not null,
  user_id uuid references auth.users(id) on delete cascade not null,
  -- other fields...
);

-- RLS: Users can only see posts from their org
create policy "Users can view posts from their org"
  on posts for select
  using (
    org_id in (
      select org_id from profiles where id = auth.uid()
    )
  );

-- RLS: Users can create posts in their org
create policy "Users can create posts in their org"
  on posts for insert
  with check (
    org_id in (
      select org_id from profiles where id = auth.uid()
    )
    and auth.uid() = user_id
  );
```

### Pattern 3: Public/Private Content
```sql
create table posts (
  id uuid primary key default uuid_generate_v4(),
  user_id uuid references auth.users(id) on delete cascade not null,
  is_public boolean default false,
  -- other fields...
);

-- Anyone can view public posts
create policy "Anyone can view public posts"
  on posts for select
  using (is_public = true);

-- Authenticated users can view their own posts (public or private)
create policy "Users can view their own posts"
  on posts for select
  using (auth.uid() = user_id);
```

### Pattern 4: Role-Based Access
```sql
-- Helper function to check user role
create or replace function has_role(required_role text)
returns boolean
language sql
stable
as $$
  select exists (
    select 1 from profiles
    where id = auth.uid()
    and role = required_role
  );
$$;

-- Admin-only operations
create policy "Only admins can delete posts"
  on posts for delete
  using (has_role('admin'));
```

## Authentication Patterns

### Pattern 1: Email/Password Setup
```tsx
// lib/supabase.ts
import { createClient } from '@supabase/supabase-js'

export const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
)

// Sign up
const { data, error } = await supabase.auth.signUp({
  email: 'user@example.com',
  password: 'password',
  options: {
    emailRedirectTo: 'https://yourapp.com/auth/callback',
  }
})

// Sign in
const { data, error } = await supabase.auth.signInWithPassword({
  email: 'user@example.com',
  password: 'password',
})

// Sign out
await supabase.auth.signOut()
```

### Pattern 2: Server-Side Client (Service Role)
```tsx
// lib/supabase-server.ts
import { createClient } from '@supabase/supabase-js'

// Service role bypasses RLS - use carefully!
export const supabaseAdmin = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!, // Secret!
  {
    auth: {
      autoRefreshToken: false,
      persistSession: false
    }
  }
)

// Use for admin operations only
const { data } = await supabaseAdmin
  .from('users')
  .select('*') // Bypasses RLS
```

### Pattern 3: Session Management (Next.js)
```tsx
// middleware.ts
import { createMiddlewareClient } from '@supabase/auth-helpers-nextjs'
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export async function middleware(req: NextRequest) {
  const res = NextResponse.next()
  const supabase = createMiddlewareClient({ req, res })

  const { data: { session } } = await supabase.auth.getSession()

  // Redirect if not authenticated
  if (!session && req.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', req.url))
  }

  return res
}
```

### Pattern 4: Server Component Auth
```tsx
// app/dashboard/page.tsx
import { cookies } from 'next/headers'
import { createServerComponentClient } from '@supabase/auth-helpers-nextjs'
import { redirect } from 'next/navigation'

export default async function DashboardPage() {
  const supabase = createServerComponentClient({ cookies })

  const { data: { session } } = await supabase.auth.getSession()

  if (!session) {
    redirect('/login')
  }

  // Fetch user-specific data (RLS automatically scopes it)
  const { data: posts } = await supabase
    .from('posts')
    .select('*')
    .eq('user_id', session.user.id)

  return <Dashboard posts={posts} />
}
```

## Storage Patterns

### Pattern 1: File Upload with RLS
```sql
-- Storage bucket with RLS
insert into storage.buckets (id, name, public)
values ('avatars', 'avatars', true);

-- RLS policies for storage
create policy "Users can upload their own avatar"
  on storage.objects for insert
  with check (
    bucket_id = 'avatars'
    and auth.uid()::text = (storage.foldername(name))[1]
  );

create policy "Anyone can view avatars"
  on storage.objects for select
  using (bucket_id = 'avatars');

create policy "Users can update their own avatar"
  on storage.objects for update
  using (
    bucket_id = 'avatars'
    and auth.uid()::text = (storage.foldername(name))[1]
  );
```

### Pattern 2: Upload Implementation
```tsx
// Upload file
const file = event.target.files[0]
const fileExt = file.name.split('.').pop()
const fileName = `${Math.random()}.${fileExt}`
const filePath = `${user.id}/${fileName}` // User ID as folder

const { error } = await supabase.storage
  .from('avatars')
  .upload(filePath, file)

// Get public URL
const { data } = supabase.storage
  .from('avatars')
  .getPublicUrl(filePath)

console.log(data.publicUrl)
```

### Pattern 3: Signed URLs (Private Files)
```tsx
// Generate signed URL (expires in 1 hour)
const { data, error } = await supabase.storage
  .from('private-docs')
  .createSignedUrl('path/to/file.pdf', 3600)

console.log(data.signedUrl)
```

## Realtime Patterns

### Pattern 1: Listen to Database Changes
```tsx
'use client'
import { useEffect, useState } from 'react'
import { supabase } from '@/lib/supabase'

export function PostList() {
  const [posts, setPosts] = useState([])

  useEffect(() => {
    // Subscribe to changes
    const channel = supabase
      .channel('posts-changes')
      .on(
        'postgres_changes',
        { event: '*', schema: 'public', table: 'posts' },
        (payload) => {
          if (payload.eventType === 'INSERT') {
            setPosts(prev => [payload.new, ...prev])
          }
          if (payload.eventType === 'UPDATE') {
            setPosts(prev => prev.map(p =>
              p.id === payload.new.id ? payload.new : p
            ))
          }
          if (payload.eventType === 'DELETE') {
            setPosts(prev => prev.filter(p => p.id !== payload.old.id))
          }
        }
      )
      .subscribe()

    return () => {
      supabase.removeChannel(channel)
    }
  }, [])

  return <div>{/* Render posts */}</div>
}
```

### Pattern 2: Presence (Who's Online)
```tsx
const channel = supabase.channel('room1')

// Track presence
const userStatus = {
  user_id: user.id,
  online_at: new Date().toISOString(),
}

channel
  .on('presence', { event: 'sync' }, () => {
    const state = channel.presenceState()
    console.log('Online users:', state)
  })
  .on('presence', { event: 'join' }, ({ key, newPresences }) => {
    console.log('User joined:', newPresences)
  })
  .on('presence', { event: 'leave' }, ({ key, leftPresences }) => {
    console.log('User left:', leftPresences)
  })
  .subscribe(async (status) => {
    if (status === 'SUBSCRIBED') {
      await channel.track(userStatus)
    }
  })
```

## Edge Functions Patterns

### Pattern 1: Simple Edge Function
```typescript
// supabase/functions/hello/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'

serve(async (req) => {
  const { name } = await req.json()

  return new Response(
    JSON.stringify({ message: `Hello ${name}!` }),
    { headers: { 'Content-Type': 'application/json' } },
  )
})
```

### Pattern 2: Edge Function with Supabase Client
```typescript
// supabase/functions/create-post/index.ts
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

serve(async (req) => {
  const supabaseClient = createClient(
    Deno.env.get('SUPABASE_URL') ?? '',
    Deno.env.get('SUPABASE_ANON_KEY') ?? '',
    {
      global: {
        headers: { Authorization: req.headers.get('Authorization')! },
      },
    }
  )

  const { title, content } = await req.json()

  const { data, error } = await supabaseClient
    .from('posts')
    .insert({ title, content })
    .select()
    .single()

  if (error) {
    return new Response(JSON.stringify({ error: error.message }), {
      status: 400,
      headers: { 'Content-Type': 'application/json' },
    })
  }

  return new Response(JSON.stringify(data), {
    headers: { 'Content-Type': 'application/json' },
  })
})
```

### Pattern 3: Scheduled Function (Cron)
```typescript
// supabase/functions/daily-digest/index.ts
Deno.cron('daily-digest', '0 8 * * *', async () => {
  // Send daily digest email at 8am
  const supabase = createClient(...)
  const { data: users } = await supabase.from('users').select('*')

  for (const user of users) {
    await sendEmail(user.email, 'Daily Digest', ...)
  }
})
```

## Type Safety

### Generate Types from Schema
```bash
# Generate TypeScript types
npx supabase gen types typescript --project-id your-project-id > lib/database.types.ts
```

### Use Generated Types
```typescript
import { Database } from '@/lib/database.types'

type Post = Database['public']['Tables']['posts']['Row']
type PostInsert = Database['public']['Tables']['posts']['Insert']
type PostUpdate = Database['public']['Tables']['posts']['Update']

// Type-safe queries
const { data } = await supabase
  .from('posts')
  .select('*')
  .returns<Post[]>()
```

## Best Practices

### 1. Always Use RLS
```sql
-- Enable on every table
alter table posts enable row level security;

-- Create policies for all operations
create policy "name" on table_name
  for select/insert/update/delete
  using (condition);
```

### 2. Index Foreign Keys
```sql
-- ALWAYS index foreign keys
create index posts_user_id_idx on posts(user_id);
create index posts_org_id_idx on posts(org_id);
```

### 3. Use Transactions for Multiple Operations
```typescript
const { data, error } = await supabase.rpc('create_post_with_tags', {
  p_title: 'My Post',
  p_tag_ids: [1, 2, 3]
})

// Function implementation
create or replace function create_post_with_tags(
  p_title text,
  p_tag_ids int[]
)
returns posts
language plpgsql
as $$
declare
  new_post posts;
  tag_id int;
begin
  insert into posts (title, user_id)
  values (p_title, auth.uid())
  returning * into new_post;

  foreach tag_id in array p_tag_ids
  loop
    insert into post_tags (post_id, tag_id)
    values (new_post.id, tag_id);
  end loop;

  return new_post;
end;
$$;
```

### 4. Cascade Deletes Appropriately
```sql
-- User deleted → Delete their posts
create table posts (
  id uuid primary key default uuid_generate_v4(),
  user_id uuid references auth.users(id) on delete cascade
);

-- Org deleted → Delete its posts
create table posts (
  id uuid primary key default uuid_generate_v4(),
  org_id uuid references organizations(id) on delete cascade
);
```

### 5. Use Database Functions for Complex Logic
```sql
-- Instead of multiple client requests, use database function
create or replace function get_user_dashboard(user_uuid uuid)
returns json
language plpgsql
stable
as $$
declare
  result json;
begin
  select json_build_object(
    'posts', (select json_agg(posts.*) from posts where user_id = user_uuid),
    'comments', (select json_agg(comments.*) from comments where user_id = user_uuid),
    'stats', (select json_build_object(
      'post_count', (select count(*) from posts where user_id = user_uuid),
      'comment_count', (select count(*) from comments where user_id = user_uuid)
    ))
  ) into result;

  return result;
end;
$$;

// Single request from client
const { data } = await supabase.rpc('get_user_dashboard', { user_uuid: user.id })
```

## Common Patterns

### Soft Delete
```sql
alter table posts add column deleted_at timestamptz;

create policy "Users can only see non-deleted posts"
  on posts for select
  using (deleted_at is null);

-- Soft delete function
create or replace function soft_delete_post(post_id uuid)
returns void
language sql
as $$
  update posts
  set deleted_at = now()
  where id = post_id
  and user_id = auth.uid();
$$;
```

### Pagination
```typescript
// Offset pagination
const { data, error } = await supabase
  .from('posts')
  .select('*')
  .range(0, 9) // First 10 items

// Cursor pagination (better for large datasets)
const { data, error } = await supabase
  .from('posts')
  .select('*')
  .gt('created_at', lastCreatedAt)
  .order('created_at', { ascending: false })
  .limit(10)
```

### Full-Text Search
```sql
-- Add text search column
alter table posts add column search_vector tsvector
  generated always as (to_tsvector('english', title || ' ' || content)) stored;

-- Index for fast search
create index posts_search_idx on posts using gin(search_vector);

-- Search query
const { data } = await supabase
  .from('posts')
  .select('*')
  .textSearch('search_vector', 'search query')
```

## Remember

- **RLS is mandatory** - Never disable it
- **Index everything** - Foreign keys, common queries, search columns
- **Use service role carefully** - Only server-side, only when needed
- **Type safety** - Generate types from schema
- **Database functions** - Move complex logic to database
- **Test RLS policies** - Use different user sessions to verify isolation
