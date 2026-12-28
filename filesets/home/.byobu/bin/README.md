
# Filenames

Byobu custom binaries are named as "N_NAME",
where "N" is how often the script should run (in seconds)
and "NAME" is a descriptive name for the user's own sake.

Note only files marked as executable will run for status info.


## Scheduling

Importantly, script output is ordered on the status bar via an ALPHA sorting,
so if you want a script that runs less often (say, every 60s) to show before
a script that runs more often (say, every 30s), you can name the first "0060"
and the second "030"; this puts the 60s script before the 30s script without
unnecessarily running the operation more often than it needs to.

To verify the order in which custom binaries will run, try:
```bash
/bin/ls -1 --sort='name' [0-9]*
```


# Formatting

From the "[status](../status)" file:
------------------------------------

Formatting is available via "#\[...]" tags.

To set foreground color, use attribute "fg=..."; background
color is set via "bg=...". Multiple attributes within a single
formatting tag are given as a comma-separated list.

- Available colors are:
  - black           - red            - green
  - yellow          - blue           - magenta
  - cyan            - white          - black
  - brightblack     - brightred      - lightgreen
  - brightyellow    - brightblue     - brightmagenta
  - lightcyan       - brightwhite    - (24-bit hex, as "#abcdef")

- Available non-color attributes are:
  - dim         - underscore    - bold      - reverse
  - standout    - blink         - hidden    - italics
  - default

Formatting is cleared via a "#\[default]", and this should be
issued before the status line (or custom status script) is closed.
