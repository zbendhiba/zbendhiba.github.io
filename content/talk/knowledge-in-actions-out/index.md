---
title: "Knowledge In, Actions Out: Camel and Your AI Service"
layout: page
link: /talk/knowledge-in-actions-out/
---

# 🇬🇧  Knowledge In, Actions Out: Camel and Your AI Service

#### Abstract

Your Quarkus AI service has a model, a memory, and tools. Two questions decide what it's worth in production. Where does its knowledge come from, and what is it allowed to do?

Both answers live outside your code, in the systems you already run. You can hand-write a tool for each one. Then you add the retry, the error handling, and somewhere to park what failed so you can replay it. [Camel Quarkus](https://camel.apache.org/camel-quarkus/next/) comes with all of that, in both directions.

One demo app, two halves. **Knowledge in:** an ingestion pipeline gets your documents into the store and keeps them fresh, without a sync job of your own. **Actions out:** a Camel route becomes a tool your AI service can call, right next to the ones you wrote yourself.

Same app, same store. We just turn the arrow around.
