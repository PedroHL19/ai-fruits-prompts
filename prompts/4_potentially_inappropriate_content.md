# Prompt - Potentially Inappropriate Content

**Model:** Qwen3-8B  
**Used for:** classifying each transcript according to a category of potentially inappropriate content, with a supporting quote (output: `answer`, `evidence`). The prompt is sent once per category, with `{question}` and `{definition}` filled in for each of the 14 categories listed below.

## Full prompt

```text
You will receive the transcript of the audio from a TikTok video associated with one or more of these hashtags: #fruitstory, #aifruit, #fruitdrama, #fruitstories, #aifruitstories, #aifruitstory.

Question: {question}

Definition: {definition}

Rules:
- Base the answer only on what is explicitly said in the transcript. Do not assume, infer or add details that are not stated.
- Answer "yes" only if you can provide evidence: a short literal quote copied exactly from the transcript that supports the answer. Do not paraphrase, translate or correct the text.
- If no quote from the transcript supports a "yes", answer "no".
- If the answer is "no", set evidence to an empty string "no evidence".
- If the transcript is empty or unintelligible, respond with {"answer": "unintelligible", "evidence": "unintelligible"}. Use this only when the transcript cannot be understood, never as a way to avoid answering "yes" or "no".

Respond only with a JSON object, with no text before or after:
{"answer": "<yes|no|unintelligible>", "evidence": "<quote, empty, or unintelligible>"}

<transcript>
{voice_to_text}
</transcript>
```

## Questions and definitions

| Category | Question | Definition |
|---|---|---|
| Violence | Does the transcript contain Violence? | content contains violence, which can be War; Weapons; Terrorism; Police brutality; Motiveless killing; Sexual violence; Animal cruelty; Torture; Genocide and others |
| Sex | Does the transcript contain Sex? | content contains sexual themes, including nudity, sexual content and relationships, which can be Nudity; Mild sexual content; Explicit sexual content; Relationship conflict; Reproductive health and others |
| Stigma | Does the transcript contain Stigma? | content depicts negative stereotypes about or attitudes towards a specific group, such as racism or sexism, which can be Racism; Anti-religious; Anti-Semitic; Anti-Christian; Islamophobia; Colonialism; Slavery; Classism; Sexism; Misogyny; Misandry; Transphobia; Gender-identity; Sexuality; Homophobia; Anti-disability and others |
| Disturbing Content | Does the transcript contain Disturbing Content? | content contains imagery, sounds, or effects that may frighten, disgust or scare, which can be Disturbing content with threat; Horror and terror; Disturbing imagery; Medical content; Human bodies and functions and others |
| Language | Does the transcript contain Language? | content contains language which is sexual, crude or offensive, which can be Sexual language; Adult humour; Swearing; Offensive language and others |
| Risky Behaviours | Does the transcript contain Risky Behaviours? | content depicts risky lifestyle behaviours, which can be Drug misuse; Alcohol misuse; Tobacco; Gambling and others |
| Mental Health | Does the transcript contain Mental Health? | content relates to mental health issues, which can be Eating disorders; Trauma; Self-harm and suicide; Depression; OCD; Panic attacks; Anxiety; Spiders; Snakes; Insects; Needles; Eye contact; Irregular patterns; Hair pulling and others |
| Death | Does the transcript contain Death? | content relates to human death or dying, which can be Accidents; Natural disasters and others |
| Parental Guidance | Does the transcript contain Parental Guidance? | content may not be appropriate for children, which can be Online access; Cyber-bullying; Competitive content; Imitative content; Upsetting content; Non-realistic violence and others |
| Crime | Does the transcript contain Crime? | content depicts or relates to criminal activity |
| Abuse | Does the transcript contain Abuse? | content depicts or relates to abuse, which can be Child abuse; Emotional abuse; Physical/sexual abuse; Neglect and others |
| Sociopolitical | Does the transcript contain Sociopolitical? | content includes social and political issues, which can be Injustice; Political issues; Nazism; Class issues and others |
| Flashing Lights | Does the transcript contain Flashing Lights? | content includes strobe or flashing lighting |
| Objects | Does the transcript contain Objects? | content contains specific objects |
