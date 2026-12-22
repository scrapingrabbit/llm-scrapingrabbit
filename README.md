# llm-scrapingrabbit

[ScrapingRabbit](https://scrapingrabbit.com) for Simon Willison's [LLM](https://llm.datasette.io) command-line tool:

- **Fragments**: load a YouTube, TikTok or X video transcript straight into a prompt.
- **Tools**: one `scrapingrabbit_*` tool per API endpoint, for a model to call (well over 100; `llm install -U scrapingrabbit` adds the newest ones). They include video transcripts, YouTube search, comments and replies, channels and their videos, playlists and posts, hashtags, trending Shorts, frames, dislikes and sponsor segments, Instagram, TikTok and Snapchat profiles, Amazon and Walmart products, Amazon offers, Walmart product details and reviews, Google News, Maps (businesses, places, reviews, photos), Trends and autocomplete, Google Flights, Hotels, Patents, Scholar, Finance, Ads Transparency and Play Store, App Store search, apps and reviews, SEO data and email verification.
- **Command**: `llm scrapingrabbit ENDPOINT key=value` prints any endpoint's JSON.

## Install

```bash
llm install llm-scrapingrabbit
llm keys set scrapingrabbit
```

Get a key at [scrapingrabbit.com/login](https://scrapingrabbit.com/login) (1,000 free credits, no card). `SCRAPINGRABBIT_API_KEY` works too.

## Fragments

```bash
llm -f sr-youtube:https://www.youtube.com/watch?v=dQw4w9WgXcQ "Summarise this in five bullets"
llm -f sr-tiktok:https://www.tiktok.com/@nasa/video/7360000000000000000 "What is announced here?"
llm -f sr-x:https://x.com/NASA/status/1800000000000000000 "Quote the key claim"
```

Each fragment is charged only when the video has a transcript (see [scrapingrabbit.com/pricing](https://scrapingrabbit.com/pricing) for credits per call). Videos without captions fail, and failures are free. Every new prompt with `-f sr-...` fetches the transcript again and is charged again. To ask more questions about the same video, continue the conversation with `llm -c "your next question"`, which does not call the API.

## Tools

```bash
llm -T scrapingrabbit_tiktok_profile_viewer "Is @nasa growing on TikTok? Show the numbers." --td
llm -T scrapingrabbit_youtube_transcript -T scrapingrabbit_youtube_comment_extractor \
  "What do viewers think of https://youtu.be/dQw4w9WgXcQ compared with what the video says?"
```

`llm tools list` shows them all. Pass only the tools a task needs: fewer tools means better picks and shorter prompts. Results longer than 60,000 characters are cut, with a note telling the model. When the API refuses a call, the model gets the reason and the note that failed calls are not charged.

## Command

```bash
llm scrapingrabbit                                   # list endpoints and their parameters
llm scrapingrabbit domain_authority_checker domain=example.com
llm scrapingrabbit google_news_search query="open source llm"
```

## Also available

[Python client](https://github.com/scrapingrabbit/scrapingrabbit-python) · [MCP server and CLI](https://github.com/scrapingrabbit/scrapingrabbit-mcp) · [LangChain](https://github.com/scrapingrabbit/langchain-scrapingrabbit) · [Haystack](https://github.com/scrapingrabbit/scrapingrabbit-haystack) · [Vercel AI SDK](https://github.com/scrapingrabbit/ai-sdk-scrapingrabbit) · [API docs](https://scrapingrabbit.com/docs)

## Develop

```bash
pip install -e '.[test]'
pytest   # runs fragments, tools (through LLM's echo model) and the command against a local fake API
```

Release: bump `version` in pyproject.toml and push a matching tag (`v0.1.0`). The publish workflow uses PyPI trusted publishing.

## License

MIT
