# Letterbox

A static temporary inbox inspired by Tempail, with reusable saved addresses. Uses the public [mail.tm API](https://docs.mail.tm/); this is not affiliated with Tempail or mail.tm.

## Publish with GitHub Pages

1. Create a new GitHub repository and upload `index.html`, `style.css`, `app.js`, and this README to the repository root.
2. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select your main branch and `/ (root)`, then save. GitHub will provide your site URL after deployment.

You can also run locally with `python3 -m http.server 8000` and visit `http://localhost:8000`.

## How it works and limitations

- Mailboxes are created and hosted by mail.tm, not GitHub Pages. It is a third-party service and can change domains, availability, rate limits, retention, and account policies without notice. Reuse is subject to the provider retaining the mailbox; no permanent availability is guaranteed.
- Your current and saved mailbox credentials are stored unencrypted in browser localStorage. Anyone with access to that browser profile can read them. They are not synced to other browsers or devices; clearing site data loses access. Do not use for sensitive or important mail.
- This receives email only. Message bodies are displayed as plain text to reduce the risk of executing untrusted email content. HTML-only messages may not display their content.
- A working internet connection and browser access to the mail.tm API are required. GitHub Pages only hosts the frontend.
