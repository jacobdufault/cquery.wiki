# Using cquery with Atom IDE

1. Build cquery and make sure the executable is on `PATH`. See [[Getting Started]] for more.
2. In Atom, install the [atom-ide-ui package](https://atom.io/packages/atom-ide-ui). This adds UI elements that support language services.
3. Install the [ide-cquery package](https://atom.io/packages/ide-cquery). This is the client for `cquery` within Atom

Now, all you need to do is open a project that has a `compile_commands.json` or `.cquery` file in its root (see [Geting Started#Project setup](Getting-Started#project-setup) for more)