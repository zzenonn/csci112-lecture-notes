# CSCI 112 Final Exam: Polyglot Persistence Case Study

**Course:** CSCI 112 - Contemporary Databases
**Term:** First Semester, SY 2026-2027
**Format:** Individual, written

Read the case study [Suki Wholesale](Case_Suki_Wholesale.md). Design the
application's persistence layer using **two or more databases**, chosen from the
databases covered in this course:

| Database | Covered in |
|---|---|
| MongoDB | Lectures and labs (modules 03–08) |
| DynamoDB | Lectures and labs (modules 09–11) |
| Apache Cassandra | Final project report (chat history) |
| Neo4j | Final project report (fraud ring detection) |
| Apache CouchDB | Final project report (academic enrollment, offline sync) |
| Redis | Final project report (shopping cart) |
| OpenSearch | Final project report (ecommerce product search) |
| Weaviate | Final project report (course study assistant) |

You decide how many databases to use, which ones, and which access patterns each
one serves. There is no required combination and no single correct answer.
Different designs can earn full marks if the case's access patterns justify
them. A design that uses fewer databases well is better than one that uses
many without reasons.

If anything in the case is unclear or missing, make an assumption and state it
in your design paper. Each assumption must be reasonable for the business and
must not contradict the case.

---

## Table of Contents

