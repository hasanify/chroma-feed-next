````md
# Antigravity Pinterest-Style App — Full Implementation Plan

(Next.js 16 + Supabase + Prisma + Embeddings)

# App Name - ChromaFeed

---

## 1. Objective

Build a Pinterest-style image discovery system where feed generation is controlled by:

- Dominant color (real-time UI input)
- User-selected categories (persisted globally)
- User behavior (interactions)
- Semantic similarity (vector embeddings)

Two feeds:

- Explore Feed → global, trending, color-filtered
- Personal Feed → category + color + behavior + embedding ranked

---

## 2. Core Principles

1. Color is a hard constraint (filter layer)
2. Embeddings are a ranking layer (not filtering)
3. Categories act as user-defined boundaries
4. Behavior continuously updates user preference vector
5. System must never return empty feeds

---

## 3. Tech Stack

- Next.js 16 (App Router, Server Components, Server Actions)
- Supabase (Postgres + Auth + Storage)
- Prisma ORM
- pgvector (vector search inside Postgres)
- Google Stitch (UI generation)
- BullMQ (background jobs)

---

## 4. System Architecture

Single app, but logically separated:

Frontend (Next.js UI)
↓
Server Actions (API layer)
↓
Prisma ORM
↓
Postgres (Supabase + pgvector)

Background:

- Workers (embedding, aggregation)
- Interaction tracking

---

## 5. Data Model (Prisma)

```prisma
model User {
  id        String   @id @default(uuid())
  email     String   @unique
  createdAt DateTime @default(now())

  settings  UserSettings?
}

model UserSettings {
  userId     String   @id
  categories String[]

  user User @relation(fields: [userId], references: [id])
}

model Image {
  id            String   @id @default(uuid())
  url           String
  dominantColor String
  colorBucket   Int
  categories    String[]
  embedding     Float[]
  createdAt     DateTime @default(now())

  @@index([colorBucket])
}

model Interaction {
  id        String   @id @default(uuid())
  userId    String
  imageId   String
  weight    Float
  createdAt DateTime @default(now())
}

model UserEmbedding {
  userId String @id
  vector Float[]
}
```
````

---

## 6. Authentication

Using Supabase Google OAuth.

Flow:

1. User clicks login
2. Redirect to Google
3. Supabase returns session
4. Session stored in cookies
5. Server Components read session

---

## 7. Color System

### Problem

Exact HEX matching causes empty results.

### Solution

Use bucketed color space.

### Implementation

- Convert RGB → reduced palette
- Map to integer bucket (0–255)

```ts
function colorToBucket(hex: string): number {
  // reduce RGB precision
}
```

### Matching

- Find nearby buckets
- Query using IN clause

---

## 8. Embedding System

### Purpose

Capture semantic meaning of images.

### Model Options

- CLIP
- SigLIP

### Storage

```sql
ALTER TABLE "Image"
ADD COLUMN embedding vector(512);

CREATE INDEX ON "Image"
USING ivfflat (embedding vector_cosine_ops);
```

---

## 9. User Behavior System

### Signals

| Action | Weight |
| ------ | ------ |
| View   | 0.1    |
| Click  | 0.3    |
| Like   | 0.7    |
| Save   | 1.0    |

### Storage

Each interaction stored as row.

---

## 10. User Embedding

### Purpose

Represent user taste.

### Computation

```
userEmbedding =
  Σ(imageEmbedding × weight) / totalWeight
```

### Incremental Update

```
newEmbedding =
  oldEmbedding * 0.9 +
  imageEmbedding * weight
```

---

## 11. Feed Generation

### Step 1: Filter

- colorBucket IN (...)
- categories overlap

### Step 2: Vector Ranking

```sql
SELECT *,
  1 - (embedding <=> userEmbedding) AS similarity
FROM "Image"
WHERE colorBucket IN (...)
AND categories && (...)
ORDER BY similarity DESC
LIMIT 50;
```

---

## 12. Feed Types

### Explore Feed

- Uses:
  - color filter
  - recency
  - randomness

### Personal Feed

- Uses:
  - color
  - categories
  - embedding similarity
  - behavior signals

---

## 13. Ranking Formula

```
score =
  colorMatch +
  categoryMatch +
  embeddingSimilarity +
  recency +
  randomness
```

---

## 14. State Management

### Global (DB)

- categories

### Local (Client)

- selectedColor

```ts
const useStore = create({
  selectedColor: "#ff0000",
});
```

---

## 15. UI Generation (MANDATORY)

All UI must be generated using Google Stitch.

### Prompt

```
Create a Pinterest-style web app UI with:

- Masonry grid layout
- Infinite scroll
- Sticky color picker
- Two tabs (Explore, Personal)
- Category selector page
- Minimal modern design
- Fully responsive
```

---

## 16. Pages

```
/feed/explore
/feed/personal
/settings
```

---

## 17. Server Actions

### Update Categories

```ts
export async function updateCategories(categories: string[]) {
  await prisma.userSettings.upsert({
    where: { userId },
    update: { categories },
    create: { userId, categories },
  });
}
```

---

### Fetch Feed

```ts
export async function getFeed({ color, type }) {
  const buckets = mapColorToBuckets(color);

  if (type === "explore") return getExplore(buckets);
  return getUserFeed(buckets);
}
```

---

## 18. Performance

- ANN index (pgvector)
- caching by color + category
- cursor pagination
- CDN for images

---

## 19. Failure Handling

- Expand color radius if no results
- Drop category filter if needed
- Inject randomness

---

## 20. Execution Order

1. Setup Supabase
2. Prisma schema
3. Auth
4. Feed queries
5. Embeddings
6. Behavior tracking
7. UI (Google Stitch)
8. Optimization

---

## 21. Final Result

System becomes:

- color-aware
- behavior-trained
- embedding-ranked
- continuously adapting
