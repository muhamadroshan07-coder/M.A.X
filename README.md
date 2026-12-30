# M.A.X. — My Always-on eXecutive

M.A.X. is being developed as a **native Mac desktop personal assistant**, not as a second website. This integration keeps the existing browser-era materials in the repository but makes the local Mac application the primary product direction.

## Native desktop package

The complete Monterey-oriented desktop source package is delivered separately with this work as **MAX_Mac_Desktop_App.zip** (personalised first-run profile) and **MAX_Mac_Desktop_Source.zip** (generic template profile; no private profile). Extract the archive and open its `desktop/` folder.

1. On your Mac, double-click `install_max_app.command`.
2. If Gatekeeper blocks this locally generated, unsigned app, Control-click the command file, choose **Open**, and confirm that you trust the downloaded source.
3. Launch **M.A.X.** from `~/Applications`, Launchpad or Spotlight.

The installer creates a lightweight `.app` bundle, a private local virtual environment and a user workspace. It does not require Homebrew, Apple Silicon or global Python packages. Installation details, provider setup, voice disclosure, privacy boundaries and known limitations are documented in [`desktop/README.md`](desktop/README.md). Validation and limitations are listed in [`desktop/BUILD_STATUS.md`](desktop/BUILD_STATUS.md).

## Desktop architecture

The downloadable native application uses Tkinter, Python's standard library and local SQLite for the app shell, conversations, memory, notes, tasks, reminders and routines. Its optional AI layer supports OpenAI-compatible streaming providers, bounded agents, selected approved tools, research and local productivity functions. App credentials and private user context stay outside source control.

## Existing repository material

The existing static browser workspace, Supabase Edge Function, browser companion and upstream reference trees remain in their original areas. They are not required to run the Mac desktop app. The integration deliberately did not merge the old desktop UI, biometric gate, large ML/DL stacks or unrelated product modules.

## Build status

The desktop source package passed 18 automated unit tests, Python compile checks, shell syntax checks, a 16-panel Tkinter smoke test and a simulated macOS installer smoke test in this environment. It has **not** yet been verified on the physical Intel Mac running Monterey. Real API credentials, microphone hardware, macOS speech and Gatekeeper/app launch still require on-device verification.

The personalised desktop archive includes a local profile based on previously supplied context. Keep it private. The generic source archive excludes that profile. No API secrets are included in either archive.
