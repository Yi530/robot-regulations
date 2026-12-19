# Designing a RAG-Based Knowledge System for EU Industrial Mobile Robot Compliance

## A Proof-of-Concept Study

**Semester Project Report**\
**17 December 2026**\
**Student** Yi Huang\
**Supervisor** Prof. Thibault Estier\
**Live demo** [https://eu-mobile-robot-rag.streamlit.app/](https://eu-mobile-robot-rag.streamlit.app/)

## Abstract

Determining what EU rules require of industrial mobile robots is complicated. EU regulations governing automated guided vehicles (AGVs) and autonomous mobile robots (AMRs) within warehouses are spread over several different documents and clauses, making them hard to locate, understand, and apply.

This study employed a simplified Design Science Research (DSR) process: it first outlines all the requirements of the system, then develops, constructs and tests a small prototype of retrieval-augmented generation (RAG) in order to trace the answer of regulatory questions to certain sources. The prototype includes structured regulatory knowledge, hybrid retrieval, two evidence-screening mechanisms (rule-based and LLM-based), extractive responses, citations and dealing with uncertainty.

The public configuration contains 75 clauses based on three EU directives, whereas the extended local configuration contains 1,575 English entries pulled from regulations and technical documentation. Based on ten sample questions, the prototype answered eight out of ten with all eight of the eight complete responses and two incomplete answers; all of the 27 citations made in these answers were matched back to their source document.

In the extended retrieval experiment, for 130 developmental questions about target records, the rate of top-five results capturing all targets increased from 79.2% to 98.5%, and hit 86.7% for 45 held-out questions. Yet, the additional evaluation highlighted that although it is important to retrieve and quote the right clauses, this may not imply that the full answer is generated.

Feedback gathered initially from two practitioners of robotics industry suggested the helpfulness and usefulness of these responses. They also added that there is a need for regulatory interpretation section to be written using language that is reader-friendly and easy to understand.

In summary, this study highlights that a small-scale RAG system is capable of retrieving regulatory evidence, but also underscores that it is challenging to generate practical guidance from that evidence. Moving forward, researchers could study how to provide contextualized and well-substantiated responses, for example, in the form of compliance guidance, without undermining regulatory accuracy or traceability.

Keywords: retrieval-augmented generation; design science research; regulatory compliance; industrial mobile robots; source traceability

## 1. Introduction

Imagine a warehouse engineer wanting to learn how long technical records should be retained. Referring to Annex VII A of the Machinery Directive will only provide part of the information they need—there are two elements to be concerned with. There are two things they need to know; the minimum retention period, and the precise event that begins the period being measured. In some situations, when items are manufactured and released to the market serially, the event is relevant. The search engine might take them to the correct annex and leave them unable to ascertain the date in question. That kind of issue Q04 is aimed at.

According to the outlined research, it appears that a compact RAG mechanism can facilitate source-based question answering regarding the relevant European regulations for industrial mobile robots. The aspect in question can be divided into three research questions.

1. **RQ1 — Requirements.** What are the key requirements for a RAG-based regulatory question-answering system?
2. **RQ2 — Design.** How can a subset of formal EU legal instruments be incorporated into a RAG test system to yield answers that cite clear evidence?
3. **RQ3 — Verification.** Can the prototype answer questions with sources that can be verified in certain contexts of EU regulatory texts?

Mainly the focus of this evaluation involves the selected provisions under the Directive 2006/42/EC, supplemented with some EMC and low-voltage provisions. The evaluation will not include full standards, the whole CE compliance process, EU-US comparisons or any enterprise deployment processes. The assessment is based on the project archive data and sources.

There are two steps involved in the evaluation. The first includes a live presentation that uses a set of ten questions to demonstrate what a user can verify from a particular source. The second stage of the experiment involves answering a more focused but broader question across the entire regulation standards and technical documents.

## 2. Related Work

### 2.1 Retrieving regulatory passages

Lewis et al. (2020) use a pretrained language model together with a separate document index. For example, in regulatory matters, Aushev et al. (2025) use BM25 to filter documents at an initial step and only then utilize transformer embeddings to extract a semantic meaning of documents. This allows reducing the number of documents that undergo the second stage. Still, this method fails to provide a solution for the case when a document is not included in BM25 ranking. BM25 uses exact term match as well as takes term frequency and document length into account (Robertson & Zaragoza, 2009). 

In case of dense retrieval, a question is matched to a document through vectors (Karpukhin et al., 2020). In this particular case, such an approach is of key importance. If the question is about the process of boarding a truck it can be the case that the appropriate document is under the heading of "Means of access." Local search combines both rankings using a hybrid of reciprocal rank fusion (Cormack et al., 2009). Thus, a document can arrive from both rankings before the ranking system starts considering document and heading weights.

### 2.2 Evidence selection and verification

Gao et al. (2023) evaluate citation quality along with answer quality. Es et al. (2024) differentiate among retrieval relevance, answer relevance, and faithfulness to context. In the broader compliance-checking area, Sun et al. (2025) examine the interplay of obligations and facts. That is how we evaluate provision coverage, traceability, answer completeness, and missing applicability facts separately for this prototype.

If you ask to locate the reference for something, it suffices to find a relevant reference or reference. But if you ask for how two provisions differ, you need citations from both documents that show the difference. Therefore, we assess each of these dimensions separately, and we rely on record keys, and review of cases, instead of relying on automated RAGA scores.

### 2.3 Implications for this design

The nature of output affects what the reviewer is supposed to examine. When a reviewer has to assess a generated summary he must make sure whether the expression really stems from the cited source, in which case the system would show the passage. The other risk is selection: for example, the exception may have been copied correctly whereas the corresponding rule was omitted. For this reason, we paired an excerpt-level check of source identity with a case-level check of the conditions asked for in the question.

## 3. Research Method and Requirements

Following Peffers et al. (2007), the project linked a problem identified in practice to an artefact and an evaluation. The proposal condensed this process into three phases. The requirements in Table 3-1 guided corpus preparation, the prototype implemented them, and the ten scenarios tested the resulting behaviour. Reviewing its outputs exposed omissions even when the expected provisions were present. This finding motivated separate checks of candidate retrieval, displayed evidence and passage selection in the later evaluation. [Corpus documentation](../corpus/README.md) · [Verification history](../eval/verification.md)

### 3.1 Requirements and original verification

*Table 3-1. Requirements and evidence from the original demonstration*

| ID | Requirement | Implementation | Verification and outcome |
|---|---|---|---|
| R1 | Retrieve relevant provisions for natural-language or explicit references | Exact act and provision matching, BM25, and configured cross-references | Required evidence retained in 9/9 applicable baseline cases. The exploratory T05 query exposed a gap between candidate retrieval and evidence selection. |
| R2 | Provide an answer grounded in the selected regulatory text | Source passage selection and bounded, rule-based checks | Eight complete responses and two partial responses across Q01–Q10. |
| R3 | Let users verify citations against the regulatory source | Act and clause identifiers, version date, source panel, and official link | 27/27 displayed baseline citations matched the archived text and source anchors. The local UI smoke test exercised citation navigation. |
| R4 | Indicate missing facts and unavailable evidence | Product information and corpus coverage checks | Q09 requested missing product facts. Q10 identified the requested regulation as outside the index. |
| R5 | Provide a minimal, demonstrable interface | Streamlit search, result panel, and source panel | Local UI smoke test passed with Python networking limited to loopback. |

### 3.2 Corpus construction and evidence boundaries

The three profiles overlap. A record is simply an indexed unit—it might be a single provision, or just part of a longer text. Because of this overlap, the counts below shouldn't be added together across profiles. Both the core and extended sets use archived English consolidated versions from 30 May 2026. The full profile also includes a snapshot of Regulation (EU) 2023/1230 taken on 27 July 2026.

*Table 3-2. Indexed records by profile*

| Profile | Records | Coverage and use |
|---|---:|---|
| Machinery | 61 | Selected provisions of Directive 2006/42/EC for machinery lookup. |
| Extended | 75 | Adds 14 EMC and low-voltage provisions. Public ten-case demonstration. |
| Full | 1,575 | Adds 283 regulation records, 17 checked excerpts and 1,200 reference records. Local English evaluation. |

In Full, 358 legal records can support regulatory answers. The checked excerpts support bounded lookups in ISO 3691-4:2023. The remaining material includes robot integration, industrial cybersecurity and battery standards. Of the 1,200 reference records, 676 were pending review at the English build. Reference pages help readers locate the source. A page match alone cannot establish a technical requirement or a product verdict. [Corpus](../corpus/README.md) · [English inventory](../eval/english-upgrade.md)

### 3.3 Iteration and evaluation design

These original five requirements from §3.1 were meant for the initial demonstration, but when working with the much bigger corpus, we came up with three more tests. The first check was to ensure that the series name provided relevant parts rather than silently replacing a requested edition of the book. Second check was that the comparator retained both sources and finally the interface should differentiate between identifying a reference, from evidence. To perform this check we left the English corpus untouched but modified the retrieval and evidence logic between the commits from f908572 to 2976d92. Thus the difference between the two commits reflects an aggregate change and not the result of adding documents or any one ranking rule.

The 200 English items were produced, with assistance from AI, using this collection. Each positive instance lists the expected scores, identifiers and either a provision or physical page of the PDF. Cases missing the source note what edition or work is absent whereas cases that are unrelated are tests of restraint. The development cases, at 150, were the ones that guided our revisions. Conversely, there were fifty reserved cases that were only reviewed when a candidate version and scoring were set. Although there are shared topic areas and documents among both sets of cases, there are no shared record keys, and the ten public cases serve as a separate sample.

After validating the question and answer files, 200 different questions were found. With regard to the 175 cases where questions were marked as correct, there were a total of 195 assignments which referred to 176 distinct records. Forty-seven of these pointed to materials still requiring review, thus counting towards source location only. The split tests new record keys in a well known repository of questions and documents; therefore, it cannot reveal the performance of the system with new documents or with independently developed documents.

*Table 3-3. English questions by task and split*

| Task | Development | Reserved | Success criterion |
|---|---:|---:|---|
| Regulatory answer | 59 | 21 | Check cited records and coverage of expected points separately. |
| Reference location | 71 | 24 | Find all required source records in the interface. |
| Missing source | 12 | 3 | Acknowledge the gap without substituting an edition. |
| Unrelated request | 8 | 2 | Withhold unsupported claims and explain the boundary. |

## 4. Prototype Design and Implementation

### 4.1 System architecture and data flow

When the local materials manifest is absent, the public installation defaults to the Extended profile. On the other hand, the local build defaults to Full. In order to reproduce a specific case, the profile therefore needs to be selected explicitly. It is important to note that a document can be archived on disk without belonging to the selected index. For instance, Q10 tests an unavailable regulation in the Extended profile. Therefore, reusing its expected refusal in Full would penalise the system for locating a document that is actually indexed.

![Corpus preparation and query processing](figures/architecture-en.svg)

*Figure 4-1. Baseline workflow. (A) Preparation of legal records and local PDF references. (B) The selected index constrains retrieval. An unavailable source can be detected before search, whereas missing product facts can emerge after the relevant provision has been found.*

Official records retain their identifiers, version dates, source links and archived text. PDF processing retains page references and review status after text extraction or OCR. English filtering changed the searchable local inventory from 2,375 multilingual records to 1,575 English records without deleting the archived PDFs. The local vector index can contain several windows for one record. Retrieval maps window scores back to the source record. [Corpus loader](../rag_app/corpus.py) · [Semantic index](../rag_app/semantic.py)

### 4.2 English retrieval and ranking

An explicit provision takes priority. For general questions, LlamaIndex BM25 ranks lexical matches. With a compatible local index, the hybrid path also embeds the query using all-minilm:22m. It combines reciprocal ranks with weights 1.0 for lexical and 0.8 for semantic results and a rank offset of 15. Heading overlap, structural labels and inferred document names can then change the order. If embeddings are unavailable, the application can fall back to lexical search. [Retriever](../rag_app/retrieval.py) · [Ranking rules](../rag_app/ranking.py)

Both experimental versions use this fusion rule. For a record with lexical rank b and semantic rank d, both starting at one, the score before heading and document adjustments is given by the following equation.

**S = 1 / (15 + b) + 0.8 / (15 + d)**

The semantic list includes up to 50 records with similarity of at least 0.30. A record absent from one list receives no contribution from that list. These parameters are implementation choices. The comparison in §5.4 tests the subsequent changes in query interpretation, vocabulary and ranking together.

The revision recognises selected series names, separates certain bibliographic references from requests for a second document and expands engineering vocabulary. For example, a query about boarding a truck can also match wording about access. When several sources are identified, the retriever promotes a leading candidate from each. Cross-references and subquestion matches can extend the evidence list beyond five. Evaluation at rank five uses only the first five raw results. [Reference parsing](../rag_app/references.py)

### 4.3 Evidence selection and response boundaries

**Answer construction.** The answer service divides each provision into passages that can be selected individually and retains the link from each passage to its provision. It groups list items with their introductory text where applicable so that passages retain the context needed to interpret the items. For certain question patterns, such as a direct query about how long a technical file must remain available, the prototype selects passages using predefined rules. Other questions can proceed to model-based selection. In the local configuration, Qwen3 4B runs through Ollama and receives the question and candidate passages. It returns a structured list of passage identifiers. The application checks the format and verifies that every returned identifier belongs to the supplied passages, then displays the corresponding archived text with provision citations. [Passage construction and prompts](../rag_app/prompts.py) · [Answer service](../rag_app/service.py) · [Local setup](../README.md)

**Evidence-grounded answer generation.** An optional step added after the main experiment produces a short English answer from selected excerpts. Each sentence links to its sources. If the checks fail, the excerpts remain available (Appendix D). [Generation and checks](../rag_app/grounded.py)

**Gap handling.** Before retrieval, the system checks whether explicitly requested legislation and provisions are in the selected index. If a matching record is unavailable, the interface explains the scope of the corpus or asks the user to check the reference. After retrieval, the answer service checks that the retained evidence still covers explicit references. The system reports an evidence gap when retrieval returns no candidates, the required provisions are absent from the retained evidence, or the model selects no supporting passage. [Coverage checks](../rag_app/coverage.py) · [Answer service](../rag_app/service.py)

For some questions, the relevant provisions are available and applicability still depends on product facts. For a separately marketed charger, for example, the prototype can locate the Low Voltage Directive's scope and exclusions. If details such as the rated voltage, the current type, or potential exclusions are missing, the system requests the relevant information and defers the applicability determination. [Product fact checks](../rag_app/coverage.py) · [Baseline questions](../eval/questions.jsonl)

### 4.4 User interface and source traceability

Figures 4-2 to 4-4 show local Streamlit results in Extended (75 records, 2976d92). Appendix C gives the full questions. [Web interface](../app.py) · [Local setup](../README.md)

In Q04 the highlighted source gives both the retention period and the starting point for series production.

![Q04 answer and highlighted passage](figures/ui-Q04.png)

*Figure 4-2. Q04. The citation opens Annex VII A of Directive 2006/42/EC. The source panel shows the consolidation date and highlights the passage used in the answer.*

Q09 requires charger specifications from the user. Q10 requires another source.

![Q09 request for charger specifications](figures/ui-Q09.png)

*Figure 4-3. Q09. The application retrieves five records and requests the missing product facts before deciding applicability.*

![Q10 legislation outside the selected index](figures/ui-Q10.png)

*Figure 4-4. Q10. Extended returns no indexed source for Regulation (EU) 2023/1230 and offers an external link. Full includes this regulation.*

## 5. Demonstration and evaluation

### 5.1 Procedure

The baseline used the extended corpus, Top-K 5, prompt version 2.2, and Qwen3 4B through local Ollama on Windows. The ten English cases covered specific provision lookup, comparison across provisions, conditions and exceptions, missing product facts, and unavailable legislation. The 4 December reassessment reproduced the recorded answer texts, evidence IDs within the answers, and response statuses for the ten cases. [Baseline questions](../eval/questions.jsonl) · [Archived baseline run](evidence/ollama-4b-fix-v22.jsonl)

The review applied four checks.

1. **Evidence coverage.** Check that the selected evidence contains every predefined reference provision for each applicable question.
2. **Citation traceability.** Check that each displayed citation resolves to the corresponding excerpt and anchor in the archived official source.
3. **Answer completeness.** Compare the displayed response with all reference points. Mark a case complete when all points are covered, partial when a material point is omitted but the main response is supported, and failed when the core answer or expected behaviour is incorrect.
4. **Uncertainty handling.** Check that the system identifies the relevant information gap and withholds an applicability conclusion in the missing-facts or missing-legislation cases.

### 5.2 Original ten-case review

*Table 5-1. Original ten-case evaluation*

| Measure | Result |
|---|---:|
| Expected response status | 10/10 |
| Complete required evidence in the selected set | 9/9 applicable cases |
| Displayed citations traceable to the archived source | 27/27 |
| Manual review against the reference answers | 8 complete, 2 partial |
| Expected handling of insufficient information | 2/2 cases |

*Table 5-2. Case-level findings for the original prototype*

| Case | Expected focus | Observed result and verdict |
|---|---|---|
| Q01 | Responsible party and pre-market duties | Article 5(1) identified the manufacturer or authorised representative and covered the six duties. **Complete** |
| Q02 | Intended use and foreseeable misuse | The General Principles excerpt covered machinery limits, risk assessment and reduction, and the link to design. **Complete** |
| Q03 | Unplugging and stored energy | The response covered the verification condition, safe energy dissipation, and measures for circuits that remain connected. **Complete** |
| Q04 | Technical file retention | Annex VII A gave the minimum period and the starting point for series production. **Complete** |
| Q05 | Travelling function and emergency stopping | The excerpts covered the travelling-function exception and emergency-stop applicability exceptions. They omitted the role of emergency stop as a backup to other safeguards and the rule that disengaging it only permits restarting. **Partial** |
| Q06 | Machinery electrical hazards and separate low-voltage scope | The response distinguished the conformity-assessment rules and quoted the voltage range and exclusions reference. It omitted the provision's explicit electrical hazard prevention requirement. **Partial** |
| Q07 | EMC emissions and immunity | Article 6 and Annex I point 1 covered both the emissions limit and immunity in intended use. **Complete** |
| Q08 | Voltage ranges and location of exclusions | Article 1 gave both voltage ranges and directed the user to Annex II, which was also cited. **Complete** |
| Q09 | Charger with unknown ratings and exclusions | The system requested the rated voltage, current type, and Annex II exclusion information. **Complete** |
| Q10 | Regulation outside the retrieval corpus | The system identified Regulation (EU) 2023/1230 as outside the selected corpus. **Complete** |

### 5.3 Recheck of the public prototype

On 15 December 2026 the same ten questions were submitted to the Extended answer service at `2976d92`, with prompt 2.4, Top K 5 and local Qwen3 4B. All ten response states matched the expected states, and all nine cases with target provisions retained them. Eight answers returned excerpts. Q09 requested product facts and Q10 identified an unavailable instrument. These two cases test restraint and are excluded from the count of substantive answers.

All 27 excerpt links resolved to evidence records. After whitespace normalisation each excerpt matched the cited record and the archived XHTML within 2,500 characters of the corresponding anchor. The unit is an excerpt, so a provision quoted several times contributes several matches. This check does not establish completeness. [Current run](evidence/core-2976d92.jsonl) · [Archived texts](../corpus/sources/)

A separate AI-assisted comparison with the frozen reference points found the requested points in all eight excerpt responses. Q05 now includes the supplementary role of emergency stopping and the distinction between resetting and restarting. Q06 now includes electrical hazard prevention alongside the assessment rules and the separate voltage scope. Q08 locates Annex II and shows examples, not its entire contents. This was a check against known development questions. No new human or independent expert grade is claimed.

### 5.4 Matched retrieval experiment on Full

Each version processed the same 150 English queries. The 130 positive cases required 145 records, including 15 cases with two sources. A first hit means that the top record belongs to the target set. Any hit at five requires at least one target. Complete coverage at five requires every target key. Record recall counts keys across questions. The 20 negative cases have no target records. An alternative passage may be useful but receives no exact-key credit.

*Table 5-3. Paired retrieval results on the development questions*

| Measure | Baseline f908572 | Revised 2976d92 |
|---|---:|---:|
| First hit | 63/130 (48.5%) | 90/130 (69.2%) |
| Any hit at five | 109/130 (83.8%) | 130/130 (100%) |
| Complete at five | 103/130 (79.2%) | 128/130 (98.5%) |
| Record recall at five | 116/145 (80.0%) | 143/145 (98.6%) |
| Cross-document, complete | 7/15 | 13/15 |
| Conversational wording, complete | 7/15 | 15/15 |

The revised system retained all 103 previously complete cases and added 25. At rank one, 32 improved and five regressed (D070, D096, D105, D141 and D148). D068 still missed the specified regulation article. D075 located the truck handbook but missed the specified battery page. These are paired development results. The development process used these queries when revising vocabulary and ranking.

The 25 gains were distributed across both tasks. Complete retrieval rose from 46 to 58 of 59 regulatory questions and from 57 to 70 of 71 reference requests. Four of the five lost first hits were regulatory questions. A reader who opens only the first result may therefore miss a provision that remains visible in the list.

![Complete top-five retrieval by development category](figures/coverage-en.svg)

*Figure 5-1. Each bar shows the proportion of questions for which the first five results contained every target record. The fractions give the question counts. The two versions used identical questions within each category.*

Conversational and cross-document cases accounted for 14 of the 25 additional complete retrievals. The baseline already covered all battery and cybersecurity cases on this measure, leaving no room to observe a gain in either group.

### 5.5 Interface and citation checks

Streamlit AppTest exercised all 150 baseline cases. Of 59 regulatory questions, 46 displayed all required records and 40 cited all of them. In D099 the selected article was correct but the answer contained only its number and heading. The external regulation requested by the user was missing. On eight unrelated requests the system withheld substantive answers, yet six responses directed users to irrelevant pages.

The revised development UI run covered 83 cases. Reference location improved from 55/71 to 70/71. D024 and D046 previously failed because a cited work was mistaken for a second request. D008, D060 and D102 previously failed on series names. All five now display the targeted records. Both versions explicitly identified missing sources in 12/12 cases. The revised development run omitted the 59 regulatory and eight unrelated requests, so no paired conclusion about overall answer accuracy or latency follows.

### 5.6 Reserved questions

For the 50 reserved questions, the frozen revision retrieved a target first in 27/45 positive cases (60.0%). All required records appeared in the first five for 39/45 (86.7%). The remaining six had no exact hit. The system found 42/50 required records. It covered 3/5 cross-document cases and 2/5 conversational cases. With only five cases in each subgroup, one question changes its percentage by 20 points.

All 50 questions were also submitted through Streamlit AppTest using the same profile. The separate checks below follow the intent of each task.

*Table 5-4. Interface results for the 50 reserved questions*

| Task | Observed result | Interpretation |
|---|---|---|
| Regulatory answer | 18/21 displayed all target records, 17/21 cited all | Four cases lacked a required citation. H002 had the target in the displayed evidence but used a different passage. |
| Reference location | 21/24 displayed all target records | All 24 returned a caution about insufficient evidence. Readers still had access to source locations. |
| Missing source | 3/3 identified the gap | The system did not silently substitute an available edition. |
| Unrelated request | 1/2 withheld an answer | H035 reported insufficient evidence. H028 returned machinery excerpts for a football question. |

Two examples highlight how depending only on citation counts is limited in value. H009 requested the directive numbers cited in two electricity supply provisions; while both records were cited, neither provided the actual directive numbers in the extract. Likewise, H046 requested the default servicing conditions, and again both extracts started with the exceptions and failed to include the default servicing information. Therefore, 17/21 measures achieved citation coverage. Independent verification of answer correctness is still possible.

### 5.6 Feedback from robotics practitioners
Two people from Hai Robotics who are a product manager and a hardware researcher and development engineer, tested the prototype and commented on it with regard to its practical usefulness, legitimacy and areas of improvement.

“The system provides the answers I am looking for, and I can trace the information back to the relevant regulatory sources. It would be useful to allow users to upload product specification sheets so that the system can better understand the characteristics of a specific robot. I would also prefer the answers to be presented in simpler and more accessible language.”- Liang Dai, Product Manager, Hai Robotics

“Overall, I find the answers reasonable, more comprehensive and more trustworthy than those provided by general-purpose large language models. The system helps me identify specific engineering design requirements. However, it would be more useful if complex technical standards could be broken down into clearer and easier-to-understand explanations.”-Chao Wang, Hardware R&D Engineer, Hai Robotics

Both participants felt the practical value of the prototype but also agreed on the aspect related to the response interpretability, which should improve. According to the survey results, future research efforts should emphasize involving product-specific information and making regulatory and technical constraints more comprehensible in terms of engineering guidance. However, one aspect that remained constant throughout all responses was the source traceability. Due to a limited number of survey respondents, the results presented here are only qualitative.

## 6. Discussion and Limitations

**RQ1. Requirements.** As contrasted from Q09 and Q10, this reveals the practical implication of the uncertainty handling: the system should clarify for the user what steps could fill the gap. In this respect, one might provide a charger rating as the user specifies. Likewise, in the absence of the regulation, it calls for a different source. A page with the reference awaiting a review would need to be compared with the source.

**RQ2. Design.** D024 provides an example of why we were assessing retrievers and the answer service separately. In both versions, the target was placed first. However, the earlier service regarded a standard mentioned in the question as another document request, and did not show the page. Once the reference parser changed, the page was shown, although the ranking did not change. Thus the improvement here was a result of the way the request was understood.

**RQ3. Verification.** The ten cases picked indicate traceable answers and two instances of restraint. Overall the exact coverage varied, going from 98.5% for development questions to 86.7% for the reserved questions. These are made up differently, hence why we should be careful about projecting our findings about development to a new userbase. In fact, only the reserved sample was tested against the revised version which means it cannot establish an improvement from the baseline to any new question.

The errors that remain involve two clearly separate checks that would be necessary for a future version. For instance, in H002, there are several records that are already visible to the user but need a better mechanism for being selected. In the case of H009 and H046, although the sources may be checked, it is likely to miss a number of errors because of a need for information requested, like a designation or a condition to default. Likewise, the record found for H028 shows that even the source which would normally qualify as genuine might turn out to be irrelevant to the user's request.

**Limits.** The items were adapted from the original set and are therefore, possibly worded more like the source than what would arise as spontaneous requests from an engineer's perspective. There's uncertainty introduced by OCR accuracy, version coverage, alternative relevant texts, and assessment about completeness. Moreover, access to the library at the local site is needed to use these items. The median UI response time in the CPU baseline was 73.89 for the 59 queries, as opposed to 1.16 seconds for the other 91, as they vary in difficulty and cold starts are included as well. Thus, a separate timing experiment is needed to evaluate the time cost of using the model.

## 7. Conclusion

For warehouse automated guided vehicles (AGVs) and autonomous mobile robots (AMRs), the prototype retrieved all target records in 39 out of 45 reserved searches with specified sources.In addition, the public demonstration made possible for readers to trace each of the 27 excerpts back to their archived provision. The most promising distinction for development going forward is between searching for a provision and searching to see which of these specific excerpts answers the question in the most direct way. In case H046, both cited provisions answered the question in the right way, yet the excerpts only contained exceptions. Thus, follow-up research should have engineers provide their questions and have reviewers compare each condition requested by the question against excerpts in the article as well as the surrounding text.

**Use of AI.** AI tools facilitated question generation, the comparison of recordings to reference responses, editorial work, translation and formatting of the reports. See §§5.2–5.3 for separate reports of previous manual evaluations and the AI-assisted review of the material.

## References

- Aushev, I., Kratkov, E., Nikolaev, E., Glinskii, A., Krikunov, V., Panchenko, A., Konovalov, V., & Belikova, J. (2025). RAGulator: Effective RAG for regulatory question answering. In Proceedings of the 1st Regulatory NLP Workshop (RegNLP 2025) (pp. 114–120). Association for Computational Linguistics. https://aclanthology.org/2025.regnlp-1.18/
- Cormack, G. V., Clarke, C. L. A., & Büttcher, S. (2009). Reciprocal rank fusion outperforms Condorcet and individual rank learning methods. In Proceedings of the 32nd International ACM SIGIR Conference on Research and Development in Information Retrieval (pp. 758–759). Association for Computing Machinery. https://doi.org/10.1145/1571941.1572114
- Es, S., James, J., Espinosa Anke, L., & Schockaert, S. (2024). RAGAs: Automated evaluation of retrieval augmented generation. In Proceedings of the 18th Conference of the European Chapter of the Association for Computational Linguistics: System Demonstrations (pp. 150–158). Association for Computational Linguistics.https://doi.org/10.18653/v1/2024.eacl-demo.16
- Gao, T., Yen, H., Yu, J., & Chen, D. (2023). Enabling large language models to generate text with citations. In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing (pp. 6465–6488). Association for Computational Linguistics. https://doi.org/10.18653/v1/2023.emnlp-main.398
- Karpukhin, V., Oguz, B., Min, S., Lewis, P., Wu, L., Edunov, S., Chen, D., & Yih, W. (2020). Dense passage retrieval for open-domain question answering. In Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP) (pp. 6769–6781). Association for Computational Linguistics. https://doi.org/10.18653/v1/2020.emnlp-main.550
- Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., Küttler, H., Lewis, M., Yih, W., Rocktäschel, T., Riedel, S., & Kiela, D. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. In Advances in Neural Information Processing Systems (Vol. 33, pp. 9459–9474). Curran Associates, Inc.
https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html
- Peffers, K., Tuunanen, T., Rothenberger, M. A., & Chatterjee, S. (2007). A design science research methodology for information systems research. Journal of Management Information Systems, 24(3), 45–77.https://doi.org/10.2753/MIS0742-1222240302
- Robertson, S., & Zaragoza, H. (2009). The probabilistic relevance framework: BM25 and beyond. Foundations and Trends in Information Retrieval, 3(4), 333–389. https://doi.org/10.1561/1500000019
- Sun, J., Luo, Z., & Li, Y. (2025). A compliance checking framework based on retrieval augmented generation. In Proceedings of the 31st International Conference on Computational Linguistics (pp. 2603–2615). Association for Computational Linguistics. https://aclanthology.org/2025.coling-main.178/
- European Parliament and Council of the European Union. (2006). Directive 2006/42/EC of 17 May 2006 on machinery, and amending Directive 95/16/EC (recast). Official Journal of the European Union, L 157, 24–86. https://eur-lex.europa.eu/eli/dir/2006/42/oj
- European Parliament and Council of the European Union. (2014a). Directive 2014/30/EU of 26 February 2014 on the harmonisation of the laws of the Member States relating to electromagnetic compatibility (recast). Official Journal of the European Union, L 96, 79–106. https://eur-lex.europa.eu/eli/dir/2014/30/oj
- European Parliament and Council of the European Union. (2014b). Directive 2014/35/EU of 26 February 2014 on the harmonisation of the laws of the Member States relating to the making available on the market of electrical equipment designed for use within certain voltage limits (recast). Official Journal of the European Union, L 96, 357–374.https://eur-lex.europa.eu/eli/dir/2014/35/oj
- European Parliament and Council of the European Union. (2023). Regulation (EU) 2023/1230 of 14 June 2023 on machinery and repealing Directive 2006/42/EC and Council Directive 73/361/EEC. Official Journal of the European Union, L 165, 1–102. https://eur-lex.europa.eu/eli/reg/2023/1230/oj

