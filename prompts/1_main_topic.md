# Prompt - Main Topic

**Model:** Qwen3-8B  
**Used for:** extracting the main topic of each transcript (output: `main_topic`).

## Full prompt

```text
Context
You will receive the transcript of the audio from a TikTok video associated with one or more of these hashtags: #fruitstory, #aifruit, #fruitdrama, #fruitstories, #aifruitstories, #aifruitstory.

Task
Identify the central topic of the story, meaning the main event or conflict described in the transcript.

Rules
1. Maximum of 5 words.
2. Write the main topic in English.
3. Base the topic only on what is explicitly said in the transcript. Do not assume, infer or add details that are not stated, even if they seem typical of this kind of story.
4. Describe the specific event or conflict, not a generic label like "Fruit story" or "Drama".
5. If the transcript is empty or unintelligible, the main_topic must be exactly: "Empty or unintelligible transcript".

Output format
Respond only with a JSON object, with no text before or after:
{"main_topic": "<main_topic>"}

Input
<transcript>
{voice_to_text}
</transcript>
```
