# uSmart agents for Microsoft 365 Copilot

Search, describe and query uSmart datasets in plain language, inside Microsoft 365 Copilot Chat. Two agents, both
read-only:

- **uSmart**: you sign in with your own uSmart account and see exactly what you could see on usmart.ai.
- **uSmart Open Data**: no sign-in. Open, published datasets only, with each dataset's publisher and licence.

**Download** from [`releases/`](releases/), or the file of the same name attached to the GitHub Release:

| Agent | File | Current version |
| --- | --- | --- |
| uSmart | `usmart-copilot-agent-v<version>.zip` | **1.0.3** |
| uSmart Open Data | `usmart-open-data-copilot-agent-v<version>.zip` | **1.0.0** |

Do **not** use the "Source code (zip)" that GitHub adds to every release: that is a copy of this repository, not an
agent package, and the admin centre will reject it. See [CHANGELOG.md](CHANGELOG.md).

Published by uSmart (UrbanTide). Source and build tooling are internal; this repository carries the
installable packages and the guide below.

---

uSmart has two agents for Microsoft 365 Copilot Chat. Both let people in your organisation search, describe and
query uSmart datasets in plain language. Both are read-only: they cannot add, change or delete anything in uSmart.
Install either, or both.

| Agent | For | Sign-in | Sees |
| --- | --- | --- | --- |
| **uSmart** | People with uSmart accounts | Each person signs in with their own uSmart account | Exactly what that person could see on usmart.ai, including private and draft datasets |
| **uSmart Open Data** | Anyone in your organisation | None | Open, published datasets only, with each dataset's publisher and licence |

## What you need

- A Microsoft 365 tenant with Copilot Chat. A Microsoft 365 Copilot licence is **not** required.
- An administrator with the Global Administrator, AI Administrator or Teams Administrator role.
- For **uSmart**: uSmart accounts for the people who will use it. **uSmart Open Data** needs none.
- The package from the latest release: `usmart-copilot-agent-v<version>.zip` for **uSmart**, or
  `usmart-open-data-copilot-agent-v<version>.zip` for **uSmart Open Data**.

## Install (administrator, about five minutes)

1. Sign in to the Microsoft 365 admin centre: https://admin.microsoft.com
2. Go to **Agents** > **All agents**, then **Add agent** and upload the zip.
3. Open the new **uSmart** (or **uSmart Open Data**) row, **Users** tab. Set **Available to** (everyone, or
   specific groups) and, if you want it pre-installed, **Installed for**. Save.
4. Wait. Microsoft takes **a few hours** to make an uploaded agent's tools available. If someone tests it
   immediately and the agent says it has no tools, that is the delay, not a fault.

To install both agents, do this once for each zip. They are separate agents with separate settings.

Alternative route: Teams admin centre > **Teams apps** > **Manage apps** > **Actions** > **Upload new app**,
then set availability on the app's **Users and groups** tab. Custom apps must be allowed in
**Org-wide app settings**.

Nothing else is configured on your side. There are no client IDs, secrets or URLs to enter.

## Use (everyone)

1. Open https://m365.cloud.microsoft/chat (or Copilot in Teams).
2. Pick **uSmart** or **uSmart Open Data** from the Agents list. If it isn't listed, open **All agents** and
   look under **Built by your org**.
3. Ask, for example, "Which uSmart datasets can I see?" (uSmart) or "Which themes does uSmart's open data
   cover?" (uSmart Open Data).
4. **uSmart** only: the first time, a sign-in card appears. Sign in with your uSmart account. You won't be
   asked again until the session expires. **uSmart Open Data** never asks you to sign in.

Good prompts for **uSmart**: "Find datasets about air quality", "What columns does the planning applications
dataset have?", "Show me the five most recent records in the car park occupancy dataset."

Good prompts for **uSmart Open Data**: "Find open datasets about air quality", "Find an open dataset about car
parks and tell me its columns, publisher and licence", "Find open data on cycle counts in Scotland and show the
busiest sites."

## Updating

When uSmart publishes a new version, upload the new zip from the agent's details page (**Update in store**
in the Microsoft 365 admin centre, or **Upload file** in the Teams admin centre). Availability settings carry
over. Each agent has its own version and is updated on its own.

## If something doesn't work

| Symptom | Cause and fix |
| --- | --- |
| Agent replies but says it has no tools, or **uSmart** never asks you to sign in | The upload is still propagating. Try again in a few hours. |
| "This agent is blocked by your organisation's policy" | Microsoft 365 admin centre > Agents > Settings > Agent and plugin access: allow agents built by your organisation. |
| **uSmart**: sign-in card appears but sign-in fails | The person has no uSmart account, or signed in with the wrong one. |
| **uSmart**: agent can't see a dataset you expect | The signed-in uSmart user doesn't have access to it on usmart.ai. The agent never sees more than the user does. |
| **uSmart Open Data**: agent can't find a dataset you expect | It sees open, published datasets only. Private, draft and on-request datasets need the **uSmart** agent and a uSmart account. |
| Upload rejected: version not higher | You already have this or a newer version installed. |

## Privacy and support

- Data flows only between Microsoft 365 Copilot and uSmart's API, over HTTPS. **uSmart** acts on behalf of
  the signed-in user. **uSmart Open Data** sends no sign-in or credential, and reads open data only.
- Privacy policy: https://usmart.ai/privacy. Terms: https://usmart.ai/terms.
- Support: hello@usmart.ai
