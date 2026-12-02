OpenMTG supports multiple user accounts on a single server, making it practical to share one instance with friends or a playgroup. This page covers how to think about that setup, how to get everyone onboarded, and what hardware to expect.

## How It Works

OpenMTG uses an admin-managed account model:

- **One admin account** is created on first launch. This person manages the server.
- **All other accounts** are created by the admin. Users cannot self-register.
- **Each user's data is fully isolated.** Collections, decks, and wishlists belong to the individual account and are not visible to other users.

**Trading** between accounts on the same instance is supported. Users can propose trades, add cards from their own collection to the offer, and confirm. When both sides confirm, cards transfer automatically. See the [Trading](Trading) page for the full workflow. Trades can be enabled or disabled by an admin from **Admin** > **Settings** > **Feature Toggles**.

## Getting Everyone Set Up

### Step 1: Deploy the instance

Follow the standard [Installation](Installation) guide. The admin should be the person who owns or manages the server as they'll need access to the `.env` file and the Docker host.

### Step 2: Create the admin account

On first launch, OpenMTG prompts for an admin username and password. Complete this before sharing the URL with anyone else.

### Step 3: Create accounts for each user

1. Log in as admin
2. Go to **Admin** > **User Management**
3. Click **Create User** and fill in the username and a password
4. Share the URL and credentials with each user

Note: users cannot currently change their own passwords. If someone wants a different password, an admin sets a new one from Admin > User Management using Reset Password. This means the admin chooses, and therefore knows, every account's password. Treat these as shared-trust credentials and never reuse a password from another service on this instance.

### Step 4: Set each user's preferred currency (optional)

Admins can assign a preferred currency per user from the **User Management** table. This takes effect immediately.

## Data Isolation

Each user account is completely separate:

| Data | Shared? |
|---|---|
| Card cache (names, images, Scryfall data) | Yes: shared server-wide to reduce API calls |
| Prices (Scryfall-sourced) | Yes: shared and refreshed once per cycle |
| Collection entries | No: per-user |
| Decks | No: per-user |
| Wishlist | No: per-user |
| Locations | No: per-user |
| Settings (currency, etc.) | No: per-user |
| Card photos | No: per-user; trade partners can view each other's photos within a trade |
| Trade history | No: per-user; each trade is visible to both participants only |

The shared card cache is a performance optimization. Individual card data (quantity, condition, foil, etc.) is always per-user.

## Hardware

OpenMTG is lightweight. For a small playgroup, even modest hardware is sufficient.

| Users | Recommended RAM | Notes |
|---|---|---|
| 1–3 | 1 GB | Comfortable on a Raspberry Pi 4 or low-end VPS |
| 4–8 | 2 GB | PostgreSQL and background price refresh have room to breathe |
| 9–15 | 4 GB | Recommended for larger groups, especially if price refresh and active browsing overlap |

**Storage:** Minimal. The PostgreSQL database grows slowly. A collection of 10,000 cards across all users should remain well under 100 MB. Card photos are stored separately and will grow with usage. Plan accordingly if your group uploads photos frequently. Docker images and OS overhead are the main consumers; plan for 4-8 GB total on the host excluding photos.

**CPU:** One or two cores is fine for typical workloads. The price refresh scheduler is the most CPU-intensive background task, but it rate-limits itself to Scryfall's API cap.

**Network:** OpenMTG only needs outbound internet access to reach `api.scryfall.com` and `api.frankfurter.app` (for exchange rates). Inbound access is whatever you expose (LAN-only, Tailscale, or public with a reverse proxy).

## Networking Recommendations

For a private playgroup, running on a local network or VPN is simpler and safer than exposing the instance to the public internet.

**Tailscale** is a popular option, install it on the host and each user's device, and the instance is reachable by IP without opening firewall ports.

If you do expose it publicly, put it behind a reverse proxy (nginx, Caddy, Traefik) with HTTPS. OpenMTG does not handle TLS itself.
