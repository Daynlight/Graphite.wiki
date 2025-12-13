
# Graphite FAQ
Graphite is **a fast, C++-based math visualization app** for **2D/3D math operations**, scripting, and **real-time rendering**.









## TOC
- [Graphite FAQ](#graphite-faq)
  - [TOC](#toc)
  - [How do I install Graphite?](#how-do-i-install-graphite)
  - [What language do I use for scripts?](#what-language-do-i-use-for-scripts)
  - [How do I run my script?](#how-do-i-run-my-script)
  - [What do the flags mean?](#what-do-the-flags-mean)
  - [What is sandbox mode?](#what-is-sandbox-mode)
  - [Where can I get help or report issues?](#where-can-i-get-help-or-report-issues)
  - [What platforms are supported?](#what-platforms-are-supported)
  - [Who maintains Graphite?](#who-maintains-graphite)









## How do I install Graphite?
See the [Installation](https://github.com/Daynlight/Graphite/wiki/Installation) **section** in the **documentation**.









## What language do I use for scripts?
Scripts are **written in C++** and must **implement** the `ScriptInterface`. Look [WritingScripts](https://github.com/Daynlight/Graphite/wiki/WritingScripts) section for more information.









## How do I run my script?
**Place your script** as `Graphite.cpp` in the **project directory**, then **run the app with desired flags**. Look [Usage](https://github.com/Daynlight/Graphite/wiki/Usage) section for more information.









## What do the flags mean?
- `-h` / `--help`: Show help.
- `-i` / `--init`: Initialize ```Graphite.cpp``` file.
- `-s` / `--sandbox`: Enable sandbox mode.
- `-v` / `-d` / `--verbose` / `--debug`: Enable verbose/debug output.

Look [Usage](https://github.com/Daynlight/Graphite/wiki/Usage) section for more information.








## What is sandbox mode?
**Sandbox mode** runs **scripts** in a **protected environment** to **prevent crashes** and **segmentation faults** during editing. Look [Usage](Usage.md) section for more information.









<!-- ## How do I create a package?
Create a public GitHub repo named `graphite-xyz` and announce it in the community. -->









<!-- ## How do I get my package verified?
Contact the author (Daynlight) for verification. -->









## Where can I get help or report issues?
Open an [issue on GitHub](https://github.com/Daynlight/Graphite/issues), join [discussions](https://github.com/Daynlight/Graphite/discussions), or ask on [Reddit](https://www.reddit.com/r/GraphiteVisualisation/s/crC63LDkz7).









## What platforms are supported?
Graphite is designed for cross-platform **Linux, Windows mainly**. In current state works only on **Linux**.









## Who maintains Graphite?
**Daniel Stodulski** [Daynlight](https://github.com/daynlight) and **the community**.