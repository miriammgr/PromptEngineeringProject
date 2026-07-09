# PromptEngineeringProject
Riscrittura di un testo amministrativo con diverse tecniche di prompt engineering

For my "Riscrittura di un testo amministrativo con diverse tecniche di prompt engineering" project (Italian Linguistics II, University of Pisa), I tested three prompt engineering techniques on a real public notice from the Municipality of Pisa:

1. Chain of Thought (zero-shot, "let's think step by step") combined with Cortelazzo's 30 rules for good administrative writing
2. Role Prompting, asking the model to rewrite the text as a teacher addressing 13-year-old students
3. Prompt Chaining, first asking the model to identify the bureaucratic traits of the text, then rewrite it based on those traits

Evaluation combined two methods:
• Automatic readability scoring with READ-IT (lemma coverage of the Vocabolario di Base, usage-frequency bands, GULPEASE index)
• Human evaluation from 4 independent raters (linguistic correctness, clarity, information retention, improvement vs. original), with inter-rater agreement measured via Krippendorff's Alpha

Results: all three techniques showed a consistent pattern. ChatGPT tends to summarize rather than genuinely clarify, dropping details (deadlines, contact info, edge-case instructions) even under explicit "preserve 100% of the information" instructions. Prompt Chaining performed best overall: it preserved the article-by-article structure of the original, retained more information than the other two approaches, and reached the highest rater agreement (α = 0.661), though bureaucratic quirks like "rinvii muti" (silent legal references) persisted across all outputs.
