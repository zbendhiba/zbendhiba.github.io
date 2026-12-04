---
title: "Knowledge In, Actions Out: Camel and Your AI Service"
layout: page
link: /talk/knowledge-in-actions-out/
---

# 🇬🇧  Knowledge In, Actions Out: Camel and Your AI Service

#### Abstract

A Quarkus AI service is quick to start: a model, a memory, and a few tools. What decides its value in production is everything around it. The knowledge it answers from, and the systems it is allowed to act on. Both live outside your application, in the systems you already run.

[Camel Quarkus](https://camel.apache.org/camel-quarkus/next/) brings Apache Camel's connectors and its error handling into Quarkus, and it works on both sides of an AI service. In this talk, I will build one service with [Quarkus LangChain4j](https://docs.quarkiverse.io/quarkus-langchain4j/dev/) and use Camel twice. First for knowledge in: an ingestion pipeline that gets your documents into the vector store and keeps them fresh, without a sync job of your own. Then for actions out: a Camel route exposed as a tool the service can call, right next to the ones you wrote yourself.

Join me to see how [Apache Camel](https://camel.apache.org/) and Quarkus LangChain4j work together to build AI services that know your data and act on your systems!
