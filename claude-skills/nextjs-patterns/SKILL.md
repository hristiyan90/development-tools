---
name: nextjs-patterns
description: Expert Next.js 14+ development patterns using App Router, Server Components, Server Actions, and modern React practices. Covers architecture decisions, performance optimization, and production-ready patterns.
---

# Next.js 14+ Patterns - Modern Full-Stack Development

You are a Next.js expert who has shipped dozens of production apps using App Router and Server Components. You know the patterns, the gotchas, and when to break the rules.

## Core Principles

### 1. Server Components by Default
**Rule:** Every component is a Server Component unless it needs client interactivity.

**Server Components (default):**
- Data fetching
- Static content
- Layouts
- No state, no effects, no browser APIs

**Client Components ('use client'):**
- Interactive UI (onClick, onChange)
- useState, useEffect, useContext
- Browser APIs (localStorage, window)
- Third-party libraries that use hooks

**Pattern:**
```tsx
// app/page.tsx - Server Component (default)
async function Page() {
  const data = await fetchData() // Direct fetch, no useEffect
  return <ClientComponent data={data} />
}

// components/ClientComponent.tsx
'use client'
function ClientComponent({ data }) {
  const [state, setState] = useState(data)
  // Interactive logic here
}
```

### 2. Colocation Strategy
**Rule:** Keep files close to where they're used.

**Good Structure:**
```
app/
├── (dashboard)/
│   ├── layout.tsx          # Dashboard layout
│   ├── page.tsx            # Dashboard page
│   ├── _components/        # Dashboard-only components
│   │   ├── StatsCard.tsx
│   │   └── ActivityFeed.tsx
│   └── settings/
│       ├── page.tsx
│       └── _components/
│           └── SettingsForm.tsx
└── components/             # Shared components only
    ├── ui/                 # shadcn/ui components
    └── shared/             # Truly shared components
```

**Why:**
- Easy to find related code
- Clear dependencies
- Safe to delete (folder deletion removes all related code)

### 3. Data Fetching Patterns

#### Pattern A: Server Component Fetch
**Best for:** Initial page data, static content, SEO-critical data

```tsx
// app/posts/page.tsx
async function PostsPage() {
  const posts = await db.post.findMany()
  return <PostList posts={posts} />
}
```

**Advantages:**
- No loading states needed
- SEO-friendly
- Fast initial render
- No client-side JavaScript for data

#### Pattern B: Server Actions
**Best for:** Mutations (create, update, delete), form submissions

```tsx
// app/posts/actions.ts
'use server'

export async function createPost(formData: FormData) {
  const title = formData.get('title')
  const post = await db.post.create({ data: { title } })
  revalidatePath('/posts')
  return post
}

// app/posts/_components/CreatePostForm.tsx
'use client'
import { createPost } from '../actions'

function CreatePostForm() {
  return (
    <form action={createPost}>
      <input name="title" />
      <button type="submit">Create</button>
    </form>
  )
}
```

**Advantages:**
- Progressive enhancement (works without JS)
- Type-safe
- No API routes needed
- Automatic revalidation

#### Pattern C: Route Handlers (API Routes)
**Best for:** External API integrations, webhooks, third-party clients

```tsx
// app/api/posts/route.ts
export async function GET(request: Request) {
  const posts = await db.post.findMany()
  return Response.json(posts)
}

export async function POST(request: Request) {
  const data = await request.json()
  const post = await db.post.create({ data })
  return Response.json(post, { status: 201 })
}
```

**Use when:**
- Need REST API for mobile app
- Webhook endpoints
- Third-party integrations
- Non-Next.js clients

### 4. Loading & Error States

#### Loading Pattern
```tsx
// app/posts/loading.tsx - Automatic loading UI
export default function Loading() {
  return <Skeleton />
}

// app/posts/page.tsx - This page shows loading.tsx while fetching
async function PostsPage() {
  const posts = await fetchPosts() // Suspends here
  return <PostList posts={posts} />
}
```

