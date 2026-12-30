# Awesome Personalized Intelligence

A reading companion to *A Survey of Personalized Intelligence: From User Modeling to AI Agents*.

This guide traces the development of personalized systems from early user models to AI agents. Ten reading paths connect work across research areas. The topic pages include ranking methods that explain how systems learn from comparisons.

[Reading paths](#reading-paths) · [Papers by topic](#papers-by-topic) · [Offline paper finder](index.html) · [Contributing](CONTRIBUTING.md)

To use the paper finder offline, download the entire repository as a ZIP, extract it and open `index.html` in your browser. Paper links lead to external sources.

## Reading paths

[From ratings to movie posters and tags](#from-ratings-to-movie-posters-and-tags) · [From item retrieval to list construction](#from-item-retrieval-to-list-construction) · [From a candidate ad to a prompt](#from-a-candidate-ad-to-a-prompt) · [Learning from other people](#learning-from-other-people) · [From editing a message to authorizing an action](#from-editing-a-message-to-authorizing-an-action) · [Tailoring language to a person](#tailoring-language-to-a-person) · [Timing an intervention](#timing-an-intervention) · [Selecting informative questions](#selecting-informative-questions) · [Interpreting an observed choice](#interpreting-an-observed-choice) · [Using history in later decisions](#using-history-in-later-decisions)

Maya sees films A and B and clicks A. She later replaces A in a draft invitation with C from her own watchlist. The example is illustrative. Arrows indicate reading order. Short labels such as TIGER link to the same records as the full paper titles on the topic pages. Years refer to the editions listed here. A preprint uses its listed preprint year. Within each topic, papers from the same year are ordered by title.

### From ratings to movie posters and tags

[Getting to Know You (2002)](https://doi.org/10.1145/502716.502737) → [Interactive Collaborative Filtering (2013)](https://doi.org/10.1145/2505515.2505690) → [I-AM-G (2024)](https://aclanthology.org/2024.emnlp-main.1187/) → [PersonaAgent (2026)](https://aclanthology.org/2026.findings-acl.1315/)

An early recommendation task is to select films for a new user to rate. For a given film, I-AM-G personalizes the poster shown to the viewer. PersonaAgent also studies the tags a viewer would assign to the film.

### From item retrieval to list construction

[TIGER (2023)](https://doi.org/10.52202/075280-0452) → [NextGen (2026)](https://doi.org/10.1145/3773078.3831881) → [SAGE (2026)](https://doi.org/10.1145/3773078.3831745)

TIGER retrieves an item by decoding its identifier. NextGen constructs a list one item at a time from an existing pool. If the pool contains only A and B, the ranker cannot show Maya film C. The SAGE title links to the RecSys publication. For the sequence update, see the [authors’ preprint, version 3](https://arxiv.org/pdf/2601.21452v3).

### From a candidate ad to a prompt

[Deep Interest Network (2018)](https://doi.org/10.1145/3219819.3219823) → [TAP-PER (2026)](https://aclanthology.org/2026.findings-emnlp.2100/)

TAP-PER adapts the attention mechanism of DIN. A prompt replaces the candidate ad as the query for weighting earlier interactions. The resulting representation forms a prefix for generation.

### Learning from other people

[GroupLens (1994)](https://doi.org/10.1145/192844.192905) → [CFRAG (2025)](https://doi.org/10.1145/3726302.3730075) → [CoPL (2025)](https://aclanthology.org/2025.emnlp-main.650/)

Agreement on earlier ratings helps identify similar users. In personalized writing, passages from these users can supply examples for a new response.

### From editing a message to authorizing an action

[CoAuthor (2022)](https://doi.org/10.1145/3491102.3502030) → [CIPHER (2024)](https://doi.org/10.52202/079017-4349) → [Standing Instructions (2024)](https://aclanthology.org/2024.findings-naacl.255/) → [Authorization Alignment (2026)](https://arxiv.org/abs/2610.27548v2)

CoAuthor records suggestions and edits. CIPHER uses edits to infer preferences. A standing instruction to keep family invitations short guides the wording. Sending the invitation requires separate permission.

### Tailoring language to a person

[Tailoring Object Descriptions (1988)](https://aclanthology.org/J88-3006/) → [Persona-Based Conversation (2016)](https://aclanthology.org/P16-1094/) → [LaMP (2024)](https://aclanthology.org/2024.acl-long.399/)

TAILOR adapts an explanation to its reader. LaMP’s title generation task uses examples of an author’s writing. Maya’s previous invitations can illustrate her style even if they tell us little about the plot details her family wants to hear.

### Timing an intervention

[Mixed-Initiative Interfaces (1999)](https://doi.org/10.1145/302979.303030) → [Proactive Agent (2025)](https://proceedings.iclr.cc/paper_files/paper/2025/hash/75c37811e830bf029584b1c6fac17726-Abstract-Conference.html) → [Ask Now, Use Later (2026)](https://aclanthology.org/2026.emnlp-main.1505/)

An assistant can ask for information before a task arises. The benefit of the answer depends on its relevance to later requests and the cost of the interruption.

### Selecting informative questions

[Getting to Know You (2002)](https://doi.org/10.1145/502716.502737) → [Constructive Preference Elicitation (2016)](https://mlanthology.org/ijcai/2016/teso2016ijcai-constructive/) → [Learning to Ask (2025)](https://aclanthology.org/2025.emnlp-main.1104/)

A rating can inform several later recommendations. Clarifying the recipients of a particular invitation may resolve only the current request.

### Interpreting an observed choice

[Non-Random Missing Data (2009)](https://doi.org/10.1145/1639714.1639717) → [Recommendations as Treatments (2016)](https://proceedings.mlr.press/v48/schnabel16.html) → [The Engagement-Diversity Connection (2020)](https://doi.org/10.1145/3391403.3399532)

Identify the options a user could see before interpreting a choice. Compare how the papers handle exposure with what the Spotify field experiment can establish about listening behavior.

### Using history in later decisions

[Short- and Long-Term Behavior in Search (2012)](https://doi.org/10.1145/2348283.2348312) → [LongMemEval (2025)](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html) → [Mem2ActBench (2026)](https://aclanthology.org/2026.acl-long.370/)

Search history can change the order of results. Mem2ActBench examines the use of memory in subsequent actions. An assistant can reuse a family meeting time in a calendar query without assuming Maya wants film C again next week.

## Papers by topic

We list 237 papers. Each appears under one primary topic in chronological order. The final topic groups mathematical background on ranking. The reading paths revisit selected papers. Conference papers and their journal extensions can have separate entries. A published paper takes precedence over its preprint. A separate link to an earlier text identifies the source of a specific method description. The collection includes 211 conference or journal records, 24 preprints, one accepted paper linked to its preprint and one conference poster record. These groups describe the linked records.

| Topic | Papers | Focus |
| --- | ---: | --- |
| [Early user models and intelligent assistants](topics/early-user-models-and-intelligent-assistants.md) | 16 | An early document service compared new material with a reader’s profile. Calendar assistants were already learning when a suggestion was worth making. |
| [Learning from sparse preferences](topics/learning-from-sparse-preferences.md) | 16 | Neighborhood models infer preferences from overlapping ratings. Latent factors and graph models extend the comparison to users with little overlap. |
| [Multiple interests and metric learning](topics/multiple-interests-and-metric-learning.md) | 7 | A short list can miss an infrequent interest. These papers change the geometry of retrieval or the comparisons used during training. |
| [Sequences and personalized search](topics/sequences-and-personalized-search.md) | 14 | Search history helps interpret repeated queries. Recent actions can also shift the ranking of the next item. |
| [Elicitation and interactive recommendation](topics/elicitation-and-interactive-recommendation.md) | 14 | An extra rating can improve a recommendation at the cost of interrupting the user. |
| [Generative retrieval and list construction](topics/generative-retrieval-and-list-construction.md) | 9 | A generated identifier still points to a catalog item. Decoding a slate additionally determines which alternatives can be considered together. |
| [Personalized language generation](topics/personalized-language-generation.md) | 17 | Distinguish the writer whose style is modeled from the reader for whom the explanation is intended. |
| [Retrieving and adapting personal context](topics/retrieving-and-adapting-personal-context.md) | 17 | Examples retrieved at inference time and parameters learned from prior writing both shape a personalized response. |
| [Visual and multimodal personalization](topics/visual-and-multimodal-personalization.md) | 8 | Preserving the identity of a pictured subject and predicting the visual preferences of a viewer have different evaluation targets. |
| [Preference learning and alignment](topics/preference-learning-and-alignment.md) | 23 | A common comparison can reveal disagreement. A record of different requests can also reflect different tasks. |
| [Personalized memory](topics/personalized-memory.md) | 26 | A dated record preserves an earlier plan. An updated summary helps an assistant follow the revised plan. |
| [Personalized agents and tool use](topics/personalized-agents-and-tool-use.md) | 17 | A model may choose a tool for a user or simulate the user. Distinguish whose action is evaluated and which state the action changes. |
| [Initiative and delegation](topics/initiative-and-delegation.md) | 14 | A preference for a particular result leaves open whether the assistant should act. These studies examine asking for information and obtaining permission. |
| [Outcomes and evaluation](topics/outcomes-and-evaluation.md) | 19 | A click, a helpful explanation and a successful delegated task provide different evidence about the person receiving assistance. |
| [Related surveys](topics/related-surveys.md) | 10 | Approaches to profiling, recommendation and assistance from neighboring research communities. |
| [Ranking foundations](topics/ranking-foundations.md) | 10 | These studies clarify how ranking objectives weight pairwise errors. They supply mathematical background for the recommendation literature. |
