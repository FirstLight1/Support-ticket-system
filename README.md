# Support Ticket System

Submit a problem, attach a screenshot and follow the response. Administrators can sort the queue by severity, assign a ticket to a colleague and record a resolution.

[Run the demo](#run-the-demo) · [User view](docs/images/tickets.png) · [Deployment guide](deployment.md) · [CI](.github/workflows/ci.yml)

![Administrator queue with active tickets grouped for triage](docs/images/admin.png)

## Run the demo

Install the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). Run the following in a fresh checkout. The final three commands run from the project directory so SQLite uses the expected file.

```sh
git clone https://github.com/FirstLight1/Support-ticket-system.git
cd Support-ticket-system/SupportTicketSystem
dotnet build
dotnet run --launch-profile http -- --seed
dotnet run --launch-profile http
```

Open [localhost:5034](http://localhost:5034). Seeding applies migrations and inserts **10 users and 27 tickets**. Run it once on a disposable development database. For an empty database use `dotnet run -- --migrate` instead of seeding. Subsequent starts only need `dotnet run --launch-profile http`.

1. Choose a regular account from [the development fixtures](SupportTicketSystem/Utils/PopulateDb.cs). Open **Tickets**, create a question and note its subject.
2. Sign out and use a fixture admin account. Find the subject in **Admin**, assign it to an admin and mark it complete with a short note.
3. Return as the creator and find it under completed tickets. Check that the note is visible.

![Personal queue using the bundled development fixtures](docs/images/tickets.png)

## Permissions and workflow

| Action | Signed-in user | Administrator |
| --- | --- | --- |
| Create a ticket | Yes | Yes |
| View or delete | Own tickets | Any ticket |
| Open the edit form | Own active tickets | Any active ticket |
| Assign or complete | No | Any active ticket |
| Manage roles and active accounts | No | Yes |

```mermaid
stateDiagram-v2
    [*] --> Unassigned
    Unassigned --> Inprogress : Assign
    Inprogress --> Inprogress : Reassign
    Unassigned --> Completed : Resolve directly
    Inprogress --> Completed : Resolve
```

## Design

ASP.NET Core MVC renders Razor views. Cookie authentication identifies the caller. [TicketAccess](SupportTicketSystem/data/TicketAccess.cs) handles ownership checks and status changes through EF Core 10. The optional project name is stored as text. Attachments live in `wwwroot/Images` and the database stores a path.

```mermaid
erDiagram
    User ||--o{ Ticket : creates
    User |o--o{ Ticket : assigned
    User {
        guid Id PK
        string Email
        boolean IsAdmin
    }
    Ticket {
        int TicketId PK
        guid CreatedByUserId FK
        guid AssignedToUserId FK
        string Predmet
        string Status
        string CompletionNote
    }
```

## Docker

From the repository root, copy [.env.example](.env.example) to `.env` and set both bootstrap fields for the first admin. Use fresh credentials. Keep the populated file private.

```sh
docker compose build
docker compose up -d
docker compose logs app
```

The container migrates on startup. [Compose](docker-compose.yml) binds to [127.0.0.1:400](http://127.0.0.1:400) and keeps the database, keys, logs and images in named volumes. Use a single application instance. See [deployment.md](deployment.md) for the reverse proxy and backups. Stop with `docker compose down` to keep the volumes.

## Development

From `SupportTicketSystem/` run `dotnet build -c Release` and repeat the two-role walkthrough after changing access rules. For schema work install the matching .NET 10 EF CLI, then run `dotnet ef migrations add MigrationName` and `dotnet ef database update` on a development copy. The solution file is [WebApplication2.sln](WebApplication2.sln). See [domain terminology](CONTEXT.md) and [the backlog](TODO.md).

[MIT license](LICENSE)
