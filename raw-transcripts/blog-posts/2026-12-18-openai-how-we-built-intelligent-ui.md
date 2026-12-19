# How we built Intelligent UI in ChatGPT
# URL: https://openai.com/index/how-we-built-intelligent-ui/
# Date: 2026-12-18
# Source: OpenAI Engineering

By Andrew Chen and Ethan Kay, Members of Technical Staff

## Overview

There's almost no limit to the kinds of questions and tasks people bring to ChatGPT. In the four years since launching it, our models have become much more capable of answering questions and getting things done, mostly in text. Eventually, the answer format itself became a limit to tapping our models' usefulness.

A model that understands a difficult idea should be able to draw a diagram to make it click. A model that understands what you're trying to do should be able to build a tool to help you take action. To give ChatGPT expressive freedom while keeping the speed and native feel of chat, we built Intelligent UI—a system that allows ChatGPT to answer questions with a user interface designed just for that answer.

## A new response format

We built Intelligent UI by introducing a new, more expressive response format that determines both what the user sees and how they can interact with it. Supporting this format required building:
- A new **server-side compiler** that builds a program for each response
- A **client runtime** that manages execution, state, and interaction
- **Platform-native renderers** that adapt the same answer to each platform

These changes make up some of the largest updates to ChatGPT's response system since its original launch.

## Moving beyond Markdown

Markdown has served ChatGPT well, but it has fundamental limits as a response format:
- It's essentially static—there's no interaction
- It's hard to represent structured data intuitively
- Complex ideas that benefit from visual representation must be described in text

The new format supports highly expressive and interactive answers. It uses familiar syntax to let OpenAI focus training on judgment, not format learning. Good defaults give the model fewer decisions to get right. Rich answers can be token-efficient (a table is often more concise than prose). Answers can be useful while incomplete (they stream). HTML gives the model an escape hatch for things the format doesn't cover.

## Examples of Intelligent UI in action

- **Why do star trails curve?** → Animated diagram showing Earth's rotation with an exposure time slider
- **What changed in this draft?** → Side-by-side diff view with added/removed text highlighted
- **Teach me to clap three against two** → Interactive step-by-step rhythm trainer with timing visualization
- **Scale my recipe from 3 bagels to 7** → Automatically calculated ingredient list in a formatted card
- **When are we both awake?** → Timeline showing overlapping waking hours across time zones
- **Plot my last eight 5Ks** → Interactive chart with run-by-run comparison

## How the response stack works

**Server-side compiler:** When ChatGPT generates a response, it now generates a program, not just text. The compiler takes the model's output and produces a structured representation that determines what to show and how to make it interactive.

**Client runtime:** The client executes this program, managing state (e.g., what step of a recipe you're on) and interaction (e.g., button clicks, slider adjustments). The same program runs across iOS, Android, and web.

**Platform-native renderers:** Each platform has its own renderer that takes the same response program and renders it natively, maintaining the look and feel appropriate to each context.

## A new vision for software

Intelligent UI represents a shift in how software can be built. Instead of developers pre-defining every interface a user might need, the model generates the right interface for each specific question. This isn't about replacing apps—it's about making ChatGPT able to meet users exactly where they are, with exactly the right tool for the moment.

We expect this approach to evolve substantially. The format is extensible, and we're already exploring how it can support longer-lived sessions, persistent state, and richer interactions.