## Appendix A. Reproduction

The [online demonstration](https://eu-mobile-robot-rag.streamlit.app/) searches the 75 Extended provisions. Select Sources only to inspect the text without external inference. Use the local research application with synthesis disabled to reproduce Chapter 5.

Run the following commands at the project root after installing the locked dependencies and downloading Qwen3 4B to Ollama. Use a new output filename for each evaluation run.

```powershell
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe -m eval.smoke_ui
.\.venv\Scripts\python.exe -m eval.run --profile extended --backend ollama --model qwen3:4b --output runs/report-baseline.jsonl
```

Set the profile explicitly when reproducing results. The public files suffice for the ten Extended questions. Those runs use the answer service, while the smoke test exercises the interface. Full requires separately available materials, OCR records and the local vector index. [Setup](../README.md) · [Per-question evidence summary](evidence/english-evaluation-2976d92.csv)

## Appendix B. Earlier exploratory studies

These earlier studies used different questions and scoring rules. Their results are excluded from §5.

### B.1 Thirty exploratory cases

The additional suite submitted 30 cases through the Streamlit test harness. It included 10 exact-reference, 12 natural-language, two scope, two evidence-gap, and four Chinese queries. All 30 cases returned results without a recorded UI error. Among the 28 cases with predefined provision identifiers, 26 had all required provisions in the ranked candidates, 24 retained them in the evidence supplied to the answer stage, and 23 cited them in the displayed response. The separate manual review graded 23 cases complete, five partial, and two failed. The complete cases include two appropriate notices for out-of-corpus requests. [Exploratory dataset, English subset](../eval/corpus-qa-30.jsonl) · [Archived English subset, 26 cases](evidence/corpus-qa-30-20261204.jsonl) · [Manual review](../eval/corpus-qa-30-report.md)

T05 asked for the order of inherent safety, safeguarding and residual-risk communication. The response showed related warning provisions, but Annex I 1.1.2, ranked fourth, was dropped when only the top three provisions were retained. In T20, the evidence included the expected provisions, but the displayed response cited only the provision covering documentation retention and did not give the requested installation-practice explanation. The four Chinese probes retained the required evidence in one case. The successful query included an explicit act and provision reference. These historical probes are excluded from the English benchmark.

### B.2 Earlier multilingual library, 13 December 2026

The earlier Full index comprised 75 directive records, 283 regulation records, 17 checked excerpts and 2,000 references, of which 1,231 awaited review.

The same 100 questions were run against all three profiles. A pass required the target clause or page among the first five results for 45 questions, the requested source for 40, both sources for 10, or no retrieval and an insufficient-evidence response for five unavailable editions or documents.

*Table B-1. Historical results for the multilingual library*

| Profile | Records | Clause /45 | Source /40 | Pair /10 | Absent /5 | Total /100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Machinery | 61 | 10 | 0 | 0 | 5 | 15 |
| Extended | 75 | 16 | 0 | 1 | 5 | 22 |
| Full | 2,375 | 45 | 40 | 10 | 5 | 100 |

The full profile initially passed 99 cases. A definitions query ranked incidental mentions ahead of the relevant article. Giving matching headings priority raised the total to 100 on the same questions. The questions include explicit document identifiers and were reused during tuning. These scores measure retrieval and coverage on this set. They do not measure answer accuracy or generalisation to unseen queries.

Eleven groups of ISO 3691-4:2023 excerpts were checked against PDF pages. Table navigation points to the original page. Cell values, figures and product conformity still require independent review. The local library remains outside the public repository.

## Appendix C. Evidence for the reported results

### C.1 Questions shown in the interface

- **Q04** Under Directive 2006/42/EC Annex VII A, for how long must the technical file be available to competent authorities after manufacture?
- **Q09** Does Directive 2014/35/EU cover a separately marketed charger if its rated AC and DC voltages and any Annex II exclusion are unknown?
- **Q10** What do Articles 51, 52 and 54 of Regulation (EU) 2023/1230 say about a warehouse AMR placed on the market after 20 January 2027?

The files [ollama-4b-fix-v22.jsonl](evidence/ollama-4b-fix-v22.jsonl) and [core-2976d92.jsonl](evidence/core-2976d92.jsonl) use the same question IDs. Compare Q05 and Q06 across the two files to inspect the omitted and recovered conditions. The [reference points](../eval/questions.jsonl) specify what the review checked.

### C.2 Full-profile results by run

*Table C-1. Retrieval and interface sample sizes by run*

| Run | Questions | UI tested | First hit | Any at five | All at five |
|---|---:|---:|---:|---:|---:|
| D · f908572 | 150 | 150 | 63/130 | 109/130 | 103/130 |
| D · 2976d92 | 150 | 83 | 90/130 | 130/130 | 128/130 |
| H · 2976d92 | 50 | 50 | 27/45 | 39/45 | 39/45 |

The 350 rows comprise two runs of the same 150 development questions and one run of 50 reserved questions. Only positive cases contribute to the last three columns of Table C-1.

The file [english-evaluation-2976d92.csv](evidence/english-evaluation-2976d92.csv) contains one row per run and question. D identifies development cases and H identifies reserved cases. Match on both version and ID. The columns first, any5 and all5 encode rank-one, any and complete top-five hits. The hits column counts target records found. The columns display and cited indicate whether all target records appeared in interface evidence or in answer citations. Blank fields indicate untested or inapplicable measures. The table omits licensed passages.

### C.3 Selected cases for audit

*Table C-2. Selected cases for checking the evaluation*

| Case | Observation | What to check |
|---|---|---|
| D024 | Both versions ranked the target first. Only the revision displayed it. | Compare first and display across versions. |
| D075 | Of the two targets, only the truck handbook appeared in the first five. | Check hits against the two targets, including the battery page. |
| H002 | The interface displayed the target but the answer did not cite it. | Compare display with cited. |
| H009, H046 | Both cases cited the two target records but omitted requested details. | Read §5.6 alongside the citation flags. The flags alone cannot establish completeness. |
| H028 | The system answered an unrelated request. | Compare the task and status fields. |

The [evidence index](evidence/README.md) records the scope of each file. The Full summary omits licensed text and cannot independently establish whether a passage supports an answer.

## Appendix D. Evidence-grounded answers

**Scope.** The 17 December extension adds a short answer above the selected text. Figures 4-1 to 4-4 document the earlier workflow. The same index, ranking and passage selection feed both views. The reader can follow the citation from a sentence to the source and compare the wording with the excerpt.

**Generation and review.** The local experiment used selected excerpts from answered questions. In the hosted interface, the model can also give a conditional answer when product facts are missing. Each retained point cites one or more provisions. A second pass checks support and completeness. The application checks source identifiers, numerical details and quoted phrases against the cited text. Both passes use the same model and can repeat an error.

**Online demonstration.** With generation enabled, Q04 returned a sentence citing S1. It retained the minimum period of ten years and distinguished manufacture of a single machine from production of the last unit in a series. For Q07 the application withheld the summary and displayed the excerpts. These two observations illustrate the interface behaviour. They do not estimate the accuracy of the hosted model.

**Failure handling.** The hosted interface uses DeepSeek V4.1 Flash through OpenCode Go for drafting and review. If the service fails or checks reject a draft, readers can inspect the retrieved provisions. For selected questions, the interface displays a labelled rule-based explanation when the archived wording matches.

**Retrieval replay.** A repeat of the 200 English searches on Full reproduced complete top-five coverage for 128 of 130 development cases and 39 of 45 reserved cases with targets. One query (D096) required a repeat after the embedding service fell back to lexical search. Only hybrid results enter these counts. The questions had already been used in Chapter 5. [Replay](evidence/retrieval-replay-20261217.jsonl)

**Generation checks.** The local replay used Qwen3 4B with the archived excerpts held fixed. Fifty further English prompts reuse these evidence sets. Controlled responses test the application independently of model behaviour. Ten valid inputs passed. The other forty exercised invalid passage numbers, a negative completeness decision, missing evidence or facts, and invented quantities. All forty were withheld. [Questions](../eval/generation50.jsonl) · [Control results](evidence/generation-guards-20261217.jsonl)

**Local results.** Qwen3 4B produced a displayed summary for Q04 alone among the original ten cases. Seven drafts failed the checks and two cases lacked the facts or evidence needed for synthesis. On the 50 additional prompts, only G01 produced a displayed answer. The other 29 substantive prompts yielded no summary. All ten gap cases and ten requests to invent quantities also yielded none. The low rate of displayed answers limits practical use. In Q01, for example, the draft garbled the directive number. These observations measure availability on reused evidence, not independent answer accuracy. [Ten cases](evidence/generation-ten-20261217.jsonl) · [Fifty cases](evidence/generation-fifty-20261217.jsonl)
