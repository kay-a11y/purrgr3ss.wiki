## Quick-start (30 sec)

| Goal                 | One-liner                        |
| -------------------- | -------------------------------- |
| Start a span         | `plog start "Read CS50"`         |
| Stop current span    | `plog stop`                      |
| How long have I logged today? | `plog day`                       |
| Whole-month logged time  | `plog month --year 2025 --month 7`             |
| Pretty heat-map PNG  | `plog heatmap --year 2025 --month 7 --theme viridis` |

## Command map

```yaml
Usage: plog [OPTIONS] COMMAND [ARGS]...

  Life-log commands

Options:
  --tz TZ        IANA timezone (e.g. Europe/Paris). Overrides PLOG_TZ env.
  -v, --verbose  -v = INFO, -vv = DEBUG
  --help         Show this message and exit.

Commands:
  day      Show total minutes logged for a given day (default: today).
  heatmap  Generate an hour-by-day heat-map PNG.
  month    Sum total minutes for an entire month.
  sleep    Record sleep time (HH:MM, use '+1' suffix if after midnight).
  start    Begin a study/work span.
  status   Show current status: open draft (if any) and today's total...
  stop     End current span.
  tidy     Retro-tidy and normalize an entire month's log file in place.
  wake     Record wake-up time (HH:MM, optional +1 for after midnight).
```

Each sub-command ships its own exhaustive help, just append `--help`:

```bash
plog heatmap --help
```

## (Optional but Recommend) Customize Your Config

Open template [config.yaml](purrgress/plog/config.yaml), feel free to tweak and customize your configuration.

## (Optional) Set Timezone

`plog` would automatically read the system timezone for all logs in [yaml file](purrgr3ss/data/2025/06.yaml). But you can customize your timezone:

Option 1:

**Sets the `PLOG_TZ` environment variable for the current shell session**.

```bash
export PLOG_TZ=Europe/London
```

* Any program you run from this terminal will see that variable until you close the terminal window or unset it.

Option 1:

**If you want it to be permanent:**

Add it to your shell config file:

* For **zsh**: `~/.zshrc`
* For **bash**: `~/.bashrc` or `~/.bash_profile`

Example:

```bash
# Open your zshrc with nano/vim/whatever:
nano ~/.zshrc

# Add this line at the end:
export PLOG_TZ=Europe/London

# Save and close, then reload config:
source ~/.zshrc
```

> Set once and stick with the time zone for best practice.

## Start Logging (hands‑on demo)

Here's an example workflow:

1. Start a work session

    ```bash
    plog start "write wiki for plog"
    ```

    `plog` stamps the current clock time (e.g. **14:10**) as the start.

    Interactive picker pops up:

    ```txt
    ? Select tag(s)  (space = toggle, enter = accept) done (2 selections)
    ? Select mood(s) (space = toggle, enter = accept) [focus]
    ⏳  Started write wiki for plog at 14:10
    ```

2. Check your pulse

    Show open draft span (if you forgot to stop) plus today's tall:

    ```bash
    plog status
    ```

    Output:

    ```txt
    OPEN write wiki for plog since 15:02
    Today so far: 0h52m
    ```

3. Wrap up

    Stop the session now (15:02):

    ```bash
    plog stop
    ```

    Output:

    ```txt
    ✔ Stopped write wiki for plog 14:10-15:02
    ```

4. (optional) Peek at the YAML

    Logs live under `purrgress/data/YYYY/`, you will see the session logged:

    ```yaml
    '2025-07-28':
    sessions:
    - task: write wiki for plog
      tags:
      - write.docs
      - proj.plog
      moods:
      - focus
      spans:
      - 14:10-15:02
    ```

    Feel free the edit the `spans` time.

5. Heatmap

    Create a heatmap for **July 2025** *work time* with **viridis theme** in **dark mode**:

    ```bash
    plog heatmap --year 2025 --month 7 --theme viridis --dark
    ```

    Output:

    ```txt
    🖼  Heat-map saved to purrgress/purrgress/visuals/2025/07_heatmap_viridis_dark.png
    ```

6. Log Wake and Sleep time

    Wake:

    ```bash
    plog wake 08:00
    ```

    ```txt
    🌅  Wake set to 08:00
    ```

    Output:

    Sleep:

    ```bash
    plog sleep 23:00
    ```

    Output:

    ```txt
    🌙  Sleep set to 23:00
    ```

## Troubleshooting

### Why does one hour show 90 min

The color‑bar tops out at 90 min / 120 min or anything else over normal 60 min.

<p align="center">
  <img src="https://github.com/kay-a11y/purrgr3ss/blob/main/assets/img/wrong_colorbar.png"
       alt="wrong color-bar"
       height="500"/>
</p>

This is caused of *for at least one hour block, the same minutes were counted twice*. That happens when two (or more) recorded spans for the same day / time **overlap**.

Example:

```yaml
...
spans:
  - 15:52-17:46
  - 17:13-17:22      # ← inside the first one
```

A couple of overlaps later and one hour can reach 120.

**Fix:**

If you are hand‑editing, make sure spans on the same day don't intersect (especially the day you worked overnight). Clean up the overlaps and the color bar will settle back to a tidy 60‑minute cap.

If log with pure CLI, it normally blocks overlaps. Please open an issue (or flex with a PR) if you catch a case it misses.
