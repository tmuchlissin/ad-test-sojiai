## **Airworthiness Directive (AD) Extraction and Evaluation Pipeline**

### **Approach**

The main challenge was extracting **applicability rules** from AD PDFs in an automated, programmatic way. ADs vary in formatting between FAA and EASA, and sections can contain complex conditions such as MSN ranges, required modifications, and exclusions.

1. **PDF Extraction:**
   I used `PyPDFLoader` from LangChain to load and extract the raw text from PDFs. This method is reliable for structured text and avoids manual copy-paste.

2. **Applicability Section Extraction:**
   I use two approach to handle this section:
   - **Regex Parse:** For speed, efficiency and no cost approach, I implemented regex patterns tailored to common FAA and EASA structures. The patterns capture sections like `(c) Applicability` for FAA or `Applicability:` headings for EASA.
   - **LLM Parse:** Because AD formats vary and sometimes include non-standard wording, I used a language model (Anthropic Claude) to extract the section as alternative way if regex failed. This ensures generalization to “unseen” ADs because LLM is work more robust than regex, but expensive.

3. **Structured Parsing:**
   The extracted section is fed into a **Pydantic-based parser** that outputs JSON with fields:
   - `aircraft_models`
   - `msn_ranges`
   - `excluded_modifications`
   - `required_modifications`

   I normalized aircraft names to remove prefixes like “Model” or “Airbus” for consistency.

4. **Evaluation Function:**
   I implemented `evaluate_aircraft(rule, aircraft)` to determine if a given aircraft is affected by a specific AD. It checks:
   - Model compatibility check
   - MSN within ranges (if any)
   - Presence of excluded or required modifications

This design ensures **automation**, with minimal manual intervention, and scalability for new ADs.

---

### **Challenges**

- **Section Variability:** FAA and EASA ADs use different headings and formats. Regex alone failed in some cases, so LLM can be an option was necessary.
- **Multi-line and complex phrasing:** Applicability rules often span multiple lines and include exceptions, requiring careful parsing to avoid misinterpretation.
- **Modifications:** Different ADs specify mods differently (`mod 24591`, `SB A320-57-1089 Rev 04`), requiring normalization and precise matching.
- **Future-proofing:** Ensuring that the pipeline can handle ADs with slightly different wording or additional constraints (MSN ranges, required mods) was challenging.

---

### **Limitations**

- **Regex Sensitivity:** While regex works for the current ADs, it may fail for unseen ADs with unexpected headings or formatting.
- **MSN Ranges:** Current ADs had no explicit MSN ranges; if future ADs include numeric ranges, the pipeline would need additional parsing.
- **Required Modifications:** The current dataset did not include mandatory mods; parsing this reliably for future ADs may need further tuning or LLM assistance.
- **LLM Dependence:** Using a language model ensures flexibility but introduces dependency on API calls, costs, and occasional hallucinations.

**Future Improvements (What I would do differently)**

- **Local LLM Integration:** To reduce API costs and improve data privacy, I would explore using a fine-tuned local model (like Llama 3 or Mistral) specifically trained on aviation documents.
- **Expanded Data Benchmarking:** I would collect a broader dataset of FAA and EASA documents to better understand edge-case formatting differences. This would allow for more rigorous testing of the extraction logic against various layouts and linguistic styles.
- **Intuitive User Interface (UI):** I would develop a web-based dashboard (using Streamlit or FastAPI) where users could simply upload an AD PDF and input an aircraft's details to see a visual compliance report. This would make the tool accessible to non-technical maintenance personnel.

---

### **Trade-offs**

- **LLM vs Pure Regex:**

  I compare two approach Regex and LLM
  - Regex is fast and deterministic but brittle for unseen formatting.
  - LLMs are flexible, handle complex language and exceptions, but are slower and costly.

Why LLM?
"Despite the speed and low cost of Regex, AD documents are often too brittle due to inconsistent formatting. I utilized an LLM for its Semantic Understanding, enabling the pipeline to interpret complex linguistic rules and exceptions that traditional pattern matching might misinterpret or miss entirely."

- **VLM vs Text Extraction:**
  - Visual LLMs (VLMs) could parse scanned PDFs with images, but the provided ADs were digital text PDFs. Using VLMs would be overkill and increase latency/cost. Text extraction was sufficient and more efficient.

---

### **Validation**

I tested the pipeline with the provided verification cases:

| Aircraft                  | FAA AD 2025-23-53 | EASA AD 2025-0254 |
| ------------------------- | ----------------- | ----------------- |
| MD-11F 48400              | ✅ Affected       | ❌ Not applicable |
| A320-214 4500 + mod 24591 | ❌ Not applicable | ❌ Not affected   |
| A320-214 4500             | ❌ Not applicable | ✅ Affected       |

Results matched expectations, confirming that the pipeline correctly extracts rules and evaluates aircraft applicability.

---

### **Conclusion**

This pipeline successfully automates AD applicability extraction and evaluation. It combines **regex for speed** and **LLM for robustness**, produces structured JSON, and can determine whether aircraft are affected. The approach is generalizable for future ADs, with minor enhancements required for explicit MSN ranges or required modifications.

---
