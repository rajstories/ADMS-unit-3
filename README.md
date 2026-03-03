# 📚 Advanced DBMS — Unit 3 Notes
### *Query Processing — Mid Sems Special* 🎯
> **Bhai, ye unit samajhna easy hai agar socho — DBMS ek smart waiter hai jo tumhara order (query) leta hai, best tarike se kitchen (disk) se khana laata hai, aur serve karta hai!** 🍽️

---

# 🗺️ UNIT 3 — Road Map

```
Query Processing
    ├── 1. What is Query Processing?
    ├── 2. General Strategy / Steps of Query Processing
    ├── 3. Query Transformation
    ├── 4. Expected Size Estimation
    ├── 5. Statistics in Estimation
    ├── 6. Query Improvement / Optimization
    ├── 7. View Processing
    └── 8. Query Processor
```

---

# 🍽️ TOPIC 1: Query Processing Kya Hota Hai?

## Simple Definition

**Analogy — Restaurant Order 🍽️:**
> Tum waiter ko bolte ho: **"Mujhe Paneer Butter Masala do, spicy nahi"**
> Waiter ye order:
> 1. **Samjhata hai** (Parser) — Order correct hai?
> 2. **Translate karta hai** (Translator) — Kitchen language mein
> 3. **Best tarika dhundhta hai** (Optimizer) — Kaunse chef se banwaaye, kaun free hai?
> 4. **Execute karta hai** (Executor) — Khana actually banta hai
> 5. **Serve karta hai** — Result tumhare paas!
>
> Yehi Query Processing hai — Tumhari SQL query ko actual data mein convert karna!

**Formal Definition:**
> **Query Processing** refers to the activities involved in extracting data from a database — including translation of high-level queries into low-level operations, optimization, and execution.

---

# 🔄 TOPIC 2: General Strategy / Steps of Query Processing

## Complete Flow Diagram

```
User Query (SQL)
      │
      ▼
┌─────────────┐
│   PARSER    │ ← Syntax check, Validate tables/columns exist
│  & SCANNER  │
└──────┬──────┘
       │ Parse Tree
       ▼
┌─────────────────┐
│  TRANSLATOR /   │ ← SQL → Relational Algebra Expression
│  CONVERTER      │
└──────┬──────────┘
       │ Relational Algebra Expression (Logical Plan)
       ▼
┌─────────────────┐
│   OPTIMIZER     │ ← Find BEST execution plan (cheapest!)
│                 │   Uses statistics, heuristics
└──────┬──────────┘
       │ Execution Plan (Physical Plan)
       ▼
┌─────────────────┐
│   EVALUATOR /   │ ← Actually execute the plan
│   EXECUTOR      │   Access data from disk
└──────┬──────────┘
       │
       ▼
    RESULT ✅
```

---

## Steps Explained One by One

### Step 1: Parsing & Scanning 🔍
> **SQL query ko check karo — sahi hai ya nahi?**

- **Scanner** = Tokens identify karta hai (keywords, identifiers, numbers)
- **Parser** = Grammar check karta hai (syntax correct hai?)
- Tables/columns exist karta hai database mein?

**Analogy:** Teacher tera assignment check karta hai — spelling, grammar, topic sahi hai?

**Example:**
```sql
SELECT name FROM Student WHERE age > 20;
-- Scanner: SELECT, name, FROM, Student, WHERE, age, >, 20
-- Parser: Syntax OK? Table "Student" exist karta hai?
```

**Output:** Parse Tree (tree structure of query)

---

### Step 2: Translation (SQL → Relational Algebra) 🔄
> **SQL ko Relational Algebra expression mein convert karo**

```sql
SELECT name FROM Student WHERE age > 20;
        ↓ Convert karo
π_name (σ_age>20 (Student))
```

**Analogy:** English recipe ko chef ki language (Hindi) mein translate karo

**Output:** Relational Algebra Expression = **Logical Query Plan**

---

