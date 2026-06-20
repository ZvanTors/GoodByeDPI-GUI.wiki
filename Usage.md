# How to Use

## Interface Overview
The window contains three areas:

- **Settings**  
  - **Mode**: Choose a circumvention method:
    - `-6 (Recommended)` — reverse fragmentation + fake SEQ numbers. Works for most ISPs.
    - `-5 (General)` — gentler fragmentation preset.
    - `Custom` — enter your own GoodbyeDPI arguments.
  - **Run on Windows startup** — enable automatic launch.

- **Controls**  
  - **▶ Start** — activates GoodbyeDPI.
  - **⏹ Stop** — deactivates the tool.
  - **Status** — shows whether the circumvention is active.

- **Output**  
  Displays the live log from GoodbyeDPI so you can see what is happening.

## Daily Use
1. Select `-6` mode.
2. Click **Start**.
3. When you are done, click **Stop**.
If you want it always on, enable the auto‑start checkbox and close the window.

## Custom Arguments
If `-6` and `-5` do not work, select **Custom** and enter your own parameters.  
Example:

-f 2 -e 40 --native-frag --reverse-frag --max-payload

Refer to the [official GoodbyeDPI documentation](https://github.com/ValdikSS/GoodbyeDPI#command-line-options) for all available flags.

