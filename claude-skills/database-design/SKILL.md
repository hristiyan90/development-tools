---
name: database-design
description: Database schema design, normalization, indexing strategies, and migration planning for PostgreSQL and relational databases. Use when designing database schemas, planning migrations, or optimizing database performance.
---

# Database Design - Schema Architecture

Expert database design focusing on PostgreSQL patterns, schema optimization, and scalable architecture.

## Schema Design Principles

### 1. Normalization (Eliminate Redundancy)

**First Normal Form (1NF):**
- Each column contains atomic values
- No repeating groups
- Each row is unique

**Second Normal Form (2NF):**
- 1NF + No partial dependencies
- All non-key columns depend on entire primary key

**Third Normal Form (3NF):**
- 2NF + No transitive dependencies
- Non-key columns depend only on primary key

**Example:**
```sql
-- ❌ BAD: Denormalized
CREATE TABLE orders (
  id UUID PRIMARY KEY,
  customer_name TEXT,
  customer_email TEXT,  -- Duplicated across orders
  customer_address TEXT -- Duplicated across orders
);

-- ✅ GOOD: Normalized
CREATE TABLE customers (
  id UUID PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  address TEXT
);

CREATE TABLE orders (
  id UUID PRIMARY KEY,
  customer_id UUID REFERENCES customers(id) NOT NULL
);
```

### 2. When to Denormalize

**Acceptable reasons:**
- Read-heavy workloads (10:1 read:write ratio)
- Expensive joins on large tables
- Caching computed values
- Performance critical queries

**Example:**
```sql
-- Denormalize counts for performance
CREATE TABLE users (
  id UUID PRIMARY KEY,
  posts_count INT DEFAULT 0, -- Denormalized
  followers_count INT DEFAULT 0 -- Denormalized
);

-- Update with triggers
CREATE FUNCTION update_posts_count()
RETURNS TRIGGER AS $$
BEGIN
  UPDATE users 
  SET posts_count = posts_count + 1 
  WHERE id = NEW.user_id;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

## Data Types Best Practices

### Choosing Types

```sql
-- IDs
id UUID DEFAULT gen_random_uuid() -- PostgreSQL, globally unique
id BIGSERIAL -- Auto-incrementing, predictable

-- Text
name VARCHAR(255) -- Known max length
description TEXT -- Unlimited length
email VARCHAR(320) -- RFC 5321 max

-- Numbers
price DECIMAL(10,2) -- Money (no floating point!)
quantity INTEGER -- Whole numbers
rating SMALLINT -- -32768 to 32767

-- Dates/Times
created_at TIMESTAMPTZ DEFAULT NOW() -- Always use TIMESTAMPTZ
date_only DATE -- No time component
duration INTERVAL -- Time spans

-- Boolean
is_active BOOLEAN DEFAULT true
deleted_at TIMESTAMPTZ -- Soft delete (NULL = active)

-- JSON
settings JSONB -- Queryable, indexed
metadata JSON -- Simple storage
```

## Indexing Strategies

### When to Index

**Always index:**
- Primary keys (automatic)
- Foreign keys
- Columns in WHERE clauses
- Columns in ORDER BY
- Columns in JOIN conditions

**Example:**
```sql
CREATE TABLE posts (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id), -- Index this
  category_id UUID REFERENCES categories(id), -- Index this
  title TEXT,
  created_at TIMESTAMPTZ,
  status TEXT
);

-- Index foreign keys
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_posts_category_id ON posts(category_id);

-- Index filter columns
CREATE INDEX idx_posts_status ON posts(status);

-- Index for sorting
CREATE INDEX idx_posts_created_at ON posts(created_at DESC);

-- Composite index for common queries
CREATE INDEX idx_posts_user_status 
  ON posts(user_id, status, created_at DESC);
```

### Index Types

**B-tree (default):** Most queries, sorting, ranges
**GIN:** JSONB, arrays, full-text search
**GiST:** Geometric data, full-text search
**Hash:** Equality only (rarely used)

```sql
-- JSONB index
CREATE INDEX idx_user_settings ON users USING GIN(settings);

-- Array index
CREATE INDEX idx_post_tags ON posts USING GIN(tags);

-- Partial index (only index subset)
CREATE INDEX idx_active_posts 
  ON posts(created_at) WHERE status = 'published';
```

## Relationships & Constraints

### Foreign Keys with Actions

```sql
-- CASCADE: Delete children when parent deleted
CREATE TABLE comments (
  id UUID PRIMARY KEY,
  post_id UUID REFERENCES posts(id) ON DELETE CASCADE
);

-- SET NULL: Nullify reference when parent deleted
CREATE TABLE posts (
  id UUID PRIMARY KEY,
  author_id UUID REFERENCES users(id) ON DELETE SET NULL
);

-- RESTRICT: Prevent deletion if children exist (default)
CREATE TABLE categories (
  id UUID PRIMARY KEY
);

CREATE TABLE posts (
  category_id UUID REFERENCES categories(id) ON DELETE RESTRICT
);
```

### Unique Constraints

```sql
-- Single column unique
CREATE TABLE users (
  email TEXT UNIQUE NOT NULL
);

-- Composite unique (combination must be unique)
CREATE TABLE user_roles (
  user_id UUID,
  role_id UUID,
  UNIQUE(user_id, role_id)
);

