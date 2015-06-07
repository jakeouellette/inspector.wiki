# Gradle Inspector 

## Plugin Backlog

_Here's a list of potential features:_

- __In-Memory inputs / outputs__ -- Discover what tasks are doing when they don't write things to disk.

- __Model manipulations__ -- (specify "I want to track android.defaultConfig.minSdkVersion", and plugin tells you when that value changes during the build) discover when properties change for various model configuration objects.)

- __Streamline multi-build comparison__  -- Right now the output is a bit weird, for example, if you didn't just run gradle with multi-build comparison on.

  - Fix Confusion around multi-build comparison on the first run

  - Make it easy to vary two builds (e.g., specify a closure / property to vary between two builds)

- __Improve cross-project linking__ -- Include a "back" button to the root project

- __Improve UX on the graph page__ -- add titles