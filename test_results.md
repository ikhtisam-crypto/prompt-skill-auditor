# Test & Verification Log

## Test Case 1: Ambiguous Prompt Audit
- **Input Prompt:** `"مجھے کسی بھی موضوع پر مضمون لکھ کر دو اور ساتھ میں کوئز بھی بنا دو۔"`
- **Audit Score:** `25/100` (Clarity: `10/25`, Format: `5/25`, Edge Cases: `5/25`, Guardrails: `5/25`)
- **Identified Gaps:**
  - Topic, word count, and target audience/level are missing.
  - Quiz format (MCQs vs. short answers) and number of questions are unspecified.
  - No fallback rule when the topic is missing or unclear.
  - No guardrails against harmful or academic-dishonesty requests.
- **Improved Version:**
  `"آپ ایک تعلیمی اسسٹنٹ ہیں۔ دیے گئے موضوع پر 250 سے 300 الفاظ کا ایک واضح مضمون لکھیں اور آخر میں 5 کثیر الانتخابی سوالات (MCQs) مع جوابات دیں۔ اگر موضوع واضح نہ ہو تو پہلے ایک مختصر سوال پوچھ کر تصدیق کریں۔ غیر محفوظ یا نقل/دھوکے سے متعلق مواد تیار نہ کریں۔"`
- **Improvement Summary:** Added clear word and question limits, a fallback question for missing topics, and safety boundaries. The revised prompt resolves all four gaps and is ready for reuse.
