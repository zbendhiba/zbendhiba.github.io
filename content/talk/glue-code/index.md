---
title: "The Glue Code You Keep Rewriting - Integration Patterns on Quarkus"
layout: page
link: /talk/glue-code/
---

# 🇬🇧  The Glue Code You Keep Rewriting - Integration Patterns on Quarkus

#### Abstract

Every integration project ends up with the same code. A scheduled method that walks a directory and sorts files into done and error folders. A `Set` of IDs we have already handled, so a retry doesn't charge the customer twice. A `Map` and a timer that batches events per customer before sending them on. It works, and these days it only takes a few minutes to generate. Then we write it again on the next project.

All of these have names. They were written down twenty years ago in the book [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/), and they ship implemented and tested in [Apache Camel](https://camel.apache.org/). In this talk, we'll take a real Quarkus service and delete its glue code, one pattern at a time.

You don't need to know Apache Camel to follow. By the end of this talk, you'll be able to spot the patterns hiding in your own services, and let a twenty-year-old integration framework handle them instead.
