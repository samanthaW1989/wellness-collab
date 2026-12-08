# Wellness Collab: how to put the site online

This is a one-time setup for you. It takes about 30 to 45 minutes, and everything in it is free except the domain name.

When you're done:
- Anyone can visit the site and read it. Visitors can't change anything.
- Your mom logs in to a simple editor with just her email address. From there she writes posts, changes her bio and uploads photos.
- Her changes show up on the site a minute or two after she clicks Save.

What runs it:
- **GitHub** stores the site's files and hosts the website for free (GitHub Pages).
- **Pages CMS** (app.pagescms.org) is the free editor your mom uses. It saves her changes into the site's files for her.

---

## Step 1: Create a GitHub account (you, not your mom)

1. Go to github.com and sign up. Pick a username you're happy with, because it shows up in the site address until you connect your domain.
2. Confirm your email address.

## Step 2: Upload the site

1. On GitHub, click **+** (top right), then **New repository**.
2. Name it `wellness-collab`, set it to **Public**, and click **Create repository**.
3. On the next page, click **uploading an existing file**.
4. Unzip `wellness-collab-site.zip` on your computer. Open the folder and drag everything inside it into the upload box: `index.html`, the `content` folder, the `uploads` folder and the guides.
5. Click **Commit changes**.

**Important: the hidden settings file.** The folder also contains a file called `.pages.yml`. Because its name starts with a dot, Macs and some PCs hide it, so it may not get uploaded. To add it by hand:
1. In your repository, click **Add file**, then **Create new file**.
2. Name it exactly `.pages.yml`.
3. Open `pages-settings-copy.txt` from the zip, copy everything in it and paste it in.
4. Click **Commit changes**.

## Step 3: Turn on the website

1. In your repository, click **Settings**, then **Pages** in the left menu.
2. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main**, folder to **/ (root)**, and click **Save**.
3. Wait a minute or two, then refresh. A link appears at the top, something like `https://yourusername.github.io/wellness-collab/`. That is the live site.

## Step 4: Set up your mom's editor

1. Go to **app.pagescms.org** and click **Sign in with GitHub**.
2. When it asks, install the Pages CMS app and give it access to the `wellness-collab` repository.
3. Open the `wellness-collab` project. You should see two sections: **Blog posts & recipes** and **Home page, About & site text**. If you don't, the `.pages.yml` file from Step 2 is missing.
4. Open **Collaborators** in the project settings and invite your mom's email address.
5. She gets an email with a sign-in link and does **not** need a GitHub account. Give her `EDITING-GUIDE.md`, or just walk her through it once.

Only people you invite can edit. Everyone else can only view the site.

## Step 5: Connect your domain (optional, about $10–15 a year)

1. Buy the domain (for example `wellnesscollab.com`) from Cloudflare, Porkbun or Namecheap.
2. On GitHub, go to **Settings → Pages → Custom domain**, type the domain and click **Save**.
3. In your domain company's DNS settings, add these records:
   - Four **A** records for `@` (the bare domain), pointing to:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One **CNAME** record for `www`, pointing to `yourusername.github.io`
4. DNS can take from a few minutes to a day. Once GitHub shows the domain as working, tick **Enforce HTTPS**.

---

## Good to know

- **Everything runs from two files:** `content/site.json` (all the page text, the profile photo, challenges and resources) and `content/posts.json` (the blog posts and recipes). Pages CMS edits these for her. You never need to touch them.
- **Photos** she uploads go into the `uploads` folder automatically.
- **Mistakes can be undone.** GitHub keeps every past version, so nothing she does is permanent.
- **The newsletter box** links to the Facebook group for now. If she wants a real email newsletter later, a free service like MailerLite or Buttondown can be added.
- **Cost:** GitHub Pages and Pages CMS are free. The only cost is the domain.