### Step 3: Optimization ⚡ (MOST IMPORTANT!)
> **Same result dene wale multiple plans mein se BEST/CHEAPEST dhundho**

- Cost = Disk I/O + CPU time + Memory
- Optimizer stats use karta hai (kitni rows hain, indexes hain?)
- Multiple equivalent expressions mein se best choose karta hai

**Analogy:** Google Maps — same destination ke liye 3 routes dikhata hai, tu shortest choose karta hai! 🗺️

**Output:** **Physical Execution Plan** (how to actually access data)

---

### Step 4: Execution ▶️
> **Plan ko actually run karo, data disk se laao, result do**

**Analogy:** GPS route follow karke actually drive karo — destination pe pahunch jaao!

---

## ✍️ EXAM TEMPLATE — Query Processing Steps

```
Q: Explain the steps/phases of Query Processing.

Ans:
Definition: Query Processing involves steps to translate and execute 
a high-level query (SQL) to retrieve data efficiently.

Steps:
1. Parsing & Scanning
   - Lexical analysis (tokens identify)
   - Syntax validation
   - Semantic check (tables/columns exist?)
   Output: Parse Tree

2. Translation
   - Parse Tree → Relational Algebra Expression
   - Creates Logical Query Plan
   Output: RA Expression

3. Optimization
   - Generates multiple equivalent plans
   - Estimates cost of each plan (I/O, CPU, Memory)
   - Selects minimum cost plan
   Output: Physical Execution Plan

4. Execution/Evaluation
   - Execute the physical plan
   - Access data using chosen algorithms
   Output: Query Result

[Draw the block diagram with arrows]

Conclusion: These steps ensure efficient and correct query execution.
```

---

# 🔀 TOPIC 3: Query Transformation

## Kya Hai Query Transformation?

> **Ek query/expression ko doosre equivalent expression mein badalna** — same result, better performance!

**Analogy — Math ka example:**
> 2 × (3 + 4) = 2×3 + 2×4 = 14
> Dono same answer dete hain! Jo jaldi calculate ho, woh use karo!
> Query transformation mein bhi aise hi equivalent expressions banate hain.

---

## Important Transformation Rules (Equivalence Rules)

### 1️⃣ Selection Cascading (Split SELECT)
> **Ek compound selection ko multiple selections mein toddo**

```
σ_p1 AND p2 (R) ≡ σ_p1 (σ_p2 (R))
```

**Analogy:** "20 se bade aur CS department ke students" =
"Pehle CS students nikalo, phir unme se 20 se bade"

---

### 2️⃣ Selection Commutativity (SELECT order badlo)
> **Selection ka order matter nahi karta**

```
σ_p1 (σ_p2 (R)) ≡ σ_p2 (σ_p1 (R))
```

**Use:** Jis selection se **zyada rows eliminate** ho, usse pehle karo! 💡

---

### 3️⃣ Projection Cascading (Simplify PROJECT)
> **Sirf last projection matter karta hai**

```
π_L1 (π_L2 (R)) ≡ π_L1 (R)  if L1 ⊆ L2
```

---

### 4️⃣ Selection + Cartesian = JOIN (Push Selection Down!)
> **Sabse important transformation!**

```
σ_condition (R × S) ≡ R ⋈_condition S
```

**Ye karo kyunki:** Cartesian product bahut badi table banaata hai → Join se directly useful rows milti hain!

---

### 5️⃣ Push Selection Down (Early Selection)
> **Selection ko JOIN se pehle karo — intermediate results chhote honge!**

```
σ_p (R ⋈ S) ≡ σ_p(R) ⋈ S    (if p involves only R)
```

**Analogy:** 1000 logon ki list mein se pehle filter karo (50 reh gaye), phir unhe doosri list se match karo. Vs 1000 × 1000 = 10 lakh comparisons! 😱

---

### 6️⃣ Push Projection Down
> **Project karo jaldi — unnecessary columns pehle hi hata do**

