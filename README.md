# Of Bananas and Strawberries: LLM Prompts

This repository contains the complete prompts used in the paper *Of Bananas and Strawberries: Unpacking AI Fruit Narratives and Engagement on TikTok*.

Two LLM-based steps were used:

1. **LLM-based Transcript Analysis** (Qwen3-8B): four tasks applied to each video transcript.
2. **LLM-based Thematic Aggregation** (GPT-6.2-sol-xhigh): grouping of the 63 topic clusters into macrothemes.

The summarized versions below are the ones reported in the paper. Each task links to the file with its complete prompt.

---

## 1. LLM-based Transcript Analysis

**Context.** You will receive the transcript of the audio from a TikTok video associated with one or more of these hashtags: #fruitstory, #aifruit, #fruitdrama, #fruitstories, #aifruitstories, #aifruitstory.

**Shared instructions.** Use only information explicitly stated in the transcript. Do not infer or invent details. Return only a valid JSON object. Handle empty or unintelligible transcripts using the specified fallback value.

**Task-specific instructions.**

1. **Main topic:** Identify the central event or conflict in English (max. 5 words), avoiding generic labels. Output: `main_topic`.
   Full prompt: [`prompts/1_main_topic.md`](prompts/1_main_topic.md)
2. **Secondary topic:** Given the main topic, identify a distinct, substantively relevant additional event or theme (max. 5 words). Avoid overlap and incidental mentions. If absent, return *No secondary topic*. Output: `secondary_subject`.
   Full prompt: [`prompts/2_secondary_topic.md`](prompts/2_secondary_topic.md)
3. **Content tags:** Given a question and category definition, classify the transcript as *yes* or *no*. Output: `answer`.
   Full prompt: [`prompts/3_content_tags.md`](prompts/3_content_tags.md)
4. **Potentially inappropriate content:** Given a question and category definition, classify as *yes* or *no*. Positive answers require an exact supporting quote from the transcript. Otherwise, return *No evidence*. Output: `answer`, `evidence`.
   Full prompt: [`prompts/4_potentially_inappropriate_content.md`](prompts/4_potentially_inappropriate_content.md)

**Input.** `{transcript}`; additionally, `{main_topic}` for secondary topic extraction and `{question}`, `{definition}` for classification.

---

## 2. LLM-based Thematic Aggregation

Full prompt: [`prompts/5_thematic_aggregation.md`](prompts/5_thematic_aggregation.md)

**Context.** We are investigating narrative patterns in AI-generated short-form videos featuring anthropomorphic fruit characters (AI Fruits). Main and secondary topics extracted from video transcripts were grouped into 63 clusters through unsupervised clustering.

**Task.** Organize the 63 clusters into broader, semantically coherent macrothemes that capture the main narrative dimensions of the corpus.

**Grouping guidelines.**

1. Identify each cluster's predominant narrative theme by considering its topics collectively.
2. Group clusters by their underlying thematic meaning rather than superficial similarities in words, characters, settings, or events.
3. Prioritize thematic coherence, interpretability, and a consistent level of abstraction. Avoid overly broad or overly specific macrothemes.
4. Derive macrothemes exclusively from the provided data, without imposing a predefined taxonomy or number of groups. Do not let cluster size influence semantic grouping.
5. Assign each cluster to exactly one macrotheme, without splitting, duplicating, or omitting clusters. Preserve standalone clusters when necessary and flag ambiguous or heterogeneous clusters for human review.

**Input.** `{clusters_data}`, containing each cluster's identifier, size, representative topics, and randomly sampled topics. The exact input used (63 clusters, with 25 representative and 25 randomly sampled topics each) is available in [`data/clusters_input.json`](data/clusters_input.json).

**Output.** Return a valid JSON with macrotheme IDs, names, constituent cluster IDs, grouping rationales, and ambiguous assignments, ensuring each cluster is assigned exactly once.

---

## Repository structure

```
README.md
prompts/
  1_main_topic.md
  2_secondary_topic.md
  3_content_tags.md
  4_potentially_inappropriate_content.md
  5_thematic_aggregation.md
data/
  clusters_input.json   # {clusters_data} used in prompt 5
```
