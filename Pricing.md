# OpenAI
## [https://openai.com/pricing](https://openai.com/pricing)

The pricing for this bot is going to be consumption based, and can be quite complex, where the more you use it, the more it costs. However, you can expect that with reasonable usage it’s not going to exceed $20 a month, streamers are doing 100’s of queries a month and not having it be at high cost. There are two basic fees for each question asked. First the fees from OpenAI and then the fees from Google Cloud for the TTS. 
OpenAI bills on tokens at different price points and depends on context. Prices are per 1,000 tokens. You can think of tokens as pieces of words, where 1,000 tokens are about 750 words. This paragraph is 35 tokens.
Now that we know what a token is, you are charged based on the length of the input and the length of the output per query. 

|                  | Input                | Output             |
| :--------------- | :------------------- | :----------------- |
| 4K context       | $0.0015 / 1K tokens  | $0.002 / 1K tokens |
| 16K context      | $0.003 / 1K tokens   | $0.004 / 1K tokens |

The context is how many tokens of information you feed into the query before you ask the actual prompt, it’s charged in batches of either 4,000 tokens or 16,000 tokens.
For the Google Text-to-Speech API it depends on which voice you choose and how capable it is. There is an amount that you can use for free before it starts billing. The cost is either provided per character, or per byte which is generally the same as 1 character. 

# Google
## [https://cloud.google.com/text-to-speech/pricing](https://cloud.google.com/text-to-speech/pricing)

| Voice Type                   | Pricing                                                  |
| :--------------------------- | :------------------------------------------------------- |
| Neural2 voices US            | $0.000016 per byte (US$16 per 1 million bytes)           |
| Polyglot (Preview) voices US | $0.000016 per byte (US$16 per 1 million bytes)           |
| Studio (Preview) voices US   | $0.00016 per byte (US$160 per 1 million bytes)           |
| Standard voices US           | I$0.000004 per character (US$4 per 1 million characters) |
| WaveNet voices US            | $0.000016 per character (US$16 per 1 million characters) |

Neural2 voices US		$0.000016 per byte (US$16 per 1 million bytes)

Polyglot (Preview) voices US	$0.000016 per byte (US$16 per 1 million bytes)

Studio (Preview) voices US	$0.00016 per byte (US$160 per 1 million bytes)

Standard voices US		$0.000004 per character (US$4 per 1 million characters)

WaveNet voices US	$0.000016 per character (US$16 per 1 million characters)