---
title: "The Solo Developer’s Guide to GDPR: Practical Compliance"
categories: selfnote
tags: [gdpr, privacy, saas, startups]
image:
 path: /assets/images/2026-12-18-The-Solo-Developer-S-Guide-To-Gdpr-Practical-Compliance/feature.webp
---

If you live in Europe (like I do here in Lithuania) and you're building a SaaS, you have inevitably faced the "GDPR Anxiety." 

You hear the horror stories: massive fines, legal teams, and "data processing agreements" that are 50 pages long. You look at your simple Rails app and think, *"I just built a tool for managing grocery lists - do I really need to hire a lawyer?"*

The answer is: **No.** You don't need a legal team, but you *do* need a plan. 

GDPR compliance isn't about being perfect; it’s about being **accountable**. As a solo developer, you can handle 90% of your compliance by following a few simple technical rules. Here is your practical guide to staying compliant without losing your mind.

## 1. Data Minimization: The Golden Rule

The best way to avoid GDPR trouble is to **never collect data you don't need.** 

Every single database column is a liability. 
*   Do you really need their phone number? 
*   Do you need their physical address? 
*   Do you need to store their birthdate?

**The Rule:** If you aren't using the data to provide the core service, **delete it.** I’ve recently started auditing my own databases and simply dropping columns for data I collected "just in case." If the data isn't in your Postgres instance, you can't get fined for leaking it.

## 2. Ditch the "Third-Party" Bloat

This is the hardest part. Most Rails apps are leaking data constantly through third-party services.

*   **Analytics:** If you use Google Analytics or Facebook Pixel, you are sending EU user data to the US, which is currently a massive legal gray area. **Switch to self-hosted tools like Plausible or Ackee.**
*   **Fonts/CDNs:** Even loading a Google Font from their CDN sends the user's IP address to Google. **Host your fonts locally.** Rails 8 makes this easy with `rails css:install`.
*   **Email:** If you use a massive provider, make sure they have a "Data Processing Agreement" (DPA) available. (Services like Resend and Postmark are very good at this).

## 3. The "Right to be Forgotten" (Rails Implementation)

GDPR gives users the "Right to Erasure." If a user emails you and asks you to delete their data, you must be able to do it completely. 

Don't just delete their `User` record and leave their `Orders` or `Comments` floating in the database. Use **Dependent Destroy** everywhere.

```ruby
# app/models/user.rb
class User < ApplicationRecord
  # If the user is deleted, everything associated with them dies too.
  has_many :posts, dependent: :destroy
  has_many :orders, dependent: :destroy
end
```

Better yet, build a "GDPR Export/Delete" service object that recursively wipes all data related to a user, including their files in ActiveStorage.

## 4. Keep Your Secrets on the Server (Kamal 2)

GDPR compliance is all about "Security of Processing." If you keep your database passwords or API keys in a public GitHub repo or a loose `.env` file, you are violating the core requirement of data protection.

As we discussed before, use **Kamal 2** to keep your secrets in a password manager. If you leak your production database credentials, you have failed the most basic GDPR requirement: keeping personal data secure.

## 5. The "Privacy Policy" Cheat

You don't need a lawyer to write a privacy policy. You need to be **transparent**. 

Your privacy policy should be a plain-text file in your app. It should answer these three questions in human language:
1.  **What data do I collect?** (e.g., "Just your email and encrypted password.")
2.  **Why?** (e.g., "To manage your account.")
3.  **Who do I share it with?** (e.g., "Stripe for payments, Resend for emails.")

Put this on a `/privacy` page and keep it updated. If you use a tool like **[iubenda](https://www.iubenda.com/)**, they will automatically generate a legally-compliant policy that updates itself when you add new services.

## Summary: A Pragmatic Approach

GDPR is not there to punish a guy building a side project in his bedroom. It is there to stop companies from mass-surveilling people.

If you are a solo developer:
1. **Minimize:** Don't collect what you don't need.
2. **Self-Host:** Avoid 3rd-party tracking where possible.
3. **Clean Up:** Use `dependent: :destroy` to ensure user deletion is final.
4. **Be Honest:** Write a plain-English privacy policy.

Stay boring, stay secure, and keep building. You can be compliant and ship fast at the same time.

***

*How do you handle privacy policies in your projects? Are you using a generator like iubenda? Let me know in the comments! 👇*