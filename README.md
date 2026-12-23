# free-claude-access

Follow-gated page listing the official free Claude programs, by @onchainelvis.

## Edit offers
Open `index.html` and change the `CONFIG` block near the bottom (handle, "last checked" date, and the `offers` list). Each offer has `name`, `status` ("open", "paid" for paid-plan-only offers, or "closed"), `what`, `who`, `after`, `url`. Only use official claude.com / anthropic.com links.

## Deploy
1. Create a GitHub repo and push this folder:
   ```
   git init
   git add .
   git commit -m "free claude access page"
   git branch -M main
   git remote add origin https://github.com/ELVISWEB3/free-claude-access.git
   git push -u origin main
   ```
2. On vercel.com: Add New > Project > import the repo > Framework preset "Other" > Deploy. No build step needed.

## Note
X doesn't let a website check whether someone followed you, so the follow step is honor-based (the unlock button enables after the follow page is opened). A visitor's progress is saved in their browser, so returning visitors land on the unlocked step.
