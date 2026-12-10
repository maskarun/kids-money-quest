# Money Quest — Kids Virtual Savings Game

A playful, pretend-money savings game. It does **not** connect to banks, payment apps, or real money.

## What is included

- Parent and Kid views with separate PINs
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

This starter is configured for **one family** with a shared Parent PIN and a shared Kid PIN. It is suitable for a family learning game, not sensitive information or real financial accounts. Anyone who knows the Kid PIN can open any child's profile. Do not reuse banking, email, or device passwords. The Worker uses a simple PIN check and permissive CORS for a low-stakes game; it is not an authentication system for a production financial product.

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
6. From the `worker` folder, add two PIN secrets (choose your own numbers):

   ```bash
   wrangler secret put PARENT_PIN
   wrangler secret put KID_PIN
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
6. Use the Parent PIN for parent access and Kid PIN for kid access.

Keep the Worker PINs out of GitHub. Never commit real family secrets or private data. The app's game balances live in Cloudflare KV, not in the GitHub repository.

## 4. First login

The first successful login initializes a sample profile called **First Kid**, with a small pretend welcome balance and a sample savings goal. Sign in as Parent, then use **Add a child** to create the actual child profiles. You can then use **Manage a balance** and **Allowance schedule**.

## JSON data shape

The shared KV value is one JSON object similar to:

```json
{
  "version": 1,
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
- One shared Kid PIN (not a unique PIN per child).
- The currency selector changes the display currency only; it does not convert amounts.
- Allowance catch-up happens on the next app sync, not at an exact scheduled minute.
- For stronger privacy, unique child logins, multiple families, editable goals, or a production launch, add proper authentication and per-family access rules before sharing broadly.
