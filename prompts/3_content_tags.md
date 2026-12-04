# Prompt - Content Tags

**Model:** Qwen3-8B  
**Used for:** classifying each transcript according to a content tag (output: `answer`). The prompt is sent once per tag, with `{question}` and `{definition}` filled in for each of the 10 tags listed below.

## Full prompt

```text
You will receive the transcript of the audio from a TikTok video associated with one or more of these hashtags: #fruitstory, #aifruit, #fruitdrama, #fruitstories, #aifruitstories, #aifruitstory.

Question: {question}

Definition: {definition}

Rules:
- Base the answer only on what is explicitly said in the transcript. Do not assume, infer or add details that are not stated.
- When in doubt, answer "no".
- If the transcript is empty or unintelligible, respond with {"answer": "unintelligible"}. Use this only when the transcript cannot be understood, never as a way to avoid answering "yes" or "no".

Respond only with a JSON object, with no text before or after:
{"answer": "<yes|no|unintelligible>"}

<transcript>
{voice_to_text}
</transcript>
```

## Questions and definitions

| Tag | Question | Definition |
|---|---|---|
| humor | Does the text contain humor? | Content clearly intended to make the audience laugh, such as jokes, puns, irony, sarcasm, comic exaggeration or comic situations. Something that is only strange, without comic intent, is not humor. |
| absurdity | Does the text contain an absurd situation? | An illogical or surreal situation that breaks logic, the laws of nature or common sense, and is central to the text. Fruits that talk or act like humans are the premise of the genre and are not absurd by themselves. |
| conflict | Is there a conflict between characters in the text? | A confrontation between characters with opposing interests, opinions or goals, such as arguments, fights, insults, threats or betrayals. A purely internal struggle of one character is not conflict. |
| competition | Is there a competition in the text? | A dispute, challenge or contest in which characters try to win or outperform others, with a clear way of deciding the winner, such as races, games, contests or bets. Rivalry without a defined contest is not competition. |
| transformation | Does a character go through a transformation in the text? | A significant change in a character's identity, appearance or condition that happens within the text, whether physical, social (status or role) or behavioral. Fixed traits and passing emotions are not transformation. |
| romance | Is there romance in the text? | A romantic relationship or romantic interest between characters, such as flirting, declaring love, dating, kissing, jealousy, marriage or breakup. Terms like "honey" or "babe" alone are not romance. |
| friendship | Is there friendship between characters in the text? | Friendship, cooperation or support between characters who are not related or romantically involved, such as loyalty, mutual help or teamwork. Slang like "bro" or "buddy" alone is not friendship. |
| family | Are family relationships relevant in the text? | Relationships or situations between relatives (parents, children, siblings, grandparents) that matter to the text, such as caregiving, family disputes or family secrets. A relative only mentioned, or slang like "bro" or "sis", is not family. |
| suspense | Does the text create suspense? | Mystery, tension or anticipation created by uncertainty about what will happen, such as hidden secrets, imminent danger, plot twists or cliffhangers. Events told plainly, with no uncertainty, are not suspense. |
| moral_lesson | Does the text convey an explicit moral lesson? | A message about values or behavior that is stated by a character or narrator, or a punishment or reward explicitly presented as the result of a character's behavior. A lesson that is only implicit or open to interpretation does not count. |
