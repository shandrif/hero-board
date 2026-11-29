# Hero Board — setup

## 1. Database (one time)
Supabase → project **hm-fieldnote** → SQL Editor → New query → paste all of `supabase-setup.sql` → Run.
Then run `supabase-patch-1.sql` … `supabase-patch-10.sql` the same way, **in numbe## 2. Put the site online (GitHub Pages, free)
The repository is `shandrif/hero-board`. GitHub Pages publishes `main`, folder `/ (root)` (Repository → Settings → Pages → Source: "Deploy from a branch").
The custom domain comes from the `CNAME` file, so the site is at **https://heroboard.hmreport.com/** (GitHub normally redirects the old `shandrif.github.io/hero-board/` address there).

Files the site needs (all in the repository root):
- Pages: `index.html`, `admin.html`, `staff.html`
- Scripts and styles: `common.js`, `config.js`, `export.js`, `motion.js`, `updates.js`, `style.css`
- App icon and install: `manifest.json`, `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon-32.png`
- GitHub Pages: `CNAME` (custom domain), `.nojekyll`

Not part of the site: `supabase-setup.sql` and `supabase-patch-*.sql` (run in Supabase, step 1), `supabase/functions/hb-media` (Supabase Edge Function for photos/videos in a private Cloudflare R2 bucket; secrets `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET`), `scripts/span_sync.py` (weekly Span of Control sync).

## 3. Pages
| Page | Who | Address |
|---|---|---|
| Sign in (everyone) | You and store managers | `https://heroboard.hmreport.com/` — User ID "Admin" for you, Store ID (HM001…) for stores |
| Admin | You | `…/admin.html` — opens automatically after the admin signs in |
| Staff | Staff (opened from the WhatsApp link) | `…/staff.html?k=…` — made automatically per store |

r ID "Admin" for you, Store ID (HM001…) for stores |

| Staff | Staff (opened from the WhatsApp link) | made automatically |

## 4. Weekly routine
1. Admin → **Hero Weeks** → New hero week → add products (or upload the product template) → **Publish**.
2. Store managers see it instantly → tap **I acknowledge** → **Share on WhatsApp** to their staff group.
3. Staff open the link → enter name + Employee ID → **I'm aware**.
4. Admin → **Dashboard** to watch progress live. **Copy for WhatsApp** gives you a ready follow-up list.

## First-time store setup
Admin → **Stores** → Download store template → fill in store names → Upload.
Each store gets a Store ID (HM001, HM002…) and a password. Click **Download all logins** to share them.
