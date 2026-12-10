# Money Quest — Kids Virtual Savings Game

A playful, pretend-money savings game. It does **not** connect to banks, payment apps, or real money.

## What is included

- Parent access plus a separate 4–8 digit PIN for every child
- Multiple child profiles
- Spending and Savings buckets for each child
- Parent can add or remove pretend money
- Weekly or monthly automatic allowance schedules
- Kids can move money from Spending to Savings
- Parent can create savings goals; kids can contribute from Spending to a selected goal
- Currency display setting (USD, INR, EUR, GBP, CAD, AUD, JPY)
- Shared JSON state stored in Cloudflare KV so devices see the same game
- GitHub Pages frontend

## Important behavior

This starter is configured for **one family** with one Parent PIN and an individual PIN for each child. It is suitable for a family learning game, not sensitive information or real financial accounts. Child PINs are a simple family access control, not production-grade authentication. Do not reuse banking, email, or device passwords.

Automatic allowances are applied the next time a parent or kid opens/syncs the game after the due date. The Worker catches up missed weekly/monthly deposits when it next runs. If the game is not opened on the due date, the balance is updated on the next visit.

## 1. Create cloud JSON storage

1. Create a free Cloudflare account at https://dash.cloudflare.com/.
2. Open **Workers & Pages → KV** and create a namespace named `MONEY_QUEST_DATA`.
3. Copy its namespace ID.
4. Install Node.js (LTS) and Wrangler, then log in:

   ```bash
   npm install -g wrangler
   wrangler login
   ```

5. In this folder, edit `worker/wrangler.toml` and replace `REPLACE_WITH_YOUR_KV_NAMESPACE_ID` with the namespace ID.
6. From the `worker` folder, add the Parent PIN secret (choose your own number):

   ```bash
   wrangler secret put PARENT_PIN
   ```

7. Deploy the Worker:

   ```bash
   wrangler deploy
   ```

8. Copy the deployed Worker URL, for example `https://money-quest-api.YOUR-SUBDOMAIN.workers.dev`.

## 2. Connect the website to the Worker

1. Open `site/app.js`.
2. Replace `https://YOUR-WORKER.workers.dev` in the `API_BASE` constant with your deployed Worker URL.
3. Save the file.

## 3. Publish the website with GitHub Pages

1. Create a GitHub repository, for example `kids-savings-game`.
2. Upload the **contents of the `site` folder** to the repository root (so `index.html` is at the root).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for the Pages URL to appear. Open it on the parent's and kids' devices.
6. Use the Parent PIN for parent access. Set each child’s PIN in Parent dashboard → Kids Settings before that child signs in.

Keep the Worker PINs out of GitHub. Never commit real family secrets or private data. The app's game balances live in Cloudflare KV, not in the GitHub repository.

## 4. First login

The first successful login initializes a sample profile called **First Kid**, with a small pretend welcome balance and a sample savings goal. Sign in as Parent, then use **Add / manage kids** near the top of the dashboard. Enter a child’s name (and optional age) in the **Manage kids’ profiles** section and choose **Create child profile**. The **Existing child profiles** list has a **Delete profile** button for every child. Deleting a profile permanently removes that child’s virtual balances, PIN, goals, allowance schedule and activity history. You may delete the final profile too; the parent can create a new profile afterward.

## JSON data shape

The shared KV value is one JSON object similar to:

```json
{
  "version": 2,
  "currency": "USD",
  "children": [
    {
      "id": "kid-1",
      "name": "First Kid",
      "age": null,
      "spending": 10,
      "savings": 5,
      "stars": 0,
      "goals": [],
      "transactions": [],
      "allowance": {
        "amount": 5,
        "frequency": "weekly",
        "bucket": "savings",
        "nextAt": "2026-12-17T12:00:00.000Z"
      }
    }
  ]
}
```

## Current starter limitations

- One family per Worker deployment.
- Child PINs are basic convenience-level access controls; do not use this for real financial or sensitive data.
- The currency selector changes the display currency only; it does not convert amounts.
- Allowance catch-up happens on the next app sync, not at an exact scheduled minute.
- For stronger privacy, unique child logins, multiple families, editable goals, or a production launch, add proper authentication and per-family access rules before sharing broadly.

## Individual child PINs (updated)

Each child now has a separate 4–8 digit PIN. Sign in as **Parent** using `PARENT_PIN`, open **Kids Settings**, choose a child, enter their PIN, and select **Set / reset child PIN**. The child then selects their name on the login screen and enters that PIN. A child session receives only that child's profile and can only transfer that child's spending balance into savings. The parent PIN remains the family administrator PIN.

The Worker stores a random per-child salt and SHA-256 PIN hash; it does not store the child's PIN in plain text. `/api/profiles` exposes only profile IDs and names so the login picker can be populated before authentication. Existing child profiles need a PIN set once by the parent after deploying this Worker update.

**Deploy note:** redeploy the updated `worker/worker.js` as well as publishing the updated `site` files. The child PIN feature requires both updates; keeping the old Worker will not support per-child PINs.


## Latest UI fix: child profile management

The current version lists every child under **Parent → Manage kids’ profiles → Existing child profiles**, with a visible **Delete profile** button for each profile. The Kids Settings child selector is populated from the family state and the profile list endpoint, with clear empty/loading states. You can delete the final profile too; the parent dashboard remains available so you can create a new profile.

Because this release also permits an empty child list, redeploy the updated Cloudflare Worker code from `worker/worker.js` as well as replacing the GitHub Pages `site` files. For an existing deployment, do not overwrite your current `wrangler.toml`: keep its Worker name and `GAME_DATA` KV namespace ID, and keep the existing `PARENT_PIN` secret. The HTML references versioned `app.js` and `styles.css` URLs to avoid stale browser caches.
