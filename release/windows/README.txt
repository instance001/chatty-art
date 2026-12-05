Chatty Art - Windows portable release

Double-click:

  Run Chatty Art.bat

Included:

  chatty-art.exe
  runtime/ (the bundled llama.cpp CPU/Vulkan support files)

Writable folders are created beside the launcher on first run. Your models,
inputs, outputs, generated queue state, bridge telemetry, and cloud settings
are deliberately not included in this package.

Put compatible generation models into models/. Some Realism and speech lanes
also need their own separately installed runtimes; the dashboard reports what
is available rather than downloading or modifying them automatically.

For voice cloning, Chatty Art normalizes the selected audio reference with
FFmpeg before it is passed to OuteTTS. A short, clear clip (20 seconds or
less) is recommended; WAV, M4A/AAC, and MP3 work when FFmpeg can read them.