-- Partial unique (unique only where condition true)
CREATE UNIQUE INDEX idx_active_username 
  ON users(username) WHERE deleted_at IS NULL;
```

## Common Patterns

### User Authentication

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(320) UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  email_verified_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
```

### Soft Deletes

```sql
CREATE TABLE posts (
  id UUID PRIMARY KEY,
  title TEXT,
  deleted_at TIMESTAMPTZ NULL
);

-- Only show non-deleted
CREATE VIEW active_posts AS 
  SELECT * FROM posts WHERE deleted_at IS NULL;

-- Partial unique index (only for active records)
CREATE UNIQUE INDEX idx_posts_slug 
  ON posts(slug) WHERE deleted_at IS NULL;
```

### Audit Trail

```sql
CREATE TABLE audit_log (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  table_name TEXT NOT NULL,
  record_id UUID NOT NULL,
  action TEXT NOT NULL, -- INSERT, UPDATE, DELETE
  old_data JSONB,
  new_data JSONB,
  user_id UUID REFERENCES users(id),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_audit_table_record ON audit_log(table_name, record_id);
CREATE INDEX idx_audit_user ON audit_log(user_id);
```

### Multi-Tenancy

```sql
-- Option 1: Shared schema with tenant_id
CREATE TABLE posts (
  id UUID PRIMARY KEY,
  tenant_id UUID REFERENCES tenants(id) NOT NULL,
  title TEXT
);

CREATE INDEX idx_posts_tenant ON posts(tenant_id);

-- Row Level Security
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON posts
  USING (tenant_id = current_setting('app.tenant_id')::UUID);

-- Option 2: Schema per tenant (for complete isolation)
-- More complex but stronger isolation
```

## Migrations

### Safe Migration Practices

**DO:**
- Add columns as nullable first, backfill, then make NOT NULL
- Create indexes CONCURRENTLY in production
- Test migrations on copy of production data
- Write reversible migrations

**DON'T:**
- Add NOT NULL columns without default
- Drop columns in same migration as code deploy
- Change column types directly (add new, migrate, drop old)

```sql
-- ✅ SAFE: Add column migration
-- Migration 1: Add nullable column
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- Migration 2: Backfill data
UPDATE users SET phone = '000-000-0000' WHERE phone IS NULL;

-- Migration 3: Add NOT NULL constraint
ALTER TABLE users ALTER COLUMN phone SET NOT NULL;

-- ❌ UNSAFE: Add NOT NULL immediately
ALTER TABLE users ADD COLUMN phone VARCHAR(20) NOT NULL; -- Fails!

-- ✅ SAFE: Index creation
CREATE INDEX CONCURRENTLY idx_users_email ON users(email);

-- ✅ SAFE: Column type change
ALTER TABLE users ADD COLUMN email_new VARCHAR(320);
UPDATE users SET email_new = email;
-- Deploy code using email_new
ALTER TABLE users DROP COLUMN email;
ALTER TABLE users RENAME COLUMN email_new TO email;
```

## Performance Optimization

### Query Optimization

```sql
-- Use EXPLAIN ANALYZE to understand queries
EXPLAIN ANALYZE
SELECT * FROM posts 
WHERE user_id = 'uuid' 
ORDER BY created_at DESC 
LIMIT 10;

-- Look for:
-- - Seq Scan (bad on large tables) → Add index
-- - Index Scan (good)
-- - High execution time → Optimize query
```

### N+1 Query Prevention

```sql
-- ❌ BAD: N+1 queries (1 for posts + N for authors)
SELECT * FROM posts; -- Then for each post:
SELECT * FROM users WHERE id = post.user_id;

-- ✅ GOOD: Single query with JOIN
SELECT posts.*, users.name as author_name
FROM posts
JOIN users ON posts.user_id = users.id;
```

### Pagination Best Practices

```sql
-- ❌ OFFSET pagination (slow on large offsets)
SELECT * FROM posts 
ORDER BY created_at DESC 
LIMIT 20 OFFSET 10000; -- Scans 10,020 rows!

-- ✅ Cursor-based pagination (always fast)
SELECT * FROM posts 
WHERE created_at < $cursor 
ORDER BY created_at DESC 
LIMIT 20;
```

## Schema Versioning

```sql
-- Track schema version
CREATE TABLE schema_migrations (
  version VARCHAR(255) PRIMARY KEY,
  applied_at TIMESTAMPTZ DEFAULT NOW()
);

-- Each migration
INSERT INTO schema_migrations (version) 
VALUES ('20250104_add_user_phone');
```

## Common Mistakes

**Mistake 1: No indexes on foreign keys**
- Always index foreign key columns

**Mistake 2: Using VARCHAR without limit**
- Use TEXT or VARCHAR(n), not VARCHAR alone

**Mistake 3: FLOAT for money**
- Use DECIMAL/NUMERIC, never FLOAT

**Mistake 4: No timestamps**
- Always add created_at and updated_at

**Mistake 5: No constraints**
- Use NOT NULL, CHECK, UNIQUE, FOREIGN KEY

**Mistake 6: Premature optimization**
- Start normalized, denormalize only when needed

Remember: Good schema design prevents 80% of performance problems. Design for correctness first, optimize for speed second.
