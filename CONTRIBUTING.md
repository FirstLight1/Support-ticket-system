# Contributing to Support Ticket System

Start with [the setup guide](README.md). For an issue, include the SDK version, route, user role and initial ticket status. Use the smallest reproducible example. Report sensitive problems privately using [the security guide](SECURITY.md).

## Before a pull request

Use a fresh development database. Verify the change as both a ticket owner and an admin. Include migration notes for data changes.

```sh
cd SupportTicketSystem
dotnet build -c Release
```

Keep the change focused, describe what you tested and note anything you could not verify. Update the relevant example or screenshot when behavior changes.
