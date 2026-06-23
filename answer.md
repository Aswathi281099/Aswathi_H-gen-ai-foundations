### Question 1: The Vector Conflict
Review your printed dot product similarity scores. Did your code show a significantly high similarity score between the two contextually different uses of the word "light"? Explain why a basic frequency-counting vectorizer calculates a false mathematical relationship here.

Yes, the code showed a high similarity score. This happens because a frequency the counter only tracks how often words appear, ignoring what they mean. Since both sentences share common filler words ("is", "and", "the") along with the word "light", the math falsely flags them as highly related.

### Question 2: The Context Blindspot
From a Data Science perspective, explain why this bag-of-words approach creates a massive
bottleneck for building search engines or chatbots. What linguistic property is completely
lost when text is turned into static counts?

This fails because it completely ignores word order and context, totally missing the fact that words can change meaning based on how they are used. For search engines or chatbots, this is a huge problem—they will end up throwing completely random, irrelevant answers at a user just because a single literal word matches, without actually understanding what the user is trying to say.

### Question 3: The GenAI Architectural Fix
How do modern Large Language Models (like GPT or LLaMA) solve this exact problem?
Mention how Masked Self-Attention and Context-Aware Embeddings work together to
ensure the word &quot;light&quot; gets completely different mathematical vectors in those three
sentences.

Modern AI models fix this by reading the entire sentence all at once using a feature called Self-Attention. Instead of just counting individual words, they use smart, context-aware embeddings that scan neighboring words—like "olive oil" or "packaging." This allows the AI to automatically shift the mathematical value of the word "light" so it matches its actual real-world meaning.