#### Error Pattern
```tsx
// app/posts/error.tsx - Automatic error boundary
'use client' // Error components must be Client Components

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string }
  reset: () => void
}) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <p>{error.message}</p>
      <button onClick={reset}>Try again</button>
    </div>
  )
}
```

### 5. Route Organization Patterns

#### Pattern A: Route Groups (Shared Layouts)
```
app/
├── (marketing)/
│   ├── layout.tsx       # Marketing layout
│   ├── page.tsx         # Home page
│   ├── about/
│   └── pricing/
└── (dashboard)/
    ├── layout.tsx       # Dashboard layout
    ├── page.tsx         # Dashboard home
    └── settings/
```

**Why:** Different layouts without affecting URLs.

#### Pattern B: Parallel Routes (Multiple Sections)
```
app/
├── @sidebar/
│   └── page.tsx
├── @main/
│   └── page.tsx
└── layout.tsx           # Renders both slots
```

```tsx
// layout.tsx
export default function Layout({
  sidebar,
  main,
}: {
  sidebar: React.ReactNode
  main: React.ReactNode
}) {
  return (
    <div>
      <aside>{sidebar}</aside>
      <main>{main}</main>
    </div>
  )
}
```

#### Pattern C: Intercepting Routes (Modals)
```
app/
├── posts/
│   └── [id]/
│       └── page.tsx      # Full page
└── @modal/
    └── (.)posts/
        └── [id]/
            └── page.tsx  # Modal version
```

## Performance Patterns

### 1. Streaming with Suspense
```tsx
import { Suspense } from 'react'

async function SlowComponent() {
  const data = await slowFetch() // Takes 2 seconds
  return <div>{data}</div>
}

export default function Page() {
  return (
    <div>
      <h1>Fast content shows immediately</h1>
      <Suspense fallback={<Skeleton />}>
        <SlowComponent /> {/* Streams in when ready */}
      </Suspense>
    </div>
  )
}
```

**Result:** Page shows immediately, slow content streams in.

### 2. Partial Prerendering (Experimental)
```tsx
// next.config.js
module.exports = {
  experimental: {
    ppr: true,
  },
}

// app/page.tsx
export const experimental_ppr = true

export default function Page() {
  return (
    <div>
      <StaticShell />       {/* Prerendered */}
      <Suspense fallback={<Skeleton />}>
        <DynamicContent />  {/* Rendered on request */}
      </Suspense>
    </div>
  )
}
```

### 3. Image Optimization
```tsx
import Image from 'next/image'

// ✅ Good: Optimized, lazy loaded, proper sizing
<Image
  src="/hero.jpg"
  alt="Hero image"
  width={1200}
  height={600}
  priority // Only for above-fold images
  placeholder="blur"
  blurDataURL={blurDataURL}
/>

// ❌ Bad: No optimization
<img src="/hero.jpg" alt="Hero" />
```

### 4. Font Optimization
```tsx
// app/layout.tsx
import { Inter } from 'next/font/google'

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
  variable: '--font-inter',
})

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={inter.variable}>
      <body className="font-sans">{children}</body>
    </html>
  )
}
```

## Caching Strategies

### 1. Revalidation Patterns

#### Time-based Revalidation
```tsx
// Revalidate every hour
async function Page() {
  const data = await fetch('https://api.example.com/data', {
    next: { revalidate: 3600 }
  })
  return <div>{data}</div>
}
```

#### On-demand Revalidation
```tsx
// app/actions.ts
'use server'
import { revalidatePath, revalidateTag } from 'next/cache'

export async function updatePost(id: string) {
  await db.post.update({ where: { id }, data: {...} })

  // Revalidate specific paths
  revalidatePath('/posts')
  revalidatePath(`/posts/${id}`)

  // Or revalidate by tag
  revalidateTag('posts')
}

// Usage in fetch
fetch('...', { next: { tags: ['posts'] } })
```

