---
title: "Forget RDS: How to Backup Your SQLite Rails App to S3 for Free"
categories: selfnote
tags: [rails, sqlite, devops, storage]
image:
 path: /assets/images/2026-12-16-Forget-Rds-How-To-Backup-Your-Sqlite-Rails-App-To-S3-For-Free/feature.webp
---

# SQLite for Production: How to use Litestream for S3 disaster recovery

For a long time, the "industry standard" for production was Postgres. People would tell you, *"You can't use SQLite in production, it's not a real database!"* 

But in 2026, Rails 8 has proven that this is simply not true. SQLite is incredibly fast, easy to manage, and it eliminates the complexity of running a database server. 

The one valid fear that remains is: **What happens if my server catches fire?** If your database is a single file on a disk, a server crash means your data is gone forever. 

The solution isn't to switch to a massive, expensive managed database. The solution is **Litestream**.

## What is Litestream?

Litestream is a lightweight tool that runs as a "sidecar" process next to your Rails app. It watches your SQLite database file for any changes, and as soon as a write happens, it streams those changes to S3, Google Cloud Storage, or Cloudflare R2. 

If your server dies, you simply spin up a new server, run a `restore` command, and your database is back to the exact second it was before the crash.

Here is how to set it up in your Rails 8 app.

## STEP 1: The Infrastructure

You don't need to install Litestream in your Rails code. It is an external binary that runs on your Linux server. 

If you are using **Kamal 2**, this is incredibly simple. Kamal is designed to run multiple processes side-by-side using the `accessories` or `proxy` configuration, but the cleanest way is to add it to your `Dockerfile`.

## STEP 2: Configure the Dockerfile

You need to download the Litestream binary into your Docker image. Add this to your `Dockerfile`:

```dockerfile
# Add Litestream to your Dockerfile
ADD https://github.com/benbjohnson/litestream/releases/download/v0.3.13/litestream-v0.3.13-linux-amd64.tar.gz /tmp/litestream.tar.gz
RUN tar -C /usr/local/bin -xzf /tmp/litestream.tar.gz
```

## STEP 3: The Litestream Config

Create a file at `config/litestream.yml`. This tells Litestream where to send your data.

```yaml
# config/litestream.yml
dbs:
  - path: /rails/storage/production.sqlite3
    replicas:
      - type: s3
        bucket: my-rails-backups
        path: db/production.sqlite3
        endpoint: https://s3.us-east-1.amazonaws.com
```

You will also need to provide your AWS (or Cloudflare R2) credentials as environment variables to the container (e.g., `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`).

## STEP 4: Running the Sidecar

The easiest way to run Litestream with Kamal is to start it alongside your Rails server. Update your `Procfile` or your entrypoint command. 

Your server startup script should now look like this:

```bash
# Start Litestream in the background, then start Rails
litestream replicate -config /rails/config/litestream.yml &
bin/rails server
```

Now, Litestream is silently watching every single transaction in your database. Every time you save a user, create a post, or update an order, that data is instantly replicated to your S3 bucket.

## STEP 5: How to Recover

If your server gets deleted or corrupted, the process to bring your data back is terrifyingly simple. 

1. Spin up a new server.
2. Install Litestream.
3. Run one command:

```bash
litestream restore -config /rails/config/litestream.yml /rails/storage/production.sqlite3
```

Litestream will reach out to S3, download the latest version of your database, and recreate your entire state. Your Rails app will come back online as if nothing ever happened.

## Why this is a "Pro" Move

1. **RPO (Recovery Point Objective):** Because Litestream replicates continuously, you have near-zero data loss. 
2. **Cost:** You are only paying for the storage of the file in S3, which costs pennies. You are not paying for expensive Managed Postgres instances.
3. **Simplicity:** You don't need to learn `pg_dump` or worry about database user permissions. You are just backing up a file.

## Summary

SQLite for production is no longer a "hack." With Rails 8, it is a legitimate architecture choice for high-traffic apps. By adding Litestream, you solve the only remaining problem (disaster recovery) while keeping your stack minimal and your costs low.

Don't let the "managed database" industry scare you into paying $50/month for a database you don't need. Keep it boring. Keep it simple. Keep it on S3.

***

*Are you currently running SQLite in production? What are your biggest fears about the switch? Let me know in the comments! 👇*