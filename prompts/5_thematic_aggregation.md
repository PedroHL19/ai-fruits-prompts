# Prompt - Thematic Aggregation

**Model:** GPT-6.2-sol-xhigh  
**Used for:** grouping the 63 topic clusters into macrothemes (output: JSON with macrothemes, clusters, rationales and ambiguous assignments).  
**Input data:** [`../data/clusters_input.json`](../data/clusters_input.json), the `{clusters_data}` used: for each of the 63 clusters, its `cluster_id`, `cluster_size`, 25 `representative_topics` (closest to the centroid) and 25 `random_topics`.

## Full prompt

````text
You are an expert in thematic analysis, computational social science, and narrative content analysis. We are searching narrative patterns in AI-generated short-form videos on social media, particularly videos featuring anthropomorphic fruit characters, commonly known as AI Fruits. The spoken content of these videos was analyzed to identify main and secondary narrative topics. These topics were represented using semantic embeddings and grouped into 63 clusters through unsupervised clustering. Your task is to organize the 63 existing clusters into broader, semantically coherent macrothemes that capture the main narrative dimensions of the corpus.

Each input cluster contains its identifier, size, representative topics, and randomly sampled topics.

### Grouping guidelines

1. Identify the central narrative theme of each cluster by considering its topics collectively rather than relying on individual keywords.
2. Group clusters that share a meaningful underlying narrative theme, even when they involve different characters, settings, objects, or specific events.
3. Prioritize thematic coherence and interpretability over lexical similarity.
4. Distinguish between thematic similarity and superficial similarities arising from recurring characters, fruit types, locations, or generic narrative devices.
5. Create macrothemes at a higher level of abstraction than the original clusters, while preserving meaningful distinctions between different narrative themes.
6. Avoid overly broad macrothemes that combine substantially different narrative topics and overly specific macrothemes that merely reproduce individual clusters.
7. Maintain a reasonably consistent level of abstraction across macrothemes.
8. Do not impose a predefined number of macrothemes. Determine the number based on the semantic structure of the clusters.
9. Assign each cluster to exactly one macrotheme based on its predominant thematic meaning. Do not split, duplicate, or omit clusters.
10. Preserve a cluster as a standalone macrotheme when merging it with other clusters would compromise thematic coherence.
11. Flag semantically heterogeneous clusters or ambiguous assignments for subsequent human review rather than forcing an artificial thematic interpretation.
12. Do not use cluster size as evidence of semantic similarity or allow larger clusters to disproportionately influence the grouping.
13. Derive macrothemes exclusively from the provided data. Do not introduce unsupported themes or impose a predefined taxonomy.

### Naming and description guidelines

For each macrotheme:

- Provide a concise, descriptive, and academically appropriate name in English.
- Write a brief description explaining its central narrative focus and semantic boundaries.
- Identify all constituent cluster IDs.
- Provide a brief justification explaining why the constituent clusters belong together.
- Identify any ambiguous cluster assignments that require human review.

### Input

<clusters> {clusters_data} </clusters>

### Output format

Return only a valid JSON object following this structure:

{
  "macrothemes": [
    {
      "macrotheme_id": 1,
      "macrotheme_name": "...",
      "description": "...",
      "cluster_ids": [],
      "grouping_rationale": "...",
      "ambiguous_cluster_ids": []
    }
  ],
  "total_macrothemes": 0,
  "total_assigned_clusters": 63,
  "clusters_requiring_human_review": [
    {
      "cluster_id": 0,
      "reason": "...",
      "alternative_macrothemes": []
    }
  ]
}

Before returning the output, verify that all 63 input clusters have been assigned exactly once, that no cluster IDs have been invented, and that the resulting macrothemes are semantically coherent and sufficiently distinct from one another.
````