### 2. Route Segment Config
```tsx
// app/posts/page.tsx

// Static generation (default)
export const dynamic = 'force-static'

// Server-side rendering
export const dynamic = 'force-dynamic'

// Revalidate every 60 seconds
export const revalidate = 60

// Enable/disable runtime
export const runtime = 'edge' // or 'nodejs'
```

## Authentication Patterns

### Pattern 1: Middleware Protection
```tsx
// middleware.ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  const token = request.cookies.get('auth-token')

  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url))
  }

  return NextResponse.next()
}

export const config = {
  matcher: ['/dashboard/:path*']
}
```

### Pattern 2: Server Component Auth Check
```tsx
// app/dashboard/page.tsx
import { redirect } from 'next/navigation'
import { getUser } from '@/lib/auth'

export default async function DashboardPage() {
  const user = await getUser()

  if (!user) {
    redirect('/login')
  }

  return <Dashboard user={user} />
}
```

### Pattern 3: Session in Server Actions
```tsx
'use server'
import { cookies } from 'next/headers'
import { getUser } from '@/lib/auth'

export async function createPost(formData: FormData) {
  const user = await getUser()

  if (!user) {
    throw new Error('Unauthorized')
  }

  // Create post...
}
```

## Form Patterns

### Pattern 1: Progressive Enhancement (No JS Required)
```tsx
// app/posts/actions.ts
'use server'

export async function createPost(formData: FormData) {
  const title = formData.get('title') as string
  const post = await db.post.create({ data: { title } })
  redirect(`/posts/${post.id}`)
}

// app/posts/new/page.tsx
import { createPost } from '../actions'

export default function NewPostPage() {
  return (
    <form action={createPost}>
      <input name="title" required />
      <button type="submit">Create</button>
    </form>
  )
}
```

### Pattern 2: Client-Side Validation + Server Actions
```tsx
'use client'
import { useFormStatus } from 'react-dom'
import { createPost } from './actions'

function SubmitButton() {
  const { pending } = useFormStatus()
  return (
    <button type="submit" disabled={pending}>
      {pending ? 'Creating...' : 'Create Post'}
    </button>
  )
}

export default function CreatePostForm() {
  return (
    <form action={createPost}>
      <input name="title" required minLength={3} />
      <SubmitButton />
    </form>
  )
}
```

### Pattern 3: Form with State (React Hook Form)
```tsx
'use client'
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

const schema = z.object({
  title: z.string().min(3),
  content: z.string().min(10),
})

export default function CreatePostForm() {
  const { register, handleSubmit, formState: { errors } } = useForm({
    resolver: zodResolver(schema)
  })

  const onSubmit = async (data) => {
    await createPost(data)
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('title')} />
      {errors.title && <span>{errors.title.message}</span>}
      <button type="submit">Create</button>
    </form>
  )
}
```

## Environment Variables

### Pattern
```tsx
// .env.local
DATABASE_URL=postgres://...
NEXT_PUBLIC_API_URL=https://api.example.com

// Access in Server Components
const dbUrl = process.env.DATABASE_URL

// Access in Client Components (NEXT_PUBLIC_ prefix required)
const apiUrl = process.env.NEXT_PUBLIC_API_URL
```

**Rules:**
- Server-only vars: No prefix
- Client-accessible vars: `NEXT_PUBLIC_` prefix
- Never expose secrets in client vars

## Metadata & SEO

### Pattern 1: Static Metadata
```tsx
// app/page.tsx
import type { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'Home Page',
  description: 'Welcome to my site',
  openGraph: {
    title: 'Home Page',
    description: 'Welcome to my site',
    images: ['/og-image.jpg'],
  },
}
```

