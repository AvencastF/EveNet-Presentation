# Higgs Potential 2026: Foundation Models in HEP

Plenary AI talk, Higgs Potential 2026, IHEP Beijing, 21 December 2026, 14:20 (20 min: about 18 + 2).
Indico: https://indico.ihep.ac.cn/event/29309/contributions/240410/

```bash
npm run dev -- HiggsPotential_2026
npm run build -- HiggsPotential_2026 --base /EveNet-Presentation/HiggsPotential_2026/
npm run export -- HiggsPotential_2026
```

## Design

- Cover and closing: the EveNet graphite foundation scene (`NJUChapterScene`, from IML 2026) with the shared Option C wordmark.
- Content: one dark "Graphite & Gold" system in `styles/hp.css`. It maps onto the token names of the Faculty Application decks
  (`--paper`, `--ink`, `--model-*`, `--task-*`, `--sjtu`), so the ported faculty layouts and components restyle from that one file.
- Layouts `forum` (itemized blocks) and `model` (diagram stage) follow the Faculty decks: part track, title, gold rule, one message per page.
- Scientific figures with white backgrounds sit on a warm plate (`--plate`) instead of being blended into the dark ground.

## Slide map

Part I, foundation models in HEP (slides 2 to 6, about 35% of the time)

1. Cover
2. What is a foundation model? Language models, scientific FMs, agents (`FMMap`)
3. What makes a HEP foundation model: definition and four criteria (`ScratchVsFM`)
4. The HEP literature: two families, per-year counts from the HEP ML Living Review
5. Foundation models on HEP data, 2024 to 2026 (`FMGrowthTree`, data in `data/hepFmLeaves.js`; clicks grow one year each, last click lights the event bough)
6. Where the models sit in an LHC analysis (`DeployChain`)

Part II, EveNet (slides 7 to 18)

7. What our Higgs analyses were asking for (`EveNetReveal`)
8. What the model sees: one collision event
9. Architecture
10. Five task heads: three that read the event, then two generative heads (one slide, five clicks)
11. Pretraining
12. Four tests of one pretrained EveNet
13. Test 1: mass grid search, CMS full simulation
14. Test 2: real collision data, CMS Open Data resonance rediscovery
15. Tests 3 and 4: exotic Higgs decay against SPANet with the auxiliary-head ablation, and top-quark entanglement
16. Lessons for ML in HEP, back to the four criteria
17. Why high-energy physics, and the next step: learning how particles interact with matter (`FieldMoment`, `HepAdvantage`)
18. Summary and outlook
19. Thank you

## Sources

- Faculty Application decks (`~/Personal_Slides/Faculty_Application/SJTU_Seminar_20261216`, `SJTU_Forum_20261220`): components and wording for the EveNet part, numbers previously checked against the paper.
- AI@LHC 2026: flow of Part I; its curated model cards (`data/foundationModels.js`) open when a tree leaf is clicked.
- Tree leaves (`data/hepFmLeaves.js`): 67 papers, HEP ML Living Review FM section plus arXiv/INSPIRE searches to 20 December 2026, each checked against its arXiv record. Left out: general vision-language models fine-tuned on detector images, single-task pretraining, companion papers.
- IML 2026: cover scene, figures, auxiliary-head ablation numbers.
- Slide 4 counts: HEP ML Living Review section "Foundation models, LLMs, agents", coverage frozen 1 June 2026, 79 entries, classified by title by hand (approximate).
