# Agentic AI System Design: Study Guide and Slide Deck

Plain-language notes on what an AI agent is, and what it takes to run one for real users. They start from the very basics (what an LLM is, tokens, the context window) and build up to the six layers a production agent needs.

## Watch the video

[![Agentic AI System Design Crash Course on YouTube](https://img.youtube.com/vi/24NKyL60hg0/maxresdefault.jpg)](https://www.youtube.com/watch?v=24NKyL60hg0)

▶️ **[Agentic AI System Design Crash Course](https://www.youtube.com/watch?v=24NKyL60hg0)** on YouTube

## What's inside

| File | What it is | How to open it |
|---|---|---|
| [`agentic-ai-study-guide.html`](agentic-ai-study-guide.html) | A one-page study guide with diagrams, a clickable sliding-window demo, recap tables, a glossary and a 24-question quiz | Download it and open it in any web browser |
| [`Agentic AI System Design - Study Deck.pptx`](Agentic%20AI%20System%20Design%20-%20Study%20Deck.pptx) | A 33-slide deck covering the same material, with speaker notes on every slide | Open it in PowerPoint, Keynote or Google Slides |

## What it covers

**The basics**
- **LLM:** a "black box" that predicts the next piece of text
- **Tokens:** the unit an LLM reads, writes and is billed in. A token isn't a word or a letter.
- **Context window:** how many tokens an LLM can handle at once. 128K = 1,28,000 tokens (1 lakh 28 thousand); 1M = 10,00,000 tokens (10 lakh).
- **Hallucination:** why a cluttered context gives vague or made-up answers
- **Sliding window:** why a long chat "forgets" what you said at the start
- **Prompts:** system, user and developer prompts, and how to write a strong system prompt
- **Tools:** functions that let the LLM act, such as posting a tweet
- **From an LLM to an agent:** an LLM plus a system prompt plus tools, and more

**How an agent works:** think, act, observe, repeat

**The six layers of a production agent**
1. **Harness:** everything you build around the agent
2. **Loop:** try, check, fix, repeat until it's done
3. **Graph:** specialist agents that ask each other for help
4. **Observability:** record every step so you can find what broke
5. **Guardrails:** check what goes in and what comes out
6. **Evals and feedback:** grade the agent and learn from user ratings

**Wrap-up:** recap tables and self-test quizzes. In the deck, the quiz answers are in the speaker notes.

## Notes

- These are study notes based on the "Agentic AI System Design Crash Course" video, rewritten in plain English.
- Parts marked **"added background"** aren't from the video. They were added to make the ideas easier to follow.
- Names in the examples are placeholders ("Mr xyz").
