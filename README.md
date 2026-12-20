# FounderOS — AI Services Business Dashboard

Static HTML dashboard prepared for Vercel.

## Deploy with Vercel CLI
1. Extract this ZIP.
2. Open a terminal in the extracted folder.
3. Install the CLI if needed: `npm i -g vercel`
4. Run `vercel` and follow the prompts.
5. For production deployment, run `vercel --prod`.

## Deploy through GitHub
1. Upload the contents of this folder to a GitHub repository.
2. Import that repository in Vercel (**Add New → Project**).
3. Choose **Other** as the framework preset.
4. Set the output directory to `.` and deploy.

## Data storage
Records are saved in browser localStorage, separately per browser/device. This version does not provide cloud sync or multi-user accounts. Export backups regularly. Chart.js and Lucide are loaded from public CDNs and need an internet connection.
