# Humans Left The Chat

A Next.js blog powered by Sanity CMS with a headless content management system.

## 📋 Prerequisites

- Node.js 18+ (tested with v22.16.0)
- npm 9+ (tested with v10.9.2)
- A Sanity account (free at [sanity.io](https://www.sanity.io))

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd humansleftthechat
```

### 2. Set Up the Sanity Studio

```bash
cd studio
npm install
npm run dev
```

The Sanity Studio will be available at [http://localhost:3333](http://localhost:3333)

### 3. Set Up the Next.js Web Application

Open a new terminal window:

```bash
cd web
npm install
```

Create a `.env.local` file in the `web` directory:

```env
NEXT_PUBLIC_SANITY_PROJECT_ID=vhzgofrv
NEXT_PUBLIC_SANITY_DATASET=production
```

> **Note:** The Sanity project ID is public and safe to commit. If you're setting up your own Sanity project, replace `vhzgofrv` with your project ID from [sanity.io/manage](https://www.sanity.io/manage).

Start the development server:

```bash
npm run dev
```

The web app will be available at [http://localhost:3000](http://localhost:3000)

## 🏗️ Project Structure

```
humansleftthechat/
├── studio/          # Sanity Studio (CMS interface)
│   ├── schemaTypes/ # Content schemas (post, etc.)
│   └── sanity.config.ts
└── web/             # Next.js frontend
    └── src/
        └── app/     # Next.js app directory
```

## 📝 Content Management

### Adding Content

1. Start the Sanity Studio: `cd studio && npm run dev`
2. Open [http://localhost:3333](http://localhost:3333)
3. Create and publish posts
4. Content will automatically appear in the Next.js app

### Schema Types

The project includes a `post` content type with fields for blog articles. You can extend this in `studio/schemaTypes/`.

## 🚢 Deployment

### Deploy Sanity Studio

```bash
cd studio
npm run build
npm run deploy
```

This will deploy your Studio to `<your-project>.sanity.studio`

### Deploy Next.js App

The Next.js app can be deployed to Vercel:

```bash
cd web
npm run build
```

Deploy to [Vercel](https://vercel.com):
1. Push your code to GitHub
2. Import the project in Vercel
3. Set the root directory to `web`
4. Add environment variables in Vercel dashboard
5. Deploy!

## 🛠️ Development

### Available Scripts

**Studio:**
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run deploy` - Deploy Studio to Sanity

**Web:**
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## 🔐 Environment Variables

### Web App

Create `web/.env.local`:

```env
NEXT_PUBLIC_SANITY_PROJECT_ID=your-project-id
NEXT_PUBLIC_SANITY_DATASET=production
```

> The `.env.local` file is gitignored and will not be committed.

## 📚 Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Sanity Documentation](https://www.sanity.io/docs)
- [Sanity + Next.js Guide](https://www.sanity.io/guides/sanity-nextjs-preview)

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is private and unlicensed.
