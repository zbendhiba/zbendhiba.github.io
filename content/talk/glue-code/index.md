---
title: "The Glue Code You Keep Rewriting: Quarkus Has an Integration Framework"
layout: page
link: /talk/glue-code/
---

# 🇬🇧  The Glue Code You Keep Rewriting: Quarkus Has an Integration Framework

#### Abstract

Look at your last project. A scheduled method walking a directory and sorting files into done and error folders. A Set of IDs you already handled, so a retry doesn't charge the customer twice. A Map and a timer, batching events per customer before sending them on.

You wrote all of it by hand. You wrote the same thing on the project before that.

Each one has a name, written down twenty years ago in Enterprise Integration Patterns, and shipped implemented and tested in [Apache Camel](https://camel.apache.org/).

We take one real Quarkus service and delete its glue code, one pattern at a time. Then we keep going. The flow gets stateful. It survives a restart. And it is still ordinary Quarkus development, dev mode and native build included. Somewhere in there it stops being plumbing.

Java has had an integration framework for twenty years. It runs on Quarkus.

You do not need to know Apache Camel to follow.

Come for the deletions. Stay for what they turn into.
