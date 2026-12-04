# RSVP Helper for Outlook

Email meeting attendees by their RSVP status in one click. No more copying names one at a time.

Pick any combination of **Accepted**, **Tentative**, **No response** and **Declined** (or **Select all**), and RSVP Helper opens a draft addressed to exactly those people.

**Website:** https://013msi.github.io/outlook-rsvp-helper/

---

## Features

- Filter attendees by response, with a live count for each group
- Prefilled RSVP-reminder subject and message, which you can edit before sending
- **Create email** opens a ready-to-send draft.
- **Copy list** for agendas and docs: emails, full names, or names + emails, optionally grouped under Accepted / Tentative / No response / Declined headings
- Skips you (the organizer) and meeting rooms automatically
- Works in **new Outlook for Windows** and **Outlook on the web**
- Nothing is ever sent automatically. You always review the draft first.

## Install

1. Download [`manifest.xml`](https://013msi.github.io/outlook-rsvp-helper/manifest.xml).
2. Go to **[aka.ms/olksideload](https://aka.ms/olksideload)** in your browser, signed in with your work or school account.
3. Click **My add-ins → Custom Addins → Add a custom add-in → Add from file**, then choose `manifest.xml`.
4. Restart Outlook.

## Use

1. Open a meeting **you organized** from your calendar (open it fully, not just the preview).
2. Click **Apps → RSVP Helper**. In some versions it's under **⋯**.
3. Tick the groups you want to email, edit the message if you like, and click **Create email**.

## Known limitations

- **Organizer only.** Outlook only tracks responses on the organizer's copy of a meeting. On meetings you didn't create, everyone shows as "No response".
- **Create email may fall back to copying.** In some views Outlook doesn't let add-ins open a new email. When that happens, the addresses are copied so you can paste them into a new message.
- Requires a Microsoft 365 work or school account. Personal Outlook.com accounts don't support custom add-ins.

## Privacy

RSVP Helper runs entirely inside your Outlook. It reads the attendee list of the meeting you have open, and that's all it reads. No data is sent to this website or anywhere else, and there's no tracking or analytics. The full source is [`taskpane.html`](taskpane.html).

## License

[MIT](LICENSE). Free to use, modify and share.