```
π_L (R ⋈ S) ≡ π_L (π_L1(R) ⋈ π_L2(S))
```

---

### 7️⃣ Join Commutativity & Associativity
```
R ⋈ S ≡ S ⋈ R          (Commutative)
(R ⋈ S) ⋈ T ≡ R ⋈ (S ⋈ T)  (Associative)
```

**Use:** Join order optimize karo — chhoti tables pehle join karo!

---

## ✍️ EXAM TEMPLATE — Query Transformation

```
Q: Explain Query Transformation / Equivalence Rules.

Ans:
Definition: Query Transformation involves converting a query into an 
equivalent form that can be executed more efficiently without 
changing the result.

Key Equivalence Rules:
1. Selection Cascading: σ_p1∧p2(R) ≡ σ_p1(σ_p2(R))
2. Selection Commutativity: Order of selections doesn't matter
3. Pushing Selection Down: Apply selection early to reduce intermediate results
4. Cartesian Product to Join: σ_cond(R×S) ≡ R⋈S
5. Pushing Projection Down: Remove unnecessary columns early
6. Join Commutativity/Associativity: Join order can be rearranged

Goal: Reduce I/O cost and intermediate result size.

[Show before/after example with RA expression]
```

---

# 📏 TOPIC 4: Expected Size Estimation

## Kya Hai Size Estimation?

> **Query execute karne se pehle — result mein kitni rows aayengi, uska ESTIMATE karna**

**Why?** Optimizer ko decide karna hai — konsa plan sasta hai? Size estimate se cost estimate hoti hai!

**Analogy:** Amazon delivery estimate — "3-5 din mein milega" — exact nahi, but planning ke liye kaafi! 📦

---

## Size Formulas — Exam Important!

### For Selection — σ_condition(R)

| Condition Type | Formula | Meaning |
|---------------|---------|---------|
| **Equality** (A = v) | \|R\| / V(R, A) | Total rows / Distinct values of A |
| **Range** (A > v) | \|R\| × (max - v) / (max - min) | Proportional to range |
| **Negation** (NOT p) | \|R\| - \|σ_p(R)\| | Total minus selected |
| **Conjunction** (p1 AND p2) | \|R\| × (s1/\|R\|) × (s2/\|R\|) | Multiply selectivities |
| **Disjunction** (p1 OR p2) | Use inclusion-exclusion | s1 + s2 - s1×s2/\|R\| |

**Key Terms:**
- **\|R\|** = Number of tuples in relation R (cardinality)
- **V(R, A)** = Number of distinct values of attribute A in R

---

### For JOIN — R ⋈ S
```
Expected Size = (|R| × |S|) / max(V(R,A), V(S,A))
```

**Extreme Cases:**
- If no common attributes → Cartesian Product → |R| × |S|
- If common attribute is key → at most |R| or |S| (whichever is smaller join side)

---

