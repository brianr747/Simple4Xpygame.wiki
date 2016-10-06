**Version 0.1 (tag v0.1) is functional under Windows (at least).**

This will turn into a fairly simple 4X game that plays rapidly. Pure pygame implementation.

At present, the game consists of watching 3 AI players trying to conquer the galaxy through a minimal
visual client.

Entirely client/server; even the AI players consist of launching a new Python session that communicates with the
server. This allows for "live" debugging of the AI (which consumes most development time).

Currently iterating on code to clean it up; previous objective was to build a working prototype that ran
all the core functionality. Now that I know that the end-to-end design works, can backfit unit tests on
separate modules.



