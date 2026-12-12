# Ticket resale check (Windows .NET, C#)

A small Windows .NET project (C#) for this. Ties a resold ticket to the new holder at the door.

The reseller re-registers the ticket with a selfie, matched again at entry.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Getting started

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## A few caveats

Keep the engine files next to the built executable, or the service can't find them.

## Going further

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

Only tested on the hardware I had around, so your mileage may vary.
