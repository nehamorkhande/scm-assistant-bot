# SCM Assistant Bot — Trinamix Hiring Task (TX-JrAI-003)

## Public Chatbot URL
https://cloud.flowiseai.com/chatbot/8006f12b-0130-4162-8b06-f39ea55e29eb

## Tech Stack
- **LLM:** Groq `llama-3.3-70b-versatile`
- **Embeddings:** Cohere `embed-english-v3.0`
- **Vector Store:** Pinecone (index: `scm-dense`, namespace: `scm-dense`)
- **Framework:** Flowise Cloud

## Data Files
- `SupplyChain_Governance_Policy_v3.2.pdf` — 19 chunks
- `supplier_performance_data.csv` — converted to natural language text files and upserted as supplier knowledge chunks

## Chunk Configurations Tried

### Config 1 (Final)
- Chunk Size: 8000, Overlap: 0
- Result: Facts file upserted as single chunk — best retrieval accuracy

### Config 2
- Chunk Size: 1000, Overlap: 200
- Result: Too many small chunks — retrieval missed key supplier lists

## Sample Questions & Answers

**Q1: Which Tier-3 suppliers have an active disruption flag, and what response level applies per policy?**

There are 24 Tier-3 suppliers with active disruption flags: Archipelago PCB Corp, Bogota Pack Ltda, Bohai Electronics, Buenos Aires Pack, Cerromax Mineria, DaNang Metal Works, Deccan Polymer Mfg, Deltaforge Vietnam, Dravex Components India, Helios Pack Greece, Lima Polymer SA, Longhua Polymer Works, Maghreb Castworks, MeKong Pack Co, Orinoco Pack SAPI, Patagonia Alloys SRL, Plataforma Metales SA, Quetzal Textiles, Sahyadri Alloy Tech, Sibertek Molding, Varna Electronics EAD, Visayas Textile Co, Vistula Pack Sp, and Yucatan Polymer Mfg. For High Risk Tier-3 suppliers with disruption flags, the response level is Level 3 - Activate, as per Policy section 9.

**Q2: Which suppliers qualify for the annual Volume Rebate Program and how many are there?**

There are 5 Tier-1 suppliers that qualify for the Volume Rebate Program: Broken Hill Alloys, Crestline Chemical Supply, Hokkaido Alloy Tech, Munich Alloy Technik, and Nordloom Finland Oy. They qualify based on having an OTD rate of 93% or higher, a Defect Rate below 0.5%, and a Sustainability Score of 85 or higher per Policy section 4.2.

**Q3: Which region has the highest total PO value, and does it breach the concentration limit?**

The APAC region has the highest total spend at $131,620,356.14, which accounts for 42.5% of the total spend of $309,714,455.40. According to Policy section 5.3, the concentration limit is 45%. Since 42.5% is below this limit, it does not breach the concentration limit.

**Q4: Which suppliers are on Supplier Watch List status and what does it restrict?**

There are 9 suppliers on the Supplier Watch List (SWL) status: MeKong Pack Co, Sahyadri Alloy Tech, Lima Polymer SA, Cerromax Mineria, Yucatan Polymer Mfg, Buenos Aires Pack, DaNang Metal Works, Deccan Polymer Mfg, and Varna Electronics EAD. Being on SWL status restricts new PO issuance to 20% of the prior quarter volume per Policy section 3.4.

**Q5: Which product category has the highest average defect rate and does it exceed the Tier-2 limit?**

The product category with the highest average defect rate is Packaging Materials, with an average defect rate of 1.91% across 429 POs. This does not exceed the Tier-2 limit of 2.50% per Policy section 3.2.

## What I Would Improve
1. **Better CSV ingestion** — use a custom ETL pipeline to pre-aggregate supplier metrics before embedding, avoiding chunk size limitations
2. **Structured data retrieval** — add a SQL tool alongside RAG for precise numerical queries
3. **Metadata filtering** — tag chunks by tier, region, and category for more targeted retrieval
4. **Evaluation pipeline** — add automated eval to measure answer accuracy against ground truth
5. **Larger context window** — use a model with higher TPM limits to handle more retrieved chunks