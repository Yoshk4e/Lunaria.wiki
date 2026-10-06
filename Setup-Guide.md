# Lunaria Setup Guide

> The client side is **Windows only** but can be used on linux through dwproton.

---

## What you need

| | |
|---|---|
| **Server** | [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) (10.0.400 or newer) and Git |
| **Client** | [SVCB1 on archive.org](https://archive.org/details/SVCB1) |
| **Patch** | [Seele](https://github.com/Yoshk4e/Seele) and [VersionShim](https://github.com/Xpl0itR/VersionShim/releases) (latest release) |
| **To build Seele** | Rust **nightly** and the MSVC build tools (Visual Studio Build Tools, "Desktop development with C++"). Skip this if you already have a `seele.dll`. |

---

## 1. Run the server

```powershell
git clone https://github.com/Yoshk4e/Lunaria
cd Lunaria
dotnet build -c Release
```

Start the three processes **in this order**, each in its own terminal:

```powershell
dotnet run -c Release --project Source/Lunaria.QueryGateway
dotnet run -c Release --project Source/Lunaria.SdkServer
dotnet run -c Release --project Source/Lunaria.GameServer
```

| Process | Default port | What it does |
|---|---|---|
| QueryGateway | `10020` | Game servers register here and get allocated |
| SdkServer | `10010` | Signup, login, queue, hot-update manifests |
| GameServer | `30000` (+ `30002`) | The actual game connection |

- **Don't change the SdkServer port** if you use the stock Seele build. It is hard-coded to `127.0.0.1:10010`.
- No database setup is needed. Without Postgres, the SdkServer falls back to SQLite on its own.
- Leave all three running while you play.

---

## 2. Create your account

You can do this **inside the game** (see step 5):

1. On the login screen, press the **Register** button.
2. Enter an **email** and a **password of at least 8 characters**.
3. Go back and sign in with them.

Prefer a browser? The same signup page is also available at `http://127.0.0.1:10010/signup` while the servers are running.

---

## 3. Get the client

Download **SVCB1** from [archive.org](https://archive.org/details/SVCB1) and extract it somewhere.

> Use this exact client build. Seele patches fixed memory offsets, so a different build won't work.

### Move the paks (required)

Move (or duplicate) the pak files from the SDK game data folder into the game's content folder:

```
Silver Palace\SDKGamedata\Paks   ->   Silver Palace\SilverPalace\Content\Paks
```

Don't skip this step.

---

## 4. Patch the client (Seele + VersionShim)

VersionShim pretends to be `version.dll` (or `winhttp.dll`). Windows loads it automatically when the game starts, and it then loads Seele.

### 4.1 Get `seele.dll`

```powershell
git clone https://github.com/Yoshk4e/Seele
cd Seele
cargo +nightly build --release
```

The result is `target\release\seele.dll`.

### 4.2 Install VersionShim

1. Download `VersionShim.dll` from the [latest release](https://github.com/Xpl0itR/VersionShim/releases).
2. **Rename it to `version.dll`.**
3. Put it **in the same folder as `SilverPalaceClient-Win64-Shipping.exe`**. That's the game's real executable, found in `...\SilverPalace\Binaries\Win64\`.

### 4.3 Tell it to load Seele

Create a file called `libraries.txt` next to `version.dll`. It **must be UTF-8**. Put the path to `seele.dll` on its own line (a full path is safest):

```
C:\Path\To\seele.dll
```

Optional notes:
- Lines starting with `#` are ignored.
- To only load into the game and not other programs, add the executable's name (or its full path) on a line starting with `*` **before** the library paths:

```
*SilverPalaceClient-Win64-Shipping.exe
C:\Path\To\seele.dll
```

You should end up with something like this:

```
...\SilverPalace\Binaries\Win64
├── SilverPalaceClient-Win64-Shipping.exe
├── version.dll        <- renamed VersionShim.dll
└── libraries.txt      <- contains the path to seele.dll
```

---

## 5. Launch and log in

1. Make sure QueryGateway, SdkServer and GameServer are running.
2. Start the game from the launcher as usual.
3. A **console window** opens alongside it. Look for lines like:
   ```
   SDK base: https://account-master-tp.happyelements.cn/ -> http://127.0.0.1:10010/
   FCurlHttpRequest::SetURL: ...
   [seele] session persisted (2 hooks)
   ```
4. Press **Register** to create an account (step 2), then sign in. Enjoy the story!

Seele also writes everything the game logs to `ue_log.txt` in the working directory. Include it when reporting a bug.

---

## Troubleshooting

- **No console window opens.** VersionShim isn't loading. Check that `version.dll` is next to `SilverPalaceClient-Win64-Shipping.exe` (not next to the launcher), that `libraries.txt` is UTF-8 and the path is correct, and try renaming to `winhttp.dll`.
- **`sdk base @ 0x... does not match ..., skipped` in the console.** You're on a different client build than the one Seele was written for. Use the SVCB1 download above.
- **`attach failed @ 0x...` in the console.** either a wrong client build or your device is slow, in that case kill the game process and try again.
- **The game can't log in or hangs.** Make sure all three servers are running and were started in order. The Register button also needs the SdkServer, so if it shows a blank page, check that it's running. You can test it by opening `http://127.0.0.1:10010/signup` in a browser.
- **A server won't start (port in use).** Another program is using `10010`, `10020` or `30000`. Close it, or change the port (see below). Changing `10010` also means rebuilding Seele.
- **Antivirus flags `version.dll` or `seele.dll`.** Proxy DLLs and hooks like these often trigger false positives. Add an exclusion for the game folder if you trust the files.

---

## Advanced: hosting for other people

Seele points the game at `127.0.0.1:10010`. To host publicly, change these and rebuild Seele:

- `HOST` and `PORT` in `src/patches/sdk_url.rs`
- `CUSTOM_URL_PREFIX` in `src/patches/http.rs`

Server options can be set in each project's `appsettings.json` or with environment variables, for example:

```bash
LUNARIA_GameServer__Port=30000
LUNARIA_GameServer__ServerIp=<your public IP>
```

---

## Need help?

Report bugs in the Discord channel or open an issue on [GitHub](https://github.com/Yoshk4e/Lunaria/issues).