### For Projection — π(R)
> Same as |R| (projection doesn't remove rows, only columns)
> Unless duplicates removed — then estimate using V(R, attributes)

---

### For Set Operations
| Operation | Estimated Size |
|-----------|---------------|
| R ∪ S | \|R\| + \|S\| (max, duplicates) |
| R ∩ S | min(\|R\|, \|S\|) |
| R − S | \|R\| |

---

## ✍️ EXAM TEMPLATE — Size Estimation

```
Q: Explain Expected Size Estimation in Query Processing.

Ans:
Definition: Size estimation predicts the number of tuples in the 
result of each operation, used by the optimizer to estimate cost.

Key Notations:
- |R| = cardinality (number of tuples) of R
- V(R,A) = number of distinct values of attribute A in R

Formulas:
1. Selection (equality): |R| / V(R,A)
2. Selection (range): |R| × (max-v)/(max-min)
3. Join: (|R| × |S|) / max(V(R,A), V(S,A))
4. Union: |R| + |S|
5. Intersection: min(|R|, |S|)

Example: [Apply formula to given values]

Importance: Accurate size estimates help optimizer choose the 
cheapest execution plan.
```

---

# 📊 TOPIC 5: Statistics in Estimation

## Database Statistics Kya Hoti Hain?

> **Database apne aap ke baare mein information store karta hai** — ye information optimizer use karta hai!

**Analogy:** Jaise ek doctor patient ki history dekhta hai diagnosis ke liye, optimizer statistics dekhta hai best plan ke liye! 🏥

---

## Types of Statistics

### 1️⃣ Catalog Statistics (System Catalog mein store hoti hain)

| Statistic | Notation | Meaning |
|-----------|----------|---------|
| Tuple count | n_r | Number of tuples in relation r |
| Block count | b_r | Number of disk blocks for r |
| Tuple size | l_r | Size of one tuple (bytes) |
| Blocking factor | f_r | Tuples per block |
| Distinct values | V(r, A) | Distinct values of attribute A |
| Height of index | h_i | Height of B+ tree index |

---

### 2️⃣ Histograms
> **Attribute ke value distribution ka graph**

- **Equiwidth Histogram:** Equal width ranges (0-10, 10-20, 20-30...)
- **Equidepth Histogram:** Equal number of tuples in each bucket

**Use:** Better selectivity estimation — sabhi values equally likely nahi hoti!

---

### 3️⃣ Selectivity Factor (SF)
> **Kitni fraction of tuples condition satisfy karengi**

```
SF = (Expected tuples after selection) / (Total tuples)
```

**Example:**
> Student table mein 1000 students hain, V(Student, Dept) = 10 departments
> SF for dept = CS → 1/10 = 0.1 → Expected = 1000 × 0.1 = 100 students

---

## When Statistics are Updated?
- After major bulk operations
- Periodically (scheduled)
- `ANALYZE` command in PostgreSQL
- `UPDATE STATISTICS` in SQL Server

---

# ⚡ TOPIC 6: Query Improvement / Optimization

## Kya Hai Query Optimization?

> **Same result dene wale multiple plans mein se MINIMUM COST wala plan choose karna**

**Cost = Disk I/O (Main factor) + CPU + Memory + Network**

---

## Approaches to Query Optimization

### 1️⃣ Heuristic (Rule-Based) Optimization
> **Fixed rules follow karo — ye karo, ye mat karo**
> No cost calculation — bas rules!

**Common Heuristics (Rules):**
1. **Perform Selection Early** — Filter rows jaldi karo (zyada rows = zyada cost)
2. **Perform Projection Early** — Unnecessary columns hata do
3. **Most Restrictive Selection First** — Jo condition sabse zyada rows filter kare, woh pehle
4. **Avoid Cartesian Product** — Replace with JOIN wherever possible
5. **Join smallest tables first** — Chhote intermediate results

**Analogy:** Kitchen mein **Standard Recipe follow karo** — bina sochhe, tried and tested!

---

### 2️⃣ Cost-Based Optimization
> **Har possible plan ka cost estimate karo, cheapest choose karo**

**Steps:**
1. Generate all equivalent plans (using transformation rules)
2. Estimate cost of each plan
3. Choose minimum cost plan

**Cost Estimation includes:**
- **Number of disk I/Os** (most expensive!)
- **CPU operations**
- **Memory (buffer) requirements**

**Plan Space:** n tables ke liye → n! possible join orders (factorial!)

**Analogy:** Google Maps — **Calculate ALL routes**, phir shortest select karo! 🗺️

---

### 3️⃣ Semantic Optimization
> **Database constraints use karo query simplify karne ke liye**

Example: `WHERE age >= 0` (age always >= 0) → Remove this condition!

---

## Query Optimization Pipeline

```
SQL Query
   ↓
Logical Plan (RA Expression)
   ↓
Apply Heuristics → Improved Logical Plan
   ↓
Generate Physical Plans (multiple)
   ↓
Cost Estimation for each plan
   ↓
Select Minimum Cost Plan → EXECUTE!
```

---

## ✍️ EXAM TEMPLATE — Query Optimization

```
Q: Explain Query Optimization techniques.

Ans:
Definition: Query optimization is the process of selecting the most 
efficient execution plan for a given query.

Need: Same query can have multiple equivalent execution plans with 
very different costs.

Approaches:

1. Heuristic / Rule-Based:
   - Apply fixed transformation rules
   - Push selections and projections down the tree
   - No cost estimation needed
   - Fast but may not always give optimal plan
   
   Key Rules:
   a) Early selection — reduce rows asap
   b) Early projection — remove unused columns
   c) Replace Cartesian Product with Join
   d) Join smaller relations first

2. Cost-Based:
   - Enumerate possible plans
   - Estimate cost (I/O + CPU + memory)
   - Choose minimum cost plan
   - More accurate but expensive to compute

3. Semantic:
   - Use integrity constraints to simplify queries

[Draw query tree showing before/after optimization]

Conclusion: Optimization significantly reduces query execution time 
by minimizing disk I/O operations.
```

---

# 👁️ TOPIC 7: View Processing

## View Kya Hota Hai?

**Analogy — Camera Filter 📸:**
> Original photo = Base table
> Instagram filter lagake dekho = **View**
> Filter ko save karo, dobara lagao = **View definition save!**
> Filter koi ek photo ka hissa nahi hai — ye ek **virtual representation** hai!

**Formal Definition:**
> A **View** is a virtual table defined by a query. It doesn't physically store data (usually) — data is derived from base tables when view is accessed.

```sql
CREATE VIEW CS_Students AS
SELECT name, age FROM Student WHERE dept = 'CS';
```

---

## Types of Views

### 1️⃣ Virtual Views (Most Common)
> **No physical storage — query run hoti hai on access**

---

### 2️⃣ Materialized Views
> **Result physically store hota hai — pre-computed!**

| | Virtual View | Materialized View |
|--|-------------|------------------|
| **Storage** | No storage | Physical table |
| **Speed** | Slower (compute each time) | Faster (pre-computed) |
| **Freshness** | Always fresh | May be stale (needs refresh) |
| **Use case** | Simple queries | Complex, repeated queries |

---

## View Processing Steps

### When you query a View:

```
Query on View
     ↓
1. VIEW MERGING / EXPANSION
   Replace view name with view definition
   
     ↓
2. QUERY REWRITING
   Merge view query + user query → single query
   
     ↓
3. OPTIMIZATION
   Optimize the merged query normally
   
     ↓
4. EXECUTION
   Execute against base tables
```

**Example:**
```sql
-- View defined as:
CREATE VIEW CS_Students AS
  SELECT name, age FROM Student WHERE dept = 'CS';

-- User query:
SELECT name FROM CS_Students WHERE age > 20;

-- After View Expansion:
SELECT name FROM (SELECT name, age FROM Student WHERE dept='CS') 
WHERE age > 20;

-- After Merging (flattened):
SELECT name FROM Student WHERE dept = 'CS' AND age > 20;
```

---

## View Updatability (Important Concept!)

> **Kya hum View ko UPDATE kar sakte hain?**

**View Updatable hai agar:**
- Single base table se derived ho
- Aggregation (GROUP BY, HAVING) nahi ho
- DISTINCT nahi ho
- Subqueries nahi hon WHERE mein (self-referencing)
- Primary key attributes included hon

**View NOT Updatable agar:**
- Multiple tables se JOIN ho
- Aggregate functions hों (SUM, COUNT, AVG)
- GROUP BY ho
- DISTINCT ho

**Trick:** "Simple single table view = Updatable, Complex multi-table/aggregate = NOT updatable" 

---

## ✍️ EXAM TEMPLATE — View Processing

```
Q: Explain View Processing in DBMS.

Ans:
Definition: A view is a virtual table derived from base tables using 
a stored query. View processing refers to how DBMS handles queries 
on views.

Types of Views:
1. Virtual View — No physical storage, computed on access
2. Materialized View — Physically stored, pre-computed result

View Processing Steps:
1. View Expansion — Replace view name with its definition
2. Query Merging — Combine user query + view query
3. Optimization — Optimize merged query
4. Execution — Execute against base tables

[Show before/after SQL example of view expansion]

View Updatability:
- Updatable: Single table, no aggregation, no DISTINCT
- Not Updatable: JOINs, GROUP BY, DISTINCT, aggregates

Conclusion: Views provide logical data independence and simplify 
complex queries while view processing ensures transparent execution.
```

---

# 🖥️ TOPIC 8: Query Processor

## Query Processor Kya Hai?

> **Wo component jo user ki query leta hai aur execution tak le jaata hai** — basically sab steps ka manager!

**Analogy:** Restaurant Manager — customer ka order leta hai, kitchen ko assign karta hai, track karta hai, food deliver karta hai! 🍽️

---

## Components of Query Processor

```
┌─────────────────────────────────────────────────────┐
│                  QUERY PROCESSOR                     │
│                                                      │
│  ┌───────────┐    ┌───────────┐    ┌──────────────┐ │
│  │  Parser & │ →  │   Query   │ →  │    Query     │ │
│  │  Scanner  │    │ Optimizer │    │   Executor   │ │
│  └───────────┘    └───────────┘    └──────────────┘ │
│        ↑               ↑                 ↓          │
│   SQL Query       Statistics         Results        │
│                    & Catalog                        │
└─────────────────────────────────────────────────────┘
```

### Sub-Components:

| Component | Job |
|-----------|-----|
| **DML Compiler** | DML statements → query plan |
| **DDL Interpreter** | DDL statements → catalog updates |
| **Query Optimizer** | Best execution plan select |
| **Query Evaluator** | Plan execute karo |
| **Buffer Manager** | Memory manage karo |
| **Storage Manager** | Disk access manage karo |

---

## Query Evaluation Engine

> **Query Processor ka woh part jo actual execution karta hai**

**Algorithms used by Evaluator:**

### For Selection:
- **Linear Scan** — Sab rows ek ek check karo
- **Index Scan** — B+ tree index use karo (fast!)
- **Binary Search** — Sorted file mein dhundho

### For JOIN:
- **Nested Loop Join** — Ek table ka har tuple, doosri table se compare
- **Hash Join** — Hash table banao, join karo
- **Sort-Merge Join** — Dono sort karo, phir merge karo

### For Sorting:
- **External Sort-Merge** — Jab data memory mein fit na ho

---

## ✍️ EXAM TEMPLATE — Query Processor

```
Q: Explain the Query Processor and its components.

Ans:
Definition: Query Processor is the component of DBMS that translates 
high-level queries into low-level instructions and executes them.

Main Components:
1. Parser & Scanner
   - Lexical analysis and syntax checking
   - Converts SQL to parse tree

2. Query Optimizer
   - Generates multiple equivalent plans
   - Estimates cost and selects optimal plan

3. Query Evaluator/Executor
   - Executes the chosen plan
   - Uses algorithms: Linear scan, Index scan, Join algorithms

4. Buffer Manager
   - Manages memory buffers for data pages

5. Storage Manager
   - Interface between query processor and disk storage

Algorithms used:
- Selection: Linear scan, Index scan, Binary search
- Join: Nested loop, Hash join, Sort-merge join

[Draw block diagram of query processor]

Conclusion: Query processor acts as the brain of DBMS translating 
user queries into efficient disk operations.
```

---

# 🧠 SUPER MEMORY TRICKS — UNIT 3

## Query Processing Steps — **"PTOE"**
> **P**arser → **T**ranslator → **O**ptimizer → **E**xecutor
> "**P**lease **T**ake **O**ur **E**xams" 😂

## ACID for Optimizer Goals — **"CFS"**
> **C**orrectness + **F**ast + **S**imple
> "**C**hoose **F**astest **S**trategy"

## Heuristic Rules — **"EEJJ"**
> **E**arly Selection, **E**arly Projection, **J**oin instead of Cartesian, **J**oin small tables first
> "**E**veryone **E**ats, **J**ust **J**oin!" 🍽️

## View Types — **"VM"**
> **V**irtual = Virtual only (no storage)
> **M**aterialized = Material hai (physical storage)

## Size Estimation Key Formula:
> **Selection (equality):** |R| / V(R,A) → "**Divide karo by distinct values**"
> **Join:** (|R|×|S|) / max(V(R,A), V(S,A)) → "**Product divide by max distinct**"

## View Updatable Check — **"SAD"**
> **S**ingle table? **A**ggregation nahi? **D**ISTINCT nahi?
> → YES to all → Updatable! ✅

---

# 📌 COMMON EXAM QUESTIONS — UNIT 3

1. **"Explain steps of Query Processing with diagram"** → MOST COMMON ⭐
2. **"What is Query Optimization? Explain heuristic rules"** ⭐
3. **"Explain View Processing with example"**
4. **"What is a Materialized View? Difference from Virtual View"**
5. **"Explain size estimation formulas for Selection and Join"**
6. **"What are equivalence rules in query transformation?"**
7. **"Explain Query Processor and its components"**
8. **"What are statistics used in query optimization?"**

---

# 🔥 MEGA QUICK REVISION CHEAT SHEET

```
QUERY PROCESSING STEPS:
P → T → O → E
Parser → Translator → Optimizer → Executor

QUERY TRANSFORMATION (Equivalence Rules):
1. Selection Cascading: σ_p1∧p2 = σ_p1(σ_p2)
2. Push Selection Down: Apply early!
3. Push Projection Down: Remove columns early!
4. Cartesian → JOIN: σ(R×S) = R⋈S
5. Join is commutative & associative

SIZE ESTIMATION:
- Selection (equality): |R| / V(R,A)
- Selection (range): |R| × (max-v)/(max-min)  
- Join: (|R|×|S|) / max(V(R,A), V(S,A))
- Union: |R| + |S|
- Intersection: min(|R|, |S|)

STATISTICS: n_r, b_r, l_r, f_r, V(r,A), h_i

QUERY OPTIMIZATION:
- Heuristic: Fixed rules, no cost calc → Fast but not optimal
- Cost-based: Enumerate all plans, estimate cost → Optimal but slow
- Key heuristic: Push selection DOWN, avoid Cartesian!

VIEW PROCESSING:
- View = Virtual table (no storage usually)
- Materialized View = Physical storage (pre-computed)
- Processing: Expansion → Merging → Optimize → Execute
- Updatable: Single table + No aggregate + No DISTINCT

QUERY PROCESSOR COMPONENTS:
Parser → Optimizer → Evaluator → Buffer Mgr → Storage Mgr

JOIN ALGORITHMS:
- Nested Loop Join (simple, slow)
- Hash Join (fast for large tables)
- Sort-Merge Join (good for sorted data)
```

---

## 🎯 Last Minute Tips for Unit 3

> 1. **Diagram mandatory** — Query Processing block diagram = easy 3-4 marks
> 2. **Heuristic rules yaad karo** — "Push selection/projection DOWN" = most asked
> 3. **Size formulas** — sirf 2-3 ratta maaro, woh kafi hain
> 4. **View updatability** — SAD trick use karo
> 5. **Virtual vs Materialized View table** — comparison table likhna easy marks!

---

> 💪 **Teen Units Complete! Mid Sems Ready!** 🎉
>
> **Unit 1:** Integrity + EER + Relational Algebra + Normal Forms ✅
> **Unit 2:** Transactions + ACID + Serializability ✅
> **Unit 3:** Query Processing + Optimization + Views ✅
>
