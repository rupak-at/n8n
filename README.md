# Gmail to Discord with n8n

This project runs n8n in Docker and includes an importable workflow that checks
Gmail once per day at **11:10 AM Nepal time (`Asia/Kathmandu`)**. Every new email
since the previous poll is posted to Discord. Downloaded email attachments are
posted as separate Discord messages.

## 1. Configure the environment

```bash
cp .env.example .env
openssl rand -hex 32
```

Put the generated value in `N8N_ENCRYPTION_KEY` and put the Discord webhook URL
in `DISCORD_WEBHOOK_URL`. Keep `.env` private.

For a deployed instance, also set the public `N8N_HOST`, `N8N_PROTOCOL=https`,
`WEBHOOK_URL`, and `N8N_SECURE_COOKIE=true`. Pin `N8N_VERSION` to a tested
release before production deployment.

## 2. Start n8n

```bash
docker compose up -d
```

Open <http://localhost:5678> and create the n8n owner account.

## 3. Import and connect Gmail

1. Import `workflows/gmail-to-discord.json` from the n8n workflow editor.
2. Open **Gmail at 11:10**.
3. Create/select a Gmail OAuth2 credential and finish Google's consent flow.
4. Save the workflow.
5. Send a test email, temporarily change the trigger to every minute, and
   activate it for a test. Restore **Every Day, 11:10** afterward.
6. Activate the workflow.

The Gmail Trigger maintains its own polling cursor. On its first production
poll it establishes the starting point; later polls return emails received
since the prior poll. It does not mark messages as read.

## Behavior and limits

- The workflow accepts both read and unread mail and has no sender filter.
- Discord message text is shortened to fit its 2,000-character limit.
- Attachments are uploaded one at a time. Discord normally rejects files over
  its server/channel upload limit (commonly 10 MiB); that attachment execution
  continues with an error so other items can still run.
- n8n stores downloaded binary data on its persistent filesystem volume and
  prunes execution history after seven days by default.
- The Discord webhook URL grants posting access. Rotate it immediately if it is
  exposed.

## Useful commands

```bash
docker compose logs -f n8n
docker compose stop
docker compose pull
docker compose up -d
```

Back up the `n8n_data` Docker volume and the exact encryption key together.
Credentials cannot be recovered from the database without that key.
