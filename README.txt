VELTRIX — Updated website package
=================================

Files:
- index.html: responsive bilingual VELTRIX site with black/gold design.

Included updates:
- Official social links: Telegram https://t.me/VELTRIXDM, YouTube https://youtube.com/@iska-dz, TikTok https://www.tiktok.com/@signaldmt
- Crypto market table showing the top 10 assets by market capitalization, USD price, 24-hour change and market cap.
- Market data is requested from CoinGecko's public API and refreshed every 60 seconds. Availability/rate limits are controlled by CoinGecko; if the API is unavailable, the page displays a message rather than fabricated prices.
- Arabic/English language switch and responsive mobile layout.

Update the existing GitHub Pages site WITHOUT changing its URL:
1. Download and extract this ZIP on your phone.
2. Open your existing GitHub repository: nemer22/VELTRIXWeb-.
3. Replace the existing index.html in the repository root with this new index.html (keep the filename exactly index.html).
4. Commit the change to the same main branch.
5. GitHub Pages will redeploy automatically. The repository name and Pages settings must remain unchanged, so the site URL remains:
   https://nemer22.github.io/VELTRIXWeb-/

Notes:
- No Telegram bot token or API secret is included in this front-end package.
- The live Telegram auto-post integration is a separate next phase and is not yet enabled by this ZIP.
- The market section uses public CoinGecko API access and may be subject to rate limits or browser/network availability.