- [What the Case Gives You](#what-the-case-gives-you)
- [What to Submit](#what-to-submit)
- [The Design Paper](#the-design-paper)
- [The Appendix](#the-appendix)
- [Format and Rules](#format-and-rules)
- [Grading](#grading)
- [Academic Honesty and GenAI](#academic-honesty-and-genai)

---

## What the Case Gives You

- **Background:** the business, its users, and its volumes.
- **How the business works:** what happens day to day, from the business's point
  of view.
- **Access patterns:** what users and staff need to see and do, how often, and
  how current or exact each result must be.
- **Change request:** new requirements that arrive after launch.
- **Implementation task:** the code you must write and run.

The case describes the business, not the data. Deciding what data the
application must collect, and where each piece lives, is part of your design.

---

## What to Submit

Submit **one ZIP file** to the Final Exam assignment on Canvas. It contains:

1. **A PDF** with two parts, in this order:
   - **Design paper** (graded for its reasoning; page limit applies)
   - **Appendix** (evidence; no page limit)
2. **Your code**, ready to run:
   - a `docker-compose.yml` (or setup instructions) that starts the databases you
     implemented;
   - Python (`.py`) scripts that insert the mock data and perform each step of
     the implementation task;
   - a `requirements.txt`.

Name the ZIP and the PDF inside it the same way:

```
CSCI112-[StudentID]-[LastName]-Final.zip
CSCI112-[StudentID]-[LastName]-Final.pdf
```

---

## The Design Paper

Write in prose. Use headings for the five sections below.

### 1. Access pattern analysis

- Rank the case's access patterns by priority. Use the case's numbers (frequency,
  volume) to explain the ranking.
- Identify which results must be exact and which may be stale or approximate.
- Group the access patterns by the kind of work they need (for example, exact
  writes, key lookups, text search, search by meaning, relationship traversal,
  offline sync, time-ordered reads), and name the ones that pull a single model
  in different directions.
- State any assumption you had to make where the case is unclear or silent.

### 2. Database selection

- For each database you chose, name the access patterns it serves and explain,
  using the case's numbers and how that database works, why it fits them better
  than the other databases you are already running.
- For each database you chose, state the limitation that matters most for this
  case and how your design deals with it.
- For one database you considered and rejected, explain why.
- State the **system of record** for each kind of data (for example, orders,
  credit, catalog, carts, chat). Every other copy is derived from it.

### 3. Data model per database

- For each database, describe its data structures (collections, tables, items,
  keys, indexes, nodes and relationships, mappings, or schemas) and the shape of
  a representative record.
- For each significant decision, name the access pattern it serves and explain
  why, using the case's numbers.
- Explain how each model handles growth.

### 4. Data flow, consistency, and failure

- Trace how a change in a system of record (for example, a price change in AP13,
  or a new order in AP4) reaches every database that holds a copy, and how long
  that takes. Compare that time with each access pattern's staleness limit.
- Explain how AP4 and AP5 stay exact under concurrent requests.
- Explain what happens to the application when each of your databases is slow
  or unavailable, and when a copy fails to update.
- State the access patterns your design makes slow or expensive.

### 5. Change request

- For each change request, explain what changes in each affected database:
  records, indexes, queries, data flow, and existing data.
- If existing data must be migrated or re-indexed, say how and when.

---

## The Appendix

The appendix supports the design paper. Arguments placed only in the appendix
are not graded. Include:

1. **ERD:** the entities and relationships before they are mapped to any
   database.
2. **Architecture diagram:** each database, the access patterns it serves, and
   the direction data flows between them.
3. **Sample records:** one or more representative records per collection,
   table, index, or node and relationship type.
4. **Indexes and keys:** each index or key design, with its field order and the
   access pattern it supports.
5. **Mock data:** what your scripts insert, with record counts per database.
6. **Output:** the actual output from running the code in your ZIP. For writes,
   show the relevant state before and after.

---

## Format and Rules

- **Page limit:** the design paper is at most **four pages**.
- **Formatting:** double-spaced, Times New Roman 12 pt, 1-inch margins.
- Content past the fourth page of the design paper is not graded.
- The appendix does not count toward the page limit.
- **Two or more databases**, all from the table above. Your design paper must
  cover every access pattern, including the ones you do not implement.
- Your implementation must use at least two of the databases in your design,
  including the system of record for orders.
- Run your code on your own machine or VM. Local or free-tier cloud instances
  are both fine.

---

## Grading

The final exam is graded with the rubric below. Each criterion is scored
**0–4**, so the exam is worth **16 points**.

| Criterion | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|
| **Access pattern analysis** | Ranks the case's reads and writes by priority using its numbers. Identifies which results must be exact and which may be stale or approximate. Groups the access patterns by the kind of work they need, names the ones that conflict, and states needed assumptions. | Ranks the main access patterns using the case's numbers, but exactness requirements, grouping, assumptions, or conflicts are incomplete. | Lists the access patterns, but the ranking is missing or not tied to the case's numbers, or a main write or exactness requirement is missed. | Restates the scenario or lists entities without deriving access patterns. | No assessable analysis. |
| **Database selection and data models** | Every access pattern is served. Each database is justified by named access patterns, the case's numbers, and how that database works, and its main limitation for this case is addressed. A rejected alternative is explained. Each data model's significant decisions are tied to the access patterns they serve, and growth is handled. | Every main access pattern is served and most choices are justified, but some justifications are generic, a limitation is not addressed, or a data model decision is unexplained. | A main access pattern is unsupported, or a database is chosen without a reason tied to the case, or a data model cannot serve its access patterns efficiently. | Databases or structures are listed without connecting them to access patterns. | No assessable design. |
| **Data flow, consistency, and change request** | Names the system of record for each kind of data. Traces how changes reach every copy and compares the delay with each staleness limit. Explains how AP4 and AP5 stay exact under concurrency and what happens when a database is slow, down, or out of date. Traces both change requests to each affected database and its existing data. | Systems of record and data flow are clear, but staleness, failure behavior, or the change requests' effects are incomplete. | Data flow is described in general terms, or a copy has no stated way of staying up to date, or a change request is not traced to the design. | Asserts the databases stay in sync without saying how. | No assessable data flow analysis. |
| **Implementation** | Mock data exercises every implemented access pattern. Code performs every step of the implementation task on the proposed design. The output verifies the results, including the concurrency test and before and after state for writes and copies. Keys and indexes match those in the design paper. | Code runs and performs most of the implementation task, but coverage of the access patterns or verification of the output is incomplete. | Code runs basic inserts and queries, but the concurrency test or the change propagation is missing, fails, or its output cannot be checked. | Code is present but does not run or does not match the proposed design. | No code or output. |

### How the rubric is applied

- **Any justified design can earn a 4.** You are graded on whether the case's
  access patterns justify your design, not on whether it matches a reference
  answer.
- **Stated requirements must hold.** If your design breaks a requirement the case
  marks as exact (AP4, AP5, AP6), **Database selection and data models** is
  capped at 2.
- **Every database must earn its place.** A database that serves no access
  pattern better than the databases you already run counts as an unjustified
  choice.
- **Know each database's limits.** If you use a database for work it handles
  poorly (for example, a store that keeps its data in memory as the only copy
  of orders, or approximate search for a result that must be exact), explain
  how your design makes that safe, or it counts as an error.
- **Justifications must be specific to the case.** A justification that would
  apply unchanged to any application counts as generic.
- **Output must be real.** Output that does not come from running the submitted
  code scores 0 for **Implementation**.
- **Assumptions must make sense.** A stated, reasonable assumption is accepted.
  An assumption that contradicts the case, or is unreasonable for the business,
  is treated as an error in the work that depends on it.
- **Each error is counted once**, under the criterion it belongs to.

---

## Academic Honesty and GenAI

The final exam is an **🟠 Amber** deliverable. You may use generative AI, and you
must disclose how you used it.

Place the GenAI Usage Declaration immediately after the department's Certificate
of Authorship (CoA), at the start of the PDF and at the top of each code file.
Follow the format in the course Readme. If you did not use GenAI, keep the CoA
and use the "no GenAI" version of the declaration.

**You own the output.** You are responsible for the accuracy of everything you
submit, including material produced with GenAI. Verify every claim, and run
every query and script you submit.
