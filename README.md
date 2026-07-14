# AI Prompt Testing Tool

A Python console tool that demonstrates **prompt engineering** concepts by showing how the same topic can be phrased using different prompt styles, and how each style changes the AI's response.

## What it does
Given a topic (e.g. "photosynthesis"), the tool generates 3 different prompt styles:

1. **Direct Prompt** – A plain, straightforward question.
2. **Role-Based Prompt** – Assigns the AI a persona (e.g. "You are a friendly teacher").
3. **Step-by-Step Prompt** – Asks for the answer broken into numbered steps.

It then displays each prompt along with a sample response, side by side, so you can compare how prompt phrasing affects the quality and style of an AI's answer.

## Why this project
This project was built to explore core **prompt engineering techniques**:
- Direct instruction prompting
- Role/persona-based prompting
- Step-by-step (chain of thought style) prompting

These are foundational techniques used when working with LLMs like Claude and ChatGPT.

## How to run
```bash
python3 prompt_tester.py
