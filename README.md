# WinsomePay USDT Poster Bot

Generates varied, premium teal/neon-green/gold 3D poster artwork, adds readable Hindi/English text, then publishes it to a Telegram channel using GitHub Actions.

## Important content boundary

This starter generates **educational and risk-awareness content** about USDT and digital-asset transactions. It does not generate buy/sell calls, price predictions, guaranteed returns, fake payment proofs, fabricated rates, or unsupported claims about WinsomePay. It is not a substitute for legal/compliance review. Use only where lawful and follow applicable age, KYC/AML, advertising, and platform requirements.

## What it does

- Randomly chooses from 8 USDT educational topics.
- Uses OpenAI image generation for a fresh 3D background on every run.
- Adds the exact text using SVG/Sharp, improving Hindi text legibility.
- Exports a 1080 × 1350 (4:5) JPEG.
- Publishes the poster and caption to Telegram.
- Saves the image as a GitHub Actions artifact for 14 days.
- Supports manual run and daily schedules at 1:00 PM and 5:00 PM IST.

## 1. Upload to GitHub

Create a repository named `winsomepay-usdt-poster-bot`. Extract this ZIP and upload all files, keeping the folders as shown.

## 2. Add repository secrets

Go to **Settings → Secrets and variables → Actions → New repository secret**:

| Secret | Value |
|---|---|
| `OPENAI_API_KEY` | Your OpenAI API key |
| `TELEGRAM_BOT_TOKEN` | Token from Telegram BotFather |
| `TELEGRAM_CHAT_ID` | Channel username such as `@your_channel`, or numeric channel ID |

Do not put credentials in code or commit them to GitHub.

## 3. Configure Telegram

1. Create a bot with Telegram's official `@BotFather`.
2. Add the bot as an administrator in your channel.
3. Grant permission to post messages.
4. Set `TELEGRAM_CHAT_ID` to the channel username or numeric ID.

## 4. Optional repository variables

Under **Settings → Secrets and variables → Actions → Variables**, you may add:

- `APPROVED_BRAND_FACTS`: only verified, legally approved brand facts separated by `|`. These appear in the small information strip. Leave unset if none.
- `POST_FOOTER`: a short compliance footer. Keep it factual and reviewed.

Do not add unverified claims such as "100% secure", "best rate", "zero fees", "instant settlement", guaranteed outcomes, licensing, registrations, or 24/7 support unless verified and approved.

## 5. Run manually

Go to **Actions → WinsomePay USDT Poster Bot → Run workflow**. Check the logs and download the `winsomepay-usdt-posters-*` artifact to inspect the generated image.

## 6. Automatic schedule

| India time (IST) | GitHub UTC cron |
|---|---|
| 1:00 PM | `30 7 * * *` |
| 5:00 PM | `30 11 * * *` |

GitHub scheduled workflows can be delayed during high load. The workflow must be on the repository's default branch.

## 7. Local run (optional)

Requires Node.js 20+ and Noto fonts for correct Hindi rendering.

```bash
npm install
```

Set the three environment variables, then run:

```bash
npm start
```

Never commit a `.env` file or secrets.

## Costs and limitations

- OpenAI image generation is paid according to current API pricing and account usage.
- GitHub Actions usage is subject to plan limits.
- AI-generated backgrounds vary each time; the text is overlaid separately for better spelling accuracy.
- Review the first outputs and any public-facing financial content before relying on it.
- Telegram publishing happens automatically after image generation succeeds.
