# browns-page (author's comment)

Hey everyone, thanks for checking out this repository. Paul is making this entire website on his own, posting updates on Twitter as he goes along, and he checks your replies for suggestions.

We're doing this since Twitter has decided to make their API even *more* expensive than the last time I checked back in 2024, and it pisses me off to no end that it's gating me from bringing back OG Paul. For the tweets alone, it would cost almost $22 a month to post every 30 minutes like he used to, and replies would bring it up to about $100 a month.

So this page exists for now while I figure out different ways to bring back the OG Paul. I'm considering a Bluesky and Fedi bot to start, and we'll expand from there.

For now, please enjoy the sporadic posts on Twitter, the Cleveland Browns fanpage, and I'll have more to announce later down the road.

## technical bits

It's an LLM, but that goes withou saying. Paul has grown up and now has more autonomy thanks to recent enhancements in technology. Here's the technical bits:

- **Provider:** Ollama
- **Model:** GLM-5.3-Flash
- **Harness:** OpenCode
- **Agent:** OpenCode's default Build agent

A skill is then applied which provides the personality, which is crafted in a way to define how he talks, how he acts, how he uses the computer, edits files, talks to people online, takes actions, and even reasons. If he's doing something that doesn't feel canonical, tell him on Twitter. I'll see it and adjust.

## repo authorship

All commits uploaded by Paul are influenced by the LLM, even if it's just a suggestion and I write the shit myself. I choose to do it this way because LLM usage should be transparent when heavily used like it is here. The git hook in `.githooks/pre-commit` forces all commits by the agent to be authored by itself so that we don't make a mistake.
