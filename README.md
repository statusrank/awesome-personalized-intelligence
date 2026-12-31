<h1 align="center">A Survey of Personalized Intelligence<br>From User Modeling to AI Agents</h1>

<p align="center"><strong>237 papers</strong> in 16 categories &nbsp;·&nbsp; 1961–2026</p>

<p align="center"><a href="#key-findings">Key Findings</a> &nbsp;·&nbsp; <a href="#taxonomy-of-personalization-methods">Taxonomy</a> &nbsp;·&nbsp; <a href="#connections-across-methods">Connections</a> &nbsp;·&nbsp; <a href="#publication-index">Index</a> &nbsp;·&nbsp; <a href="#selection-criteria">Criteria</a></p>

**Personalized systems shape the histories from which they learn.**

A recommender selects the films a viewer can compare. A writing assistant may supply most of the words in a message later used to model its author. In both cases, a recurring pattern in the user’s history can originate in the system’s own suggestions.

The survey traces the use of [preference estimates](#user-modeling-and-preference-learning) in [recommendation](#personalized-recommendation) and [generation](#personalized-generation). It also examines the decisions that [personal assistants](#personal-memory-and-ai-agents) can make on a user’s behalf.

## Key Findings

- **An unseen item and an item passed over can leave the same record.** A viewer who selects A from a list containing A and B has made no direct comparison with C. Research on [missing ratings](https://doi.org/10.1145/1639714.1639717) and [exposure in recommendation](https://proceedings.mlr.press/v48/schnabel16.html) explains why treating every unselected item as a negative can distort preference estimates.

- **The same history can represent different interests.** [DIN](https://doi.org/10.1145/3219819.3219823) uses the candidate advertisement to weight past behavior. [TAP-PER](https://aclanthology.org/2026.findings-emnlp.2100/) substitutes the current request for the advertisement and uses the resulting representation as a prefix for generation.

- **An edit can be more informative than the finished text.** If an author changes the film title in an invitation but keeps the only greeting offered, the edit identifies a choice of film. The greeting provides little evidence of a stylistic preference. [CoAuthor](https://doi.org/10.1145/3491102.3502030) records suggestions and revisions. [CIPHER](https://doi.org/10.52202/079017-4349) infers preferences from edits.

- **Predicting a choice does not confer permission to act.** A [standing instruction](https://aclanthology.org/2024.findings-naacl.255/) to keep invitations short guides the wording. The [authority to send](https://arxiv.org/abs/2610.27548v2) an invitation depends on the scope of the user’s instructions.

## Taxonomy of Personalization Methods

| Research area | Categories | Papers |
| --- | ---: | ---: |
| [User Modeling and Preference Learning](#user-modeling-and-preference-learning) | 3 | 55 |
| [Personalized Recommendation](#personalized-recommendation) | 4 | 44 |
| [Personalized Generation](#personalized-generation) | 3 | 42 |
| [Personal Memory and AI Agents](#personal-memory-and-ai-agents) | 3 | 57 |
| [Evaluation and Related Work](#evaluation-and-related-work) | 3 | 39 |
| **Total** | **16** | **237** |

## Connections across Methods

Each row compares a decision across studies. The papers in a row may address different tasks.

| Decision | Representative papers | Technical connection |
| --- | --- | --- |
| Modeling a viewer | [Getting to Know You](https://doi.org/10.1145/502716.502737) · [Interactive Collaborative Filtering](https://doi.org/10.1145/2505515.2505690) · [I-AM-G](https://aclanthology.org/2024.emnlp-main.1187/) · [PersonaAgent](https://aclanthology.org/2026.findings-acl.1315/) | Ratings describe interest in a film. I-AM-G selects a poster for the viewer. PersonaAgent predicts a tag the viewer might assign. |
| Constructing a list | [TIGER](https://doi.org/10.52202/075280-0452) · [NextGen](https://doi.org/10.1145/3773078.3831881) · [SAGE](https://doi.org/10.1145/3773078.3831745) | TIGER decodes item identifiers. NextGen selects from a pool. The SAGE preprint describes a sequence update ([authors’ preprint, v3](https://arxiv.org/pdf/2601.21452v3)). |
| Weighting history | [Deep Interest Network](https://doi.org/10.1145/3219819.3219823) · [TAP-PER](https://aclanthology.org/2026.findings-emnlp.2100/) | The query changes from a candidate ad to a user request. The weighted history moves from click prediction to text generation. |
| Sharing preferences | [GroupLens](https://doi.org/10.1145/192844.192905) · [CFRAG](https://doi.org/10.1145/3726302.3730075) · [CoPL](https://aclanthology.org/2025.emnlp-main.650/) | Readers can share ratings on common articles. Language models can draw on passages from similar users or learn from comparisons of replies. |
| Acting on edits | [CoAuthor](https://doi.org/10.1145/3491102.3502030) · [CIPHER](https://doi.org/10.52202/079017-4349) · [Standing Instructions](https://aclanthology.org/2024.findings-naacl.255/) · [Authorization Alignment](https://arxiv.org/abs/2610.27548v2) | An edit can inform a future draft. A separate instruction determines the actions an agent may take. |
| Adapting language | [Tailoring Object Descriptions](https://aclanthology.org/J88-3006/) · [Persona-Based Conversation](https://aclanthology.org/P16-1094/) · [LaMP](https://aclanthology.org/2024.acl-long.399/) | The relevant personal information depends on the role of the person being modeled, from a reader’s expertise to a speaker’s style. |
| Taking the initiative | [Mixed-Initiative Interfaces](https://doi.org/10.1145/302979.303030) · [Proactive Agent](https://proceedings.iclr.cc/paper_files/paper/2025/hash/75c37811e830bf029584b1c6fac17726-Abstract-Conference.html) · [Ask Now, Use Later](https://aclanthology.org/2026.emnlp-main.1505/) | An interruption has an immediate cost. Its benefit may arise only in a later task. |
| Requesting feedback | [Getting to Know You](https://doi.org/10.1145/502716.502737) · [Constructive Preference Elicitation](https://mlanthology.org/ijcai/2016/teso2016ijcai-constructive/) · [Learning to Ask](https://aclanthology.org/2025.emnlp-main.1104/) | A rating can inform several recommendations. A clarification may resolve a single ambiguous request. |
| Interpreting choice | [Non-Random Missing Data](https://doi.org/10.1145/1639714.1639717) · [Recommendations as Treatments](https://proceedings.mlr.press/v48/schnabel16.html) · [The Engagement-Diversity Connection](https://doi.org/10.1145/3391403.3399532) | The policy that selects items for display also influences the behavior recorded for future learning. |
| Reusing history | [Short- and Long-Term Behavior in Search](https://doi.org/10.1145/2348283.2348312) · [LongMemEval](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html) · [Mem2ActBench](https://aclanthology.org/2026.acl-long.370/) | Earlier activity can influence search rankings. Agents also need to identify the records that still apply to a later action. |

## User Modeling and Preference Learning

A profile can match documents to an individual reader’s interests [(Luhn, 1961)](https://doi.org/10.1002/asi.5090120209). [GroupLens](https://doi.org/10.1145/192844.192905) instead estimates agreement between readers from articles they both rated. For generated text, shared [reward features](https://proceedings.neurips.cc/paper_files/paper/2025/hash/761bc7f095f927e5a5de31ed4154bb45-Abstract-Conference.html) make it possible to compare judgments even if two users see different replies.

| Category | Papers | Focus |
| --- | ---: | --- |
| [Early user models and intelligent assistants](topics/early-user-models-and-intelligent-assistants.md) | 16 | An early document service compared new material with a reader’s profile. Calendar assistants were already learning when a suggestion was worth making. |
| [Learning from sparse preferences](topics/learning-from-sparse-preferences.md) | 16 | Neighborhood models infer preferences from overlapping ratings. Latent factors and graph models extend the comparison to users with little overlap. |
| [Preference learning and alignment](topics/preference-learning-and-alignment.md) | 23 | A common comparison can reveal disagreement. A record of different requests can also reflect different tasks. |

[↑ Back to taxonomy](#taxonomy-of-personalization-methods)

## Personalized Recommendation

Retrieval determines the items available to a ranker. [TIGER](https://doi.org/10.52202/075280-0452) generates an identifier for a catalog item. [NextGen](https://doi.org/10.1145/3773078.3831881) builds a list from a candidate pool. Its joint encoder allows an item to influence its competitors’ scores even if that item never appears in the final list.

| Category | Papers | Focus |
| --- | ---: | --- |
| [Multiple interests and metric learning](topics/multiple-interests-and-metric-learning.md) | 7 | A short list can miss an infrequent interest. These papers change the geometry of retrieval or the comparisons used during training. |
| [Sequences and personalized search](topics/sequences-and-personalized-search.md) | 14 | Search history helps interpret repeated queries. Recent actions can also shift the ranking of the next item. |
| [Elicitation and interactive recommendation](topics/elicitation-and-interactive-recommendation.md) | 14 | An extra rating can improve a recommendation at the cost of interrupting the user. |
| [Generative retrieval and list construction](topics/generative-retrieval-and-list-construction.md) | 9 | A generated identifier still points to a catalog item. Decoding a slate additionally determines which alternatives can be considered together. |

[↑ Back to taxonomy](#taxonomy-of-personalization-methods)

## Personalized Generation

The reader and the writer can have different roles in personalization. [TAILOR](https://aclanthology.org/J88-3006/) adapts an explanation to the reader’s expertise. In the title generation task of [LaMP](https://aclanthology.org/2024.acl-long.399/), earlier papers provide examples of the author’s writing. A model can reproduce the author’s style and still assume too much knowledge on the reader’s part.

| Category | Papers | Focus |
| --- | ---: | --- |
| [Personalized language generation](topics/personalized-language-generation.md) | 17 | Distinguish the writer whose style is modeled from the reader for whom the explanation is intended. |
| [Retrieving and adapting personal context](topics/retrieving-and-adapting-personal-context.md) | 17 | Examples retrieved at inference time and parameters learned from prior writing both shape a personalized response. |
| [Visual and multimodal personalization](topics/visual-and-multimodal-personalization.md) | 8 | Preserving the identity of a pictured subject and predicting the visual preferences of a viewer have different evaluation targets. |

[↑ Back to taxonomy](#taxonomy-of-personalization-methods)

## Personal Memory and AI Agents

A change of plan can make an old appointment useful for explaining a rescheduling decision and obsolete for setting a reminder. [LongMemEval](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html) examines the use of information across conversations. [Mem2ActBench](https://aclanthology.org/2026.acl-long.370/) extends the comparison to actions that depend on memory.

| Category | Papers | Focus |
| --- | ---: | --- |
| [Personalized memory](topics/personalized-memory.md) | 26 | A dated record preserves an earlier plan. An updated summary helps an assistant follow the revised plan. |
| [Personalized agents and tool use](topics/personalized-agents-and-tool-use.md) | 17 | A model may choose a tool for a user or simulate the user. Distinguish whose action is evaluated and which state the action changes. |
| [Initiative and delegation](topics/initiative-and-delegation.md) | 14 | A preference for a particular result leaves open whether the assistant should act. These studies examine asking for information and obtaining permission. |

[↑ Back to taxonomy](#taxonomy-of-personalization-methods)

## Evaluation and Related Work

Evaluation depends on the opportunities a user had to express a preference. The related surveys place these methods in context. The ranking papers provide mathematical background for learning from comparisons.

| Category | Papers | Focus |
| --- | ---: | --- |
| [Outcomes and evaluation](topics/outcomes-and-evaluation.md) | 19 | A click, a helpful explanation and a successful delegated task provide different evidence about the person receiving assistance. |
| [Related surveys](topics/related-surveys.md) | 10 | Approaches to profiling, recommendation and assistance from neighboring research communities. |
| [Ranking foundations](topics/ranking-foundations.md) | 10 | These studies clarify how ranking objectives weight pairwise errors. They supply mathematical background for the recommendation literature. |

[↑ Back to taxonomy](#taxonomy-of-personalization-methods)

## Publication Index

Each paper appears in one category. The year links below open the corresponding section of each category page.

<details>
<summary>Browse papers by year and category</summary>

| Year | Papers | Categories |
| --- | ---: | --- |
| 2026 | 68 | [Generative retrieval and list construction (3)](topics/generative-retrieval-and-list-construction.md#2026) · [Personalized language generation (2)](topics/personalized-language-generation.md#2026) · [Retrieving and adapting personal context (10)](topics/retrieving-and-adapting-personal-context.md#2026) · [Visual and multimodal personalization (1)](topics/visual-and-multimodal-personalization.md#2026) · [Preference learning and alignment (9)](topics/preference-learning-and-alignment.md#2026) · [Personalized memory (14)](topics/personalized-memory.md#2026) · [Personalized agents and tool use (9)](topics/personalized-agents-and-tool-use.md#2026) · [Initiative and delegation (10)](topics/initiative-and-delegation.md#2026) · [Outcomes and evaluation (4)](topics/outcomes-and-evaluation.md#2026) · [Related surveys (4)](topics/related-surveys.md#2026) · [Ranking foundations (2)](topics/ranking-foundations.md#2026) |
| 2025 | 40 | [Sequences and personalized search (1)](topics/sequences-and-personalized-search.md#2025) · [Elicitation and interactive recommendation (1)](topics/elicitation-and-interactive-recommendation.md#2025) · [Generative retrieval and list construction (1)](topics/generative-retrieval-and-list-construction.md#2025) · [Personalized language generation (4)](topics/personalized-language-generation.md#2025) · [Retrieving and adapting personal context (4)](topics/retrieving-and-adapting-personal-context.md#2025) · [Visual and multimodal personalization (4)](topics/visual-and-multimodal-personalization.md#2025) · [Preference learning and alignment (7)](topics/preference-learning-and-alignment.md#2025) · [Personalized memory (7)](topics/personalized-memory.md#2025) · [Personalized agents and tool use (3)](topics/personalized-agents-and-tool-use.md#2025) · [Initiative and delegation (2)](topics/initiative-and-delegation.md#2025) · [Related surveys (5)](topics/related-surveys.md#2025) · [Ranking foundations (1)](topics/ranking-foundations.md#2025) |
| 2024 | 22 | [Multiple interests and metric learning (1)](topics/multiple-interests-and-metric-learning.md#2024) · [Generative retrieval and list construction (1)](topics/generative-retrieval-and-list-construction.md#2024) · [Personalized language generation (2)](topics/personalized-language-generation.md#2024) · [Retrieving and adapting personal context (3)](topics/retrieving-and-adapting-personal-context.md#2024) · [Visual and multimodal personalization (2)](topics/visual-and-multimodal-personalization.md#2024) · [Preference learning and alignment (4)](topics/preference-learning-and-alignment.md#2024) · [Personalized memory (3)](topics/personalized-memory.md#2024) · [Personalized agents and tool use (4)](topics/personalized-agents-and-tool-use.md#2024) · [Initiative and delegation (1)](topics/initiative-and-delegation.md#2024) · [Related surveys (1)](topics/related-surveys.md#2024) |
| 2023 | 16 | [Multiple interests and metric learning (1)](topics/multiple-interests-and-metric-learning.md#2023) · [Generative retrieval and list construction (2)](topics/generative-retrieval-and-list-construction.md#2023) · [Personalized language generation (3)](topics/personalized-language-generation.md#2023) · [Visual and multimodal personalization (1)](topics/visual-and-multimodal-personalization.md#2023) · [Preference learning and alignment (2)](topics/preference-learning-and-alignment.md#2023) · [Personalized memory (1)](topics/personalized-memory.md#2023) · [Outcomes and evaluation (3)](topics/outcomes-and-evaluation.md#2023) · [Ranking foundations (3)](topics/ranking-foundations.md#2023) |
| 2022 | 12 | [Learning from sparse preferences (2)](topics/learning-from-sparse-preferences.md#2022) · [Multiple interests and metric learning (1)](topics/multiple-interests-and-metric-learning.md#2022) · [Generative retrieval and list construction (1)](topics/generative-retrieval-and-list-construction.md#2022) · [Personalized language generation (1)](topics/personalized-language-generation.md#2022) · [Preference learning and alignment (1)](topics/preference-learning-and-alignment.md#2022) · [Personalized memory (1)](topics/personalized-memory.md#2022) · [Outcomes and evaluation (2)](topics/outcomes-and-evaluation.md#2022) · [Ranking foundations (3)](topics/ranking-foundations.md#2022) |
| 2021 | 3 | [Personalized language generation (1)](topics/personalized-language-generation.md#2021) · [Outcomes and evaluation (1)](topics/outcomes-and-evaluation.md#2021) · [Ranking foundations (1)](topics/ranking-foundations.md#2021) |
| 2020 | 5 | [Learning from sparse preferences (1)](topics/learning-from-sparse-preferences.md#2020) · [Multiple interests and metric learning (1)](topics/multiple-interests-and-metric-learning.md#2020) · [Elicitation and interactive recommendation (1)](topics/elicitation-and-interactive-recommendation.md#2020) · [Outcomes and evaluation (2)](topics/outcomes-and-evaluation.md#2020) |
| 2019 | 12 | [Learning from sparse preferences (1)](topics/learning-from-sparse-preferences.md#2019) · [Multiple interests and metric learning (2)](topics/multiple-interests-and-metric-learning.md#2019) · [Sequences and personalized search (2)](topics/sequences-and-personalized-search.md#2019) · [Elicitation and interactive recommendation (2)](topics/elicitation-and-interactive-recommendation.md#2019) · [Personalized language generation (2)](topics/personalized-language-generation.md#2019) · [Personalized agents and tool use (1)](topics/personalized-agents-and-tool-use.md#2019) · [Initiative and delegation (1)](topics/initiative-and-delegation.md#2019) · [Outcomes and evaluation (1)](topics/outcomes-and-evaluation.md#2019) |
| 2018 | 6 | [Sequences and personalized search (3)](topics/sequences-and-personalized-search.md#2018) · [Generative retrieval and list construction (1)](topics/generative-retrieval-and-list-construction.md#2018) · [Personalized language generation (1)](topics/personalized-language-generation.md#2018) · [Outcomes and evaluation (1)](topics/outcomes-and-evaluation.md#2018) |
| 2017 | 4 | [Learning from sparse preferences (2)](topics/learning-from-sparse-preferences.md#2017) · [Multiple interests and metric learning (1)](topics/multiple-interests-and-metric-learning.md#2017) · [Sequences and personalized search (1)](topics/sequences-and-personalized-search.md#2017) |
| 2016 | 5 | [Sequences and personalized search (2)](topics/sequences-and-personalized-search.md#2016) · [Elicitation and interactive recommendation (1)](topics/elicitation-and-interactive-recommendation.md#2016) · [Personalized language generation (1)](topics/personalized-language-generation.md#2016) · [Outcomes and evaluation (1)](topics/outcomes-and-evaluation.md#2016) |
| 2013 | 2 | [Learning from sparse preferences (1)](topics/learning-from-sparse-preferences.md#2013) · [Elicitation and interactive recommendation (1)](topics/elicitation-and-interactive-recommendation.md#2013) |
| 2012 | 2 | [Sequences and personalized search (1)](topics/sequences-and-personalized-search.md#2012) · [Outcomes and evaluation (1)](topics/outcomes-and-evaluation.md#2012) |
| 2011 | 3 | [Early user models and intelligent assistants (1)](topics/early-user-models-and-intelligent-assistants.md#2011) · [Outcomes and evaluation (2)](topics/outcomes-and-evaluation.md#2011) |
| 2010 | 2 | [Sequences and personalized search (1)](topics/sequences-and-personalized-search.md#2010) · [Elicitation and interactive recommendation (1)](topics/elicitation-and-interactive-recommendation.md#2010) |
| 2009 | 3 | [Learning from sparse preferences (2)](topics/learning-from-sparse-preferences.md#2009) · [Sequences and personalized search (1)](topics/sequences-and-personalized-search.md#2009) |
| 2008 | 3 | [Learning from sparse preferences (2)](topics/learning-from-sparse-preferences.md#2008) · [Sequences and personalized search (1)](topics/sequences-and-personalized-search.md#2008) |
| 2007 | 2 | [Sequences and personalized search (1)](topics/sequences-and-personalized-search.md#2007) · [Elicitation and interactive recommendation (1)](topics/elicitation-and-interactive-recommendation.md#2007) |
| 2006 | 2 | [Elicitation and interactive recommendation (1)](topics/elicitation-and-interactive-recommendation.md#2006) · [Outcomes and evaluation (1)](topics/outcomes-and-evaluation.md#2006) |
| 2005 | 3 | [Learning from sparse preferences (1)](topics/learning-from-sparse-preferences.md#2005) · [Elicitation and interactive recommendation (2)](topics/elicitation-and-interactive-recommendation.md#2005) |
| 2004 | 3 | [Early user models and intelligent assistants (1)](topics/early-user-models-and-intelligent-assistants.md#2004) · [Learning from sparse preferences (1)](topics/learning-from-sparse-preferences.md#2004) · [Elicitation and interactive recommendation (1)](topics/elicitation-and-interactive-recommendation.md#2004) |
| 2003 | 2 | [Learning from sparse preferences (1)](topics/learning-from-sparse-preferences.md#2003) · [Elicitation and interactive recommendation (1)](topics/elicitation-and-interactive-recommendation.md#2003) |
| 2002 | 1 | [Elicitation and interactive recommendation (1)](topics/elicitation-and-interactive-recommendation.md#2002) |
| 2001 | 1 | [Learning from sparse preferences (1)](topics/learning-from-sparse-preferences.md#2001) |
| 1999 | 1 | [Early user models and intelligent assistants (1)](topics/early-user-models-and-intelligent-assistants.md#1999) |
| 1998 | 2 | [Early user models and intelligent assistants (1)](topics/early-user-models-and-intelligent-assistants.md#1998) · [Learning from sparse preferences (1)](topics/learning-from-sparse-preferences.md#1998) |
| 1996 | 2 | [Early user models and intelligent assistants (2)](topics/early-user-models-and-intelligent-assistants.md#1996) |
| 1995 | 1 | [Early user models and intelligent assistants (1)](topics/early-user-models-and-intelligent-assistants.md#1995) |
| 1994 | 2 | [Early user models and intelligent assistants (2)](topics/early-user-models-and-intelligent-assistants.md#1994) |
| 1993 | 1 | [Early user models and intelligent assistants (1)](topics/early-user-models-and-intelligent-assistants.md#1993) |
| 1992 | 3 | [Early user models and intelligent assistants (3)](topics/early-user-models-and-intelligent-assistants.md#1992) |
| 1988 | 1 | [Early user models and intelligent assistants (1)](topics/early-user-models-and-intelligent-assistants.md#1988) |
| 1979 | 1 | [Early user models and intelligent assistants (1)](topics/early-user-models-and-intelligent-assistants.md#1979) |
| 1961 | 1 | [Early user models and intelligent assistants (1)](topics/early-user-models-and-intelligent-assistants.md#1961) |

</details>

For offline search, [download the repository](https://github.com/statusrank/awesome-personalized-intelligence/archive/refs/heads/main.zip), extract it and open `index.html` in a browser.

## Selection Criteria

We include studies that explain how systems infer individual preferences or use them to adapt assistance. We also include work on the interpretation of user feedback. The collection lists 10 related surveys and 10 papers on ranking foundations separately from the application categories.

We prefer published versions and list a conference paper and its journal extension separately when they cover distinct contributions. The index includes 211 conference or journal records and 24 preprints. Two records link to conference posters. Author-reported acceptances without an available proceedings entry retain the year of the cited preprint.

[Suggest a correction or a paper](CONTRIBUTING.md) · [↑ Back to taxonomy](#taxonomy-of-personalization-methods)
