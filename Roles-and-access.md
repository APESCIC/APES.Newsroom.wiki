# Roles and access

The Newsroom has three roles: Public, Staff and Admin. The old super admin role was merged into admin in v1.28.0 and is not a live role.

| Role | Who | What they can do |
|---|---|---|
| **Public** | Anyone with an account | Read public and member articles (and paid articles with a paid membership), manage their newsletters, profile and security |
| **Staff** | APES staff, volunteers and students given access | Write and schedule posts and pages, send newsletters, moderate comments, view contacts and metrics |
| **Admin** | APES administrators | Everything staff can do, plus users and roles, security actions, integration keys, email sending, webhooks, site settings, and the read-only permission matrix |

## How staff and admins sign in
Staff and admins sign in with their APES Cloudron account. Their role comes from Cloudron groups:
- `newsroom.staff` → Staff
- `newsroom.admin` → Admin

## Extra protection for sensitive actions
Admins must re-confirm their sign-in (within the last 5 minutes) before changing integration keys, mail sending settings, Mailgun webhooks or security emails. Admins can act on other admins' accounts only after re-confirming sign-in, never on their own account, and never on the last admin. Every action is recorded in the audit log.
