# Maintenance Planner

[Open the planner](https://cryptus-labs.github.io/maintenance-planner/) · [Download the offline file](https://github.com/Cryptus-Labs/maintenance-planner/releases/latest/download/maintenance-planner.html) · [Release notes](https://github.com/Cryptus-Labs/maintenance-planner/releases/latest)

A two-hour maintenance window can mean just 15 minutes of downtime. Maintenance Planner helps IT teams tell people exactly when a service will be unavailable, what to do beforehand, and where to get help.

Enter the schedule once. Copy a staff email, a short chat message, or an internal IT plan from the same window.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/midnight-arcade.jpg">
  <img alt="VPN maintenance example showing a two-hour window, a 15-minute interruption, and a 9:25 PM disconnect deadline" src="docs/disco-diner.jpg" width="100%">
</picture>

## Try it in a minute

1. **Set the schedule.** Choose a service or enter your own. Pick a date, time zone, start time, and end time.
2. **Mark the downtime.** Drag the striped section of the timeline or set the interruption times directly. Turn off **Service interruption** if users can keep working.
3. **Choose instructions.** Pick common steps such as saving work, signing out, or pausing transfers. Set a deadline or write your own instructions.
4. **Check the contacts.** Replace or remove the sample support address and status link under **Support & resources**.
5. **Copy the result.** Choose **Email** or **Chat**, review the preview, and select **Copy message**. Paste the plain text into your usual communication tool.

The sample VPN outage starts at 9:30 PM. The instruction gives people five minutes to disconnect, so the message says 9:25 PM. Move the outage to 9:45 PM and the deadline moves to 9:40 PM.

Use **Edit wording** to tailor the message. The notice menu covers scheduled maintenance, reminders, extensions, completion, and cancellation.

## Plan the work with your team

Switch to **IT plan** to add a lead, change ID, verification steps, and rollback instructions. These fields stay out of the staff announcement. Compare the window in a second time zone and UTC, then use **Copy plan** for the change ticket.

<details>
<summary>See the internal IT plan in Midnight Arcade</summary>

![Internal plan showing a team lead, change ID, local and UTC times, verification steps, and rollback instructions](docs/it-plan.jpg)

</details>

## Use it offline

Download [`maintenance-planner.html`](https://github.com/Cryptus-Labs/maintenance-planner/releases/latest/download/maintenance-planner.html) and open it in a current browser with JavaScript enabled. You can also open `index.html` directly from a local copy of this repository. Both files contain the complete planner, including its artwork and font. No installation, build step, account, or server is required.

The theme switch in the header changes between [Disco Diner](docs/disco-diner.jpg) and [Midnight Arcade](docs/midnight-arcade.jpg). The planner follows your system appearance until you pick a theme.

## Drafts and privacy

- The planner generates text in your browser. You choose where to paste and send it. It does not send messages, create tickets, or schedule events.
- **Copy your work before reloading or closing the page.** The planner stores only the theme preference when browser storage is available. Drafts stay in memory.
- The hosted page loads from GitHub Pages. The planner has no analytics or form submissions. Links you open and content you copy go to the destinations you choose.
- Check dates, time zones, instructions, and contact details before sending. If a clock change makes the window ambiguous, use UTC or adjust the times.

## Free use and sharing

Anyone can use Maintenance Planner for free, including businesses. **No credit is required in the emails, chat messages, or IT plans you create.**

You can modify the planner and share it for free. Keep the [license](LICENSE) with every copy, keep Cryptus Labs credit visible in the interface, and share under the same terms. You may not sell the planner or charge for access to it.

Select **License** in the footer to read the terms offline. The embedded [Inter](https://github.com/rsms/inter) font has its own SIL Open Font License in `index.html`.

## Feedback

[Open an issue](https://github.com/Cryptus-Labs/maintenance-planner/issues/new) with the steps to reproduce the problem, your browser, and what you expected. Use fictional service names and sample data. Issues are public.

---

A [Cryptus Labs](https://github.com/Cryptus-Labs) project from Cryptus Consulting, LLC.
