# Of Bananas and Strawberries: Unpacking AI Fruit Narratives and Engagement on TikTok

This repository contains the complete prompts used in the submitted article currently under review in WebSci 2027.

The two prompts below are presented as in the paper. The complete prompts, one file per task and category, are in the [`prompts/`](prompts/) folder.

---

## Summary of LLM-based Transcript Analysis Prompts

Model: Qwen3-8B.

**Context.** You will receive the transcript of the audio from a TikTok video associated with one or more of these hashtags: #fruitstory, #aifruit, #fruitdrama, #fruitstories, #aifruitstories, #aifruitstory.

**Shared instructions.** Use only information explicitly stated in the transcript. Do not infer or invent details. Return only a valid JSON object. Handle empty or unintelligible transcripts using the specified fallback value.

**Task-specific instructions.**

1. **Main topic:** Identify the central event or conflict in English (max. 5 words), avoiding generic labels. Output: `main_topic`.
2. **Secondary topic:** Given the main topic, identify a distinct, substantively relevant additional event or theme (max. 5 words). Avoid overlap and incidental mentions. If absent, return *No secondary topic*. Output: `secondary_subject`.
3. **Content tags:** Given a question and category definition, classify the transcript as *yes* or *no*. Output: `answer`.
4. **Potentially inappropriate content:** Given a question and category definition, classify as *yes* or *no*. Positive answers require an exact supporting quote from the transcript. Otherwise, return *No evidence*. Output: `answer`, `evidence`.

**Input.** `{transcript}`; additionally, `{main_topic}` for secondary topic extraction and `{question}`, `{definition}` for classification.

**Complete prompts:**

- Main topic: [`Main_Topic.txt`](prompts/Main_Topic.txt)
- Secondary topic: [`Secondary_Topic.txt`](prompts/Secondary_Topic.txt)
- Content tags (one prompt per tag):
  [`Humor`](prompts/Content_Tag_Humor.txt),
  [`Absurdity`](prompts/Content_Tag_Absurdity.txt),
  [`Conflict`](prompts/Content_Tag_Conflict.txt),
  [`Competition`](prompts/Content_Tag_Competition.txt),
  [`Transformation`](prompts/Content_Tag_Transformation.txt),
  [`Romance`](prompts/Content_Tag_Romance.txt),
  [`Friendship`](prompts/Content_Tag_Friendship.txt),
  [`Family`](prompts/Content_Tag_Family.txt),
  [`Suspense`](prompts/Content_Tag_Suspense.txt),
  [`Moral Lesson`](prompts/Content_Tag_Moral_Lesson.txt)
- Potentially inappropriate content (one prompt per category):
  [`Violence`](prompts/Inappropriate_Content_Violence.txt),
  [`Sex`](prompts/Inappropriate_Content_Sex.txt),
  [`Stigma`](prompts/Inappropriate_Content_Stigma.txt),
  [`Disturbing Content`](prompts/Inappropriate_Content_Disturbing_Content.txt),
  [`Language`](prompts/Inappropriate_Content_Language.txt),
  [`Risky Behaviours`](prompts/Inappropriate_Content_Risky_Behaviours.txt),
  [`Mental Health`](prompts/Inappropriate_Content_Mental_Health.txt),
  [`Death`](prompts/Inappropriate_Content_Death.txt),
  [`Parental Guidance`](prompts/Inappropriate_Content_Parental_Guidance.txt),
  [`Crime`](prompts/Inappropriate_Content_Crime.txt),
  [`Abuse`](prompts/Inappropriate_Content_Abuse.txt),
  [`Sociopolitical`](prompts/Inappropriate_Content_Sociopolitical.txt),
  [`Flashing Lights`](prompts/Inappropriate_Content_Flashing_Lights.txt),
  [`Objects`](prompts/Inappropriate_Content_Objects.txt)

---

## Summary of LLM-based Thematic Aggregation

Model: GPT-6.2-sol-xhigh.

**Context.** We are investigating narrative patterns in AI-generated short-form videos featuring anthropomorphic fruit characters (AI Fruits). Main and secondary topics extracted from video transcripts were grouped into 63 clusters through unsupervised clustering.

**Task.** Organize the 63 clusters into broader, semantically coherent macrothemes that capture the main narrative dimensions of the corpus.

**Grouping guidelines.**

1. Identify each cluster's predominant narrative theme by considering its topics collectively.
2. Group clusters by their underlying thematic meaning rather than superficial similarities in words, characters, settings, or events.
3. Prioritize thematic coherence, interpretability, and a consistent level of abstraction. Avoid overly broad or overly specific macrothemes.
4. Derive macrothemes exclusively from the provided data, without imposing a predefined taxonomy or number of groups. Do not let cluster size influence semantic grouping.
5. Assign each cluster to exactly one macrotheme, without splitting, duplicating, or omitting clusters. Preserve standalone clusters when necessary and flag ambiguous or heterogeneous clusters for human review.

**Input.** `{clusters_data}`, containing each cluster's identifier, size, representative topics, and randomly sampled topics.

**Output.** Return a valid JSON with macrotheme IDs, names, constituent cluster IDs, grouping rationales, and ambiguous assignments, ensuring each cluster is assigned exactly once.

**Complete prompt:** [`Thematic_Aggregation.txt`](prompts/Thematic_Aggregation.txt)

**Input data:** [`data/clusters_input.json`](data/clusters_input.json), the `{clusters_data}` used: for each of the 63 clusters, its identifier, size, 25 representative topics (closest to the centroid) and 25 randomly sampled topics.
