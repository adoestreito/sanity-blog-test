# Sanity Setup Complete ✓

## What's Been Done

### 1. Blog Schema Created
- Created `post` document type in `studio/schemaTypes/post.ts`
- Fields: title, slug, publishedAt, excerpt, body
- Schema deployed to Sanity Content Lake (projectId: vhzgofrv, dataset: production)

### 2. Next.js Integration
- Installed `next-sanity` and `@sanity/image-url`
- Created Sanity client at `web/src/sanity/client.ts`
- Environment variables configured in `web/.env.local`:
  - NEXT_PUBLIC_SANITY_PROJECT_ID=vhzgofrv
  - NEXT_PUBLIC_SANITY_DATASET=production

### 3. Blog Pages
- **Home page** (`web/src/app/page.tsx`): Lists all published posts
- **Post page** (`web/src/app/[slug]/page.tsx`): Displays individual post with Portable Text rendering
- Both pages use ISR with 30-second revalidation

### 4. Sample Content
- Created and published 2 sample blog posts:
  1. "Welcome to Humans Left the Chat"
  2. "The Evolution of AI Assistants"

## Next Steps

### Run the Studio
```bash
cd studio
npm run dev
```
Studio will be available at http://localhost:3333

### Run the Next.js App
```bash
cd web
npm run dev
```
App will be available at http://localhost:3000

### Add More Content
1. Open the Studio at http://localhost:3333
2. Create new posts with the Post document type
3. Fill in title, slug, excerpt, and body
4. Publish when ready

## Architecture

This is a **standalone Studio setup** (recommended):
- `studio/` - Independent Sanity Studio
- `web/` - Next.js blog application
- Studio and app run separately and communicate via Sanity's Content Lake

## What You Can Do Next

Ask me about:
- **Visual Editing** - Click-to-edit in Presentation tool
- **TypeGen** - Type-safe queries with generated types
- **SEO** - Metadata, sitemaps, and Open Graph
- **Studio Structure** - Customize the Studio sidebar
- **i18n** - Multi-language content
