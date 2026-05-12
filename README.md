# Shahinur Fashion Gallery 🛍️

একটি সম্পূর্ণ fashion e-commerce website — Next.js + PostgreSQL + Vercel।

## ⚡ Vercel-এ ফ্রিতে Deploy করার গাইড

### Step 1 — Database তৈরি (Neon - ফ্রি)

1. **neon.tech** এ যান → Sign Up (Google দিয়ে)
2. "New Project" ক্লিক করুন
3. Project name দিন → "Create Project"
4. Dashboard-এ **Connection String** কপি করুন
   - এটা দেখতে এরকম: `postgresql://user:pass@host/db?sslmode=require`

### Step 2 — GitHub-এ Code Upload

1. **github.com** এ যান → New Repository তৈরি করুন
2. এই folder-এর সব files GitHub-এ upload করুন:
   - "uploading an existing file" অপশন ব্যবহার করুন
   - সব files select করে drag & drop করুন
3. "Commit changes" ক্লিক করুন

### Step 3 — Vercel-এ Deploy

1. **vercel.com** এ যান → Sign Up with GitHub
2. "Add New Project" → আপনার GitHub repo select করুন
3. "Import" ক্লিক করুন
4. **Environment Variables** যোগ করুন:
   ```
   DATABASE_URL = [Neon থেকে কপি করা connection string]
   ```
5. "Deploy" ক্লিক করুন → ৩-৪ মিনিট অপেক্ষা করুন
6. আপনার live URL পাবেন! যেমন: `shahinur-fashion.vercel.app`

### Step 4 — Database Setup (একবারই করতে হবে)

Deploy হওয়ার পরে, Vercel dashboard থেকে:

1. আপনার project → "Functions" tab
2. অথবা locally terminal-এ:
```bash
npm install
DATABASE_URL="your-neon-url" npm run db:push
DATABASE_URL="your-neon-url" npx tsx lib/seed.ts
```

এতে database তৈরি হবে এবং sample products যোগ হবে।

---

## 💻 Locally চালানো

```bash
# 1. Dependencies install
npm install

# 2. Environment file তৈরি
cp .env.example .env.local
# .env.local ফাইলে DATABASE_URL দিন

# 3. Database setup
npm run db:push
npx tsx lib/seed.ts

# 4. Start করুন
npm run dev
```

Browser-এ খুলুন: http://localhost:3000

---

## 📁 Project Structure

```
app/
├── page.tsx          → Homepage
├── products/         → Product listing + detail
├── cart/             → Shopping cart
├── checkout/         → Checkout
├── orders/           → Order tracking
├── wishlist/         → Wishlist
├── api/              → Backend API routes
│   ├── products/     → Products API
│   ├── categories/   → Categories API
│   └── orders/       → Orders API
components/
├── Navbar.tsx        → Navigation
├── Footer.tsx        → Footer
├── AddToCartButton   → Cart button
└── ProductActions    → Size/color/qty
lib/
├── db.ts             → Database connection
├── schema.ts         → Database tables
├── cart.ts           → Cart (localStorage)
└── seed.ts           → Sample data
```

---

## ✅ Features

- ✅ সম্পূর্ণ Product catalog
- ✅ Category filtering + Search
- ✅ Shopping Cart (localStorage)
- ✅ Wishlist
- ✅ Checkout with shipping form
- ✅ Order tracking by email
- ✅ Responsive mobile design
- ✅ Free deployment on Vercel
- ✅ Free PostgreSQL on Neon

## 🆓 সম্পূর্ণ ফ্রি

| Service | Free Tier |
|---------|-----------|
| Vercel | 100GB bandwidth/month |
| Neon DB | 0.5GB storage, unlimited queries |
| Total | $0/month |
