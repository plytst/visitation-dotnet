# Visitation desk check (Windows .NET, C#)

A small Windows .NET project (C#) for this. Confirms approved visitors at a secure facility desk.

The desk captures a face and matches it to the pre-cleared visitor record before entry.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Build and run

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

Keep the engine files next to the built executable, or the service can't find them.

## See also

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Only tested on the hardware I had around, so your mileage may vary.
