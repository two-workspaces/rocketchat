# Deploy and Host Rocket.Chat on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/rocketchat-workspace?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=rocketchat-workspace)

[Rocket.Chat](https://rocket.chat/) is the open-source team chat platform and self-hosted Slack alternative: public and private channels, direct messages, threads, file sharing, audio and video calls, an omnichannel inbox for customer conversations, and integrations through webhooks, bots and a REST API. This template runs Rocket.Chat 8.9.4 (LTS) on the official image with MongoDB 8.0 as a replica set that sets itself up, and creates your admin account on first boot, so there is no setup wizard to race through.

## About Hosting Rocket.Chat

The stack is two services: Rocket.Chat and MongoDB.

- **Upstream's own image, pinned.** Rocket.Chat runs from the official `rocketchat/rocket.chat:8.9.4` image, unmodified. MongoDB 8.0 is the version Rocket.Chat 8.9 is built and tested against.
- **A replica set that sets itself up.** Rocket.Chat needs MongoDB running as a replica set for its real-time change streams. Here MongoDB initiates a single-node replica set on first boot, creates the root user, and comes back as primary after every restart and redeploy. No `rs.initiate()` by hand, no keyfile to manage.
- **Admin ready, wizard skipped.** The first boot creates the admin account from the `ADMIN_*` variables with a generated password, and marks the setup wizard as done. Nobody else can claim the workspace.
- **Files stored in MongoDB.** Uploads go to GridFS in the same database, so one volume holds all your data.
- **Private database.** MongoDB has auth on, a generated password, and is only reachable on Railway's private network.

## Common Use Cases

- Team chat for a company, community or open-source project that wants to own its messages
- A Slack or Microsoft Teams replacement without per-seat pricing
- Customer support through the omnichannel inbox (live chat widget, email, WhatsApp and other channels)
- Alerts and ChatOps from CI, monitoring and n8n or other automation tools via incoming webhooks

## Dependencies for Rocket.Chat Hosting

- MongoDB 8.0 as a single-node replica set (included, private network only)

### Deployment Dependencies

- [Rocket.Chat documentation](https://docs.rocket.chat/)
- [Rocket.Chat environment variables](https://docs.rocket.chat/docs/deployment-environment-variables)
- [Template source on GitHub](https://github.com/two-workspaces/rocketchat)

### Implementation Details

**Sign in** at the Rocket.Chat service's Railway domain as `admin` with the `ADMIN_PASS` value from the Rocket.Chat service's Variables tab. The first boot creates the database, so give it a couple of minutes. Change the password afterwards in My Account; the `ADMIN_*` variables are only read while no admin exists.

**Inviting people.** Registration is closed on new deploys: add accounts under Administration → Workspace → Users. To let people sign up themselves, set Settings → Accounts → Registration → Registration Form to Public, or to Secret URL for a private sign-up link; your choice survives redeploys. Deploys made before 2026-12-30 started with registration open, so anyone who has the URL can create an account until you set it to Disabled. Railway only allows outbound SMTP on the Pro plan; to send invitation and password-reset email, configure SMTP under Settings → Email → SMTP.

**Mobile apps and push notifications.** The official mobile and desktop apps connect to your Railway URL. Push notifications go through Rocket.Chat Cloud, so register the workspace under Administration → Workspace → Registration (or paste a token into `REG_TOKEN`). The free Starter plan covers small teams.

**Memory.** About 1 GB at idle: roughly 850 MB for Rocket.Chat and 150 MB for MongoDB. Deploy on Hobby or above: Rocket.Chat needs at least 1.5 GB to itself, and does not start with a 1 GB limit.

**Backups.** Everything, uploads included, lives in MongoDB: enable Railway's volume backups on the MongoDB volume.

**Connecting to MongoDB yourself.** The replica set member is registered as `127.0.0.1:27017`, so tools outside the MongoDB container must connect with `directConnection=true`, as `MONGO_URL` does. Keep it that way if you edit the URL.

**Custom domain.** Add it in the Rocket.Chat service's Settings → Networking, then set `ROOT_URL` to `https://your.domain` and redeploy. Rocket.Chat uses it for links, OAuth callbacks and the mobile apps.

**Upgrades.** Change the image tag on the Rocket.Chat service to a newer release; database migrations run on boot. Check Rocket.Chat's release notes for the MongoDB versions each release supports before jumping major versions.

**WebDAV stays off.** On 8.9, the WebDAV integration lets any signed-in user make the server open internal addresses and read the answer ([GHSA-jj8v-v35f-4qmf](https://github.com/RocketChat/Rocket.Chat/security/advisories/GHSA-jj8v-v35f-4qmf)). Rocket.Chat ships with it off, and this template also locks it with `OVERWRITE_SETTING_Webdav_Integration_Enabled` = `false` and `SETTINGS_BLOCKED` = `Webdav_Integration_Enabled`. If your deploy does not have these two variables, check that Settings → Webdav Integration is off, or add both to the Rocket.Chat service and redeploy. After a redeploy, admins may see "Unique ID change detected": choose "Configuration update".

**Rocket.Chat 9.** This template stays on 8.9, the long-term support release, which gets security fixes until October 31, 2027. Before you move to 9.x yourself, know that [LDAP, SAML and custom OAuth sign-in then need a Starter or paid plan](https://docs.rocket.chat/docs/prepare-for-authentication-changes-in-9-0-0), WebDAV and several social logins are removed, and there is no way back: 8.9 does not start on a database that 9.x has opened. Back up the MongoDB volume first.

**Upgrade to 8.9.4 now (critical security release).** Anyone on the internet can take over accounts, including the admin's, on 8.9.3 and older, without signing in ([GHSA-c4hh-x6mf-88r9](https://github.com/RocketChat/Rocket.Chat/security/advisories/GHSA-c4hh-x6mf-88r9)). Rocket.Chat has seen it used in real attacks, and there is no workaround. An update of this template does not change the Rocket.Chat image on a deploy you already have, so do it by hand: open the Rocket.Chat service, go to Settings → Source, set the image to `rocketchat/rocket.chat:8.9.4` and deploy. Your messages and files stay. Afterwards, check the list of admins and recent password changes, reset the passwords and two-factor codes of admin accounts, and sign out their other sessions.

**If your deploy is older than 2026-12-17**, first add the variable `HTTP_FORWARDED_COUNT` = `2` to the Rocket.Chat service, then change the image. Without it, 8.9.2 and later reject web sign-ins and saved sessions behind Railway's proxy ("Rejected malformed login failure payload" in the logs, the browser hangs on the loading screen; [#44175](https://github.com/RocketChat/Rocket.Chat/issues/44175)). The value must equal the number of addresses in `X-Forwarded-For`, which on Railway is two (your visitor and Railway's edge); if you put another proxy such as Cloudflare in front, add one for it.

## Why Deploy Rocket.Chat on Railway?

Railway is a singular platform to deploy your infrastructure stack. Railway will host your infrastructure so you don't have to deal with configuration, while allowing you to vertically and horizontally scale it.

By deploying Rocket.Chat on Railway, you are one step closer to supporting a complete full-stack application with minimal burden. Host your servers, databases, AI agents, and more on Railway.
