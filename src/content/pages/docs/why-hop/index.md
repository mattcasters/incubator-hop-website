---
title: Why Hop
description: Why Apache Hop exists. The hard part of data integration is living with a pipeline for years, not writing it once. Hop is a shared, visual, metadata-driven language that people and agents can read, test and run without a rewrite.
---

Writing a data pipeline was never the hard part. Living with it is.

The job is to move and shape data reliably, for years, in a team whose people change. A new integration is a few days of work. The tenth year of that integration is the work that matters: someone who was not there has to understand it, change it, and still be able to say where a number came from. Pipelines outlive the people and the tools that built them.

## What goes wrong with code alone

Hand-written code and code an AI generates fail in the same way. Each integration becomes its own program, in the style of whoever or whatever produced it. Names differ. Error handling differs. The place configuration lives differs. None of that is visible until you read the code.

A few consequences follow.

- Knowledge leaves with the author. The next person inherits a repository, not an explanation.
- "Where does this number come from?" is a reading exercise. The answer is spread across scripts, SQL and whatever the last change happened to touch.
- Generation is now faster than review. An agent can produce another integration before anyone has understood the last one. The pile grows, in a different style every time, and so does the queue of code nobody has really looked at.

The code can be correct on the day it was written and still be unmaintainable a year later. Correctness on day one was never the scarce part.

## What Hop is for

Hop is one shared language for that work. A pipeline is a graph of transforms on a canvas. A workflow calls pipelines and other workflows, and handles the steps around them: preparing an environment, fetching files, dealing with failure. Both are metadata. Hop does not generate a program and then ask you to maintain the program. You maintain the metadata. [Architecture](/docs/architecture/) is the short version of that split.

People with different skills can read the same picture. A developer, an analyst and a reviewer are looking at the hops between steps, not at a personal coding style. You can preview rows at a step, and check field values with the Data Validator transform as rows pass. A pipeline unit test feeds a known input and compares the output to a golden data set, so "does this still do what we think?" has an answer that is not a reread.

The same pipeline runs on the engine you choose. Locally and on Hop Server that is the native engine. It also runs natively on Apache Spark, and on Spark, Flink and Google Dataflow through Apache Beam. The runtime is a run configuration. Pointing the pipeline at a different engine does not rewrite it.

Projects and environments keep configuration out of the work. The project says how data is processed. The environment says where: which database, which cluster. Development, test and production are not three copies of the pipeline, and credentials stay out of it.

Lineage, impact and an audit trail come from that metadata, not from a document someone has to remember to update.

- Open the pipeline and the path from source to output is the picture.
- The **Database impact input** transform reads pipeline files and reports which steps read, write, update or delete which tables, including the SQL involved.
- From Hop 2.20, the **OpenLineage** plugin emits run, file and column-level lineage to an OpenLineage collector. It is a marketplace plugin: the standard client does not include it.
- Hop can keep a record of what ran.

## People still own the result

An agent can draft an integration in minutes. Someone still has to understand it, trust it and own it. That is the person who answers when the number is wrong.

Hop is a common language for that review, between people, and between people and agents. The canvas is a diagram of the work. Fields have types, and a static schema can record a file layout you already know. A pipeline unit test compares a run to a known result. **hop lint**, added in 2.20, checks pipelines, workflows and metadata against rules, in Hop GUI and on the command line, and can write SARIF or JSON for a CI job. A reviewer can look at the picture, the test and the lint result instead of learning a new style of generated code each time.

Hop's own assistant is built around the same review. It shipped in 2.20, and it is off by default. It proposes changes to a pipeline or workflow. You review each change before it is applied, and you can undo it. The model is named in **AI Provider** metadata (chat, embedding and reranker models), not pasted into a script. The [2.20 release notes](/blog/2026/11/hop-2.20.0/) describe what actually shipped.

When the pipeline itself needs a model, that is an ordinary transform, configured like any other step. **Language Model Chat** has been there since [2.11](/blog/2024/12/hop-2.11.0/). Hop 2.20 adds **Structured extract**, text chunking, embeddings and pgvector lookup, through the same AI Provider metadata. They are optional. They do not replace a person looking at the result.

## Objections

### AI writes the code in minutes

It does. Writing was not the bottleneck. The bottleneck is living with what was written: explaining a number, changing a source, handing the work to someone who was not in the room. Faster generation produces more one-off integrations, sooner. A pipeline in Hop is still something the next person can open, test and trace.

### Code is more flexible

For a step that has no transform yet, yes. Hop is declarative by default, and there is a way out where a transform does not fit.

- The JavaScript transform, a user-defined Java class, and the script transform (JavaScript, Groovy and Python) cover a calculation or a rule that belongs in code.
- Formulas cover the smaller expressions.
- Since 2.18, a Py4J gateway can create and run pipelines from Python.
- Transforms and actions are plugins, so a missing step can be added without forking the engine.

Use those where they earn their place. The rest of the pipeline stays in the shared language, so the escape hatch does not become the whole system.

### Humans will not be in the loop

Someone is accountable for the data, the cost and the incident. That person needs a review they can actually finish. A diagram is the fastest way to do it: the path from source to number is on the canvas, not buried in a diff of unfamiliar code. Hop's assistant follows the same rule. It stays off until you enable it, and a proposed edit is not applied until you accept it.

### This is lock-in

Hop is Apache software, under the Apache License 2.0. Pipelines, workflows and the rest of a project's metadata are files. Put them in git and diff them. You can move a pipeline from the native engine to Hop Server, Spark, Flink or Dataflow by changing the run configuration, not by rewriting it. The lock-in to worry about is a folder of scripts that only their author can change.

## Where to go next

[Get started](/manual/latest/getting-started/) if you want to try a pipeline. [Architecture](/docs/architecture/) if you want the metadata model in more detail.
