# cybersphere-hsm-maker project changelog

## Version 0.2.2

Added:
- the plugin takes the model, the server, the protocol and the key from a
  model profile of an editor that has them (`llm` of `plugin.json`);
- the requests and the tokens of a run, those from the cache of the server
  too, are told to the editor for its statistics (`CYBERIADA_PRO_USAGE`).

Changed:
- a diagram with a `do/` activity or with several regions in a state, which
  libcyberiadamlpp 1.3 reads, is refused with a clear message;
- the Debian package has no editor plugin: the assistant of CyberiadaPro draws
  the diagrams; `hsm-maker --install-editor-plugin` of a pip installation adds
  the plugin where it is wanted.

## Version 0.2.1

Changed:
- the plugin action Show the notation declares that it needs a diagram
  (`when: sm`): an editor with the plugin conditions greys it out on an
  empty document;
- the editor tests take the editor named by `CYBERIADA_PRO`.

Fixed:
- the strict check of a finite automaton breaking EXT-FA reports the failure
  (`B02`) instead of stopping on the binding's `FAException`.

## Version 0.2.0

Added:
- the comments in the notation: a title, a Markdown text and the links to
  states, transitions, other comments and fragments of their texts; the
  model is asked to comment what the diagram does not say, and an update
  adds, edits, relinks and removes comments;
- the pictures (`--picture`, the optional Picture of the plugin dialogs): a
  PNG, JPEG, GIF or WebP picture of a statechart or another schema with a
  short comment makes or changes a diagram; a model that does not see it
  stops the run;
- the messages of a run: the progress of every round, a failure explained
  with the lines of the answer and a hint what to do (the key, the
  balance, the model, the server, the rounds), the dialog with the model
  by `-v` (`-vv` with the system prompt) and the Show the dialog setting
  of the plugin;
- the check round of a diagram made from a picture (`--check-picture`,
  `--no-check-picture`, the Check against the picture setting; `check` of
  the API): the model compares its accepted diagram with the picture once
  more and answers `NO CHANGES` or the corrected diagram;
- the routing (`--routing orthogonal|polyline`, the Routing setting of the
  plugin; `routing` of the API): the transitions in runs along and across
  the flow by default, the straight segments on request (libhtreegeom 1.3);
- the placement: a diagram drawn from a picture is arranged as the picture,
  its proportions and the sides the transitions leave and enter by kept, by
  one more request and the arrange layout of libhtreegeom 1.3
  (`--geometry picture`, the default with `--picture`; `--picture-size`,
  `picture` by default; the Layout and Picture size options of the plugin);
  a failed placement keeps the full layout with a warning.

## Version 0.1.0

Added:
- the pure-Python interface of cyberiadaml-py is a dependency from Python
  3.8.1 (was 3.10), on Windows from Python 3.10 (the older Windows Python
  runs the binding); the Debian package takes `python3-cyberiadaml` when
  the binding package is not installed.
- the maker of CyberiadaML diagrams from a description: the name-based text
  notation the model writes, its checks and the rounds of repair, the
  layout; the `chat-completions` and `messages` protocols; the instructions
  in English and Russian;
- the points, the submachine states, the history and the event propagation
  in the notation;
- the change of an existing diagram (`--update`): what the change does not
  touch keeps its identifier, its drawing and its comments;
- the plugin of CyberiadaPro: draw, change, show the notation.
