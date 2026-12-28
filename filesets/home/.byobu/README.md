# Files

<style>
  dt {
    display: inline-block;
    padding: 0.1em 0.25em;
    min-width: 10em;

    border: 5px solid gray;
    border-radius: 5px;
  }

  .tmux   { border-color: darkslateblue; }
  .screen { border-color: maroon       ; }
</style>


## Key

- <dt class="tmux">TMUX-only File</dt>
  <dd>x</dd>

- <dt class="screen">Screen-only File</dt>
  <dd>x</dd>


## Entries

- <dt>
    <a name="bin">bin</a>
  </dt>
  <dd>
    - Contains the scripts to run when generating the `custom` "[status](#status)".
  </dd>

- <dt>
    <a name="tmux">tmux</a>
  </dt>
  <dd>
    - Contains links to the TMUX-specific files we actually care about, for convenience.
  </dd>

- <dt class="screen">
    <a name="screenrc">.screenrc</a>
  </dt>
  <dd>
    - The base-level Screen config.
  </dd>

- <dt class="tmux">
    <a name="tmux.conf">.tmux.conf</a>
  </dt>
  <dd>
    - The base-level TMUX config.
  </dd>

- <dt>
    <a name="welcome-displayed">.welcome-displayed</a>
  </dt>
  <dd>
    - (Empty) flag that Byobu has already shown its intro message.
  </dd>

- <dt>
    <a name="backend">backend</a>
  </dt>
  <dd>
    - Sets the multiplexer.
    - Possible content is `BYOBU_BACKEND=tmux` and `BYOBU_BACKEND=screen`.
  </dd>

- <dt class="screen">
    <a name="color">color</a>
  </dt>
  <dd>
    - Sets default text and border colors, for both "dark" and "light" modes.
  </dd>

- <dt class="tmux">
    <a name="color.tmux">color.tmux</a>
  </dt>
  <dd>
    - Sets default text and border colors, for both "dark" and "light" modes.
  </dd>

- <dt class="tmux">
    <a name="datetime.tmux">datetime.tmux</a>
  </dt>
  <dd>
    - Sets date and time formats.
    - Only used if [the "status" file](#status) uses one of `date`/`time`/`time_utc`.
  </dd>

- <dt class="screen">
    <a name="keybindings">keybindings</a>
  </dt>
  <dd>
    - Keybindings for Screen.
  </dd>

- <dt class="tmux">
    <a name="keybindings.tmux">keybindings.tmux</a>
  </dt>
  <dd>
    - Keybindings for TMUX.
  </dd>

- <dt class="screen">
    <a name="profile">profile</a>
  </dt>
  <dd>
    - The Screen "profile". (Essentially an extension of its config file.)
  </dd>

- <dt class="tmux">
    <a name="profile.tmux">profile.tmux</a>
  </dt>
  <dd>
    - The TMUX "profile". (Essentially an extension of its config file.)
  </dd>

- <dt>
    <a name="prompt">prompt</a>
  </dt>
  <dd>
    - The script to run if we want Byobu to own our shell prompt. (See `byobu-enable-prompt`.)
  </dd>

- <dt>
    <a name="README.md">README.md</a>
  </dt>
  <dd>
    - This file.
  </dd>

- <dt>
    <a name="status">status</a>
  </dt>
  <dd>
    - Sets the elements to show on the status bar.
    - Used for both Screen and TMUX.
  </dd>

- <dt>
    <a name="statusrc">statusrc</a>
  </dt>
  <dd>
    - Sets flags and a few hardcoded values that drive certain "[status](#status)" elements.
  </dd>

- <dt class="screen">
    <a name="windows">windows</a>
  </dt>
  <dd>
    - Commands to set up default window/pane states on new Screen-based sessions.
  </dd>

- <dt class="tmux">
    <a name="windows.tmux">windows.tmux</a>
  </dt>
  <dd>
    - Commands to set up default window/pane states on new TMUX-based sessions.
  </dd>
