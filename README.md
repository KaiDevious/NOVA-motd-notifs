# NOVA MOTD & Notification Broadcaster

A lightweight, GitHub-backed announcement feed for the NOVA website and NOVA-OS app. It follows the same simple file-based model as the kOS broadcaster: the website reads `message.txt` for its Message of the Day and watches `notify.txt` for new notifications.

## Files

- `message.txt` — the current NOVA Message of the Day. Replace its contents to update the banner.
- `notify.txt` — the latest notification. Replace its contents to publish a new notification. The NOVA client should only display it when its content changes.

## Publish an announcement

1. Open `message.txt` or `notify.txt` in this repository.
2. Choose **Edit** (pencil icon).
3. Replace the text and commit the change to `main`.
4. NOVA clients poll the raw files and pick up the update automatically.

For a notification, use plain text. Keep it concise. To clear the active notification, empty `notify.txt` and commit.

## Public feed URLs

- MOTD: `https://raw.githubusercontent.com/KaiDevious/NOVA-motd-notifs/refs/heads/main/message.txt`
- Notifications: `https://raw.githubusercontent.com/KaiDevious/NOVA-motd-notifs/refs/heads/main/notify.txt`

These files are public. Do not put private information, credentials, or secrets in them. Anyone with repository write access can publish messages.

## NOVA integration

The NOVA website and app should fetch these two URLs with cache-busting or conditional requests, display the MOTD when non-empty, and show a notification only when `notify.txt` changes. This broadcaster does not require a separate database or expose an admin token.
