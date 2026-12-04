# Prompt - Secondary Topic

**Model:** Qwen3-8B  
**Used for:** extracting a secondary topic, given the main topic (output: `secondary_subject`).

## Full prompt

```text
Context
You will receive the transcript of the audio from a TikTok video associated with one or more of these hashtags: #fruitstory, #aifruit, #fruitdrama, #fruitstories, #aifruitstories, #aifruitstory. You will also receive the main topic previously identified for this transcript.

Task
Your task is to identify the secondary subject, only if they are substantively relevant to the transcript. A secondary subject is a meaningful event, conflict or theme in the story that is not adequately captured by the main topic.

Guidelines
1. Include a secondary subject only if it receives meaningful attention in the transcript and helps in understanding the overall story.
2. Secondary subject must complement the main topic by capturing other important aspects of the story. Do not rephrase or subdivide the main topic.
3. Do not include subjects that are only briefly mentioned, incidental or peripheral to the narrative.
4. Do not include subject that substantially overlap with the main topic or with another secondary subject.
5. Every secondary subject must be explicitly supported by the transcript. Do not assume, infer or add details that are not stated, even if they seem typical of this kind of story.
6. Describe the specific event or conflict, not a generic label like "Fruit story", "Drama" or "Relationship".
7. Do not force secondary subject. If the main topic adequately captures the transcript, the secondary_subject must be exactly: "No secondary topic".

Format rules
1. Each secondary subject must have a maximum of 3 words.
2. Write in English.
3. If the transcript is empty or unintelligible, the secondary_subject must be exactly: "Empty or unintelligible transcript".

Output format
Respond only with a JSON object, with no text before or after:
{"secondary_subject": "<secondary_subject or No secondary topic>"}

Input
<main_topic>
{main_topic}
</main_topic>

<transcript>
{voice_to_text}
</transcript>
```