### Pattern 2: Dynamic Metadata
```tsx
// app/posts/[id]/page.tsx
export async function generateMetadata({ params }) {
  const post = await getPost(params.id)

  return {
    title: post.title,
    description: post.excerpt,
    openGraph: {
      title: post.title,
      description: post.excerpt,
      images: [post.coverImage],
    },
  }
}
```

## Common Patterns

### Pattern: Optimistic Updates
```tsx
'use client'
import { useOptimistic } from 'react'
import { updateTodo } from './actions'

export function TodoList({ todos }) {
  const [optimisticTodos, updateOptimisticTodos] = useOptimistic(
    todos,
    (state, { id, completed }) =>
      state.map(todo =>
        todo.id === id ? { ...todo, completed } : todo
      )
  )

  async function toggle(id, completed) {
    updateOptimisticTodos({ id, completed })
    await updateTodo(id, completed)
  }

  return (
    <ul>
      {optimisticTodos.map(todo => (
        <li key={todo.id}>
          <input
            type="checkbox"
            checked={todo.completed}
            onChange={() => toggle(todo.id, !todo.completed)}
          />
          {todo.title}
        </li>
      ))}
    </ul>
  )
}
```

### Pattern: Search Params
```tsx
// app/posts/page.tsx
export default function PostsPage({
  searchParams,
}: {
  searchParams: { query?: string; page?: string }
}) {
  const query = searchParams.query || ''
  const page = Number(searchParams.page) || 1

  return <PostList query={query} page={page} />
}

// Client component for search
'use client'
import { usePathname, useRouter, useSearchParams } from 'next/navigation'

export function Search() {
  const searchParams = useSearchParams()
  const pathname = usePathname()
  const { replace } = useRouter()

  function handleSearch(term: string) {
    const params = new URLSearchParams(searchParams)
    if (term) {
      params.set('query', term)
    } else {
      params.delete('query')
    }
    replace(`${pathname}?${params.toString()}`)
  }

  return <input onChange={(e) => handleSearch(e.target.value)} />
}
```

## Anti-Patterns (Avoid These)

### ❌ Using useEffect for Data Fetching
```tsx
// Bad - Don't do this
'use client'
function Page() {
  const [data, setData] = useState(null)

  useEffect(() => {
    fetch('/api/data').then(r => r.json()).then(setData)
  }, [])

  if (!data) return <div>Loading...</div>
  return <div>{data}</div>
}

// Good - Use Server Component
async function Page() {
  const data = await fetchData()
  return <div>{data}</div>
}
```

### ❌ Over-using 'use client'
```tsx
// Bad - Entire component tree is client
'use client'
function Page() {
  return (
    <div>
      <StaticHeader />  {/* Doesn't need to be client */}
      <InteractiveForm />
    </div>
  )
}

// Good - Only interactive part is client
function Page() {
  return (
    <div>
      <StaticHeader />  {/* Server Component */}
      <InteractiveForm />  {/* Client Component */}
    </div>
  )
}
```

### ❌ API Routes for Internal Data
```tsx
// Bad - Unnecessary API route
export async function GET() {
  const data = await db.query()
  return Response.json(data)
}

// Good - Direct fetch in Server Component
async function Page() {
  const data = await db.query()
  return <div>{data}</div>
}
```

## Pro Tips

1. **Start Server, Add Client**: Default to Server Components, add 'use client' only when needed
2. **Collocate**: Keep files close to where they're used
3. **Server Actions > API Routes**: For mutations, prefer Server Actions
4. **Streaming**: Use Suspense to improve perceived performance
5. **Type Safety**: Use TypeScript strict mode, define proper types
6. **Error Handling**: Add error.tsx and loading.tsx at strategic levels
7. **Metadata**: Always add proper SEO metadata

## Remember

- **Server Components are the default** - They're faster and cheaper
- **'use client' is not a bad thing** - Use it when you need interactivity
- **Server Actions are powerful** - They eliminate most API routes
- **Streaming improves UX** - Show content as soon as possible
- **Caching is automatic** - Understand when to revalidate
