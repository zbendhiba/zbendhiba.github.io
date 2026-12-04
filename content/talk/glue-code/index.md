---
title: "The Glue Code You Keep Rewriting - Integration Patterns on Quarkus"
layout: page
link: /talk/glue-code/
---

# 🇬🇧  The Glue Code You Keep Rewriting - Integration Patterns on Quarkus

#### Abstract

We keep writing the same integration code. A scheduled method that walks a directory and sorts files into done and error folders. And a table of IDs we have already handled, so a retry doesn't process the same event twice.

Both have names. They were written down more than twenty years ago in [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/), along with many others, and they ship implemented and tested in [Apache Camel](https://camel.apache.org/). In this talk, we'll take a [Quarkus](https://quarkus.io/) application and hand that code over to Camel, one pattern at a time.

You don't need to know Camel to follow. By the end, you'll have names for the code you keep rewriting.

Join me to see how light your integration code can get with Camel!
