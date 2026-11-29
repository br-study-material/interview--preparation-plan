# Senior Java Developer: Tier-1 Interview Preparation Plan

**Candidate:** Rahul Bhokare | **Experience:** ~7.75 years (Feb 2019 – present)
**Goal:** Senior Java / Backend Engineer role at a top-tier tech company
**Plan length:** 12 weeks | **Start:** Mon, Nov 30, 2026 | **Target interview window:** Jan – Mar 2027
**Time budget:** ~2.5 hrs on weekdays + ~5 hrs on each weekend day ≈ **22–25 hrs/week**

> Use the checkboxes (`- [ ]`) to track progress. Re-evaluate at the end of Weeks 4, 8 and 12.

---

## Table of Contents

1. [Profile Assessment](#1-profile-assessment)
2. [Target Companies & Interview Anatomy](#2-target-companies--interview-anatomy)
3. [12-Week Roadmap at a Glance](#3-12-week-roadmap-at-a-glance)
4. [Daily & Weekly Routine](#4-daily--weekly-routine)
5. [Week-by-Week Detailed Plan](#5-week-by-week-detailed-plan)
6. [Technical Modules: Checklists & Questions](#6-technical-modules-checklists--questions)
7. [Data Structures & Algorithms](#7-data-structures--algorithms)
8. [Low-Level Design (LLD)](#8-low-level-design-lld)
9. [High-Level Design / System Design (HLD)](#9-high-level-design--system-design-hld)
10. [Behavioral Preparation](#10-behavioral-preparation)
11. [Resume Deep-Dive Question Bank](#11-resume-deep-dive-question-bank)
12. [Mock Interview Plan](#12-mock-interview-plan)
13. [Job Search & Application Strategy](#13-job-search--application-strategy)
14. [Offer Evaluation & Negotiation](#14-offer-evaluation--negotiation)
15. [Final Week & Interview-Day Checklist](#15-final-week--interview-day-checklist)
16. [Trackers & Templates](#16-trackers--templates)
17. [Resources](#17-resources)

---

## 1. Profile Assessment

### 1.1 Snapshot

| Area | What your resume shows |
|---|---|
| Total experience | Feb 2019 → present (TCS → LTI → Synechron → Xoriant) |
| Core stack | Java 8/17/21, Spring Boot, Spring MVC, Hibernate/JPA, Kotlin, Quarkus |
| Frontend | React, Redux, Angular, Node.js (secondary skill) |
| Data | PostgreSQL, MongoDB, SQL Server |
| DevOps/Cloud | Docker, Kubernetes, Jenkins, AWS (EC2, S3) |
| Domains | Banking, insurance, telecom, hi-tech |
| Measurable wins | 30% performance gain, 40% faster deployments, 25% faster page load, 20% processing efficiency, test coverage 66% → 98% |

### 1.2 Strengths to Lead With

- **Breadth across the stack.** You can own features from DB to UI, which is valued in product companies.
- **Modern Java exposure.** Java 17 and 21 on a current project is a real edge. Many candidates are stuck on Java 8.
- **Scale signals.** "Millions of transactions/month", "10K+ daily transactions" and "10M+ users" give you system-design talking points.
- **Quality mindset.** The coverage jump from 66% to 98% is a strong story about engineering discipline.
- **Delivery tooling.** Docker, Kubernetes and Jenkins CI/CD experience is relevant to senior roles.
- **Four companies and four domains** show adaptability. Cross-team coordination (onshore/offshore) shows collaboration.

### 1.3 Gaps & Risks (Ranked by Impact on Tier-1 Interviews)

| # | Gap / Risk | Why it matters | Fix (where in this plan) |
|---|---|---|---|
| 1 | **DSA speed under pressure** | Tier-1 loops weigh 2–3 coding rounds heavily; service-company work rarely trains this | Section 7, Weeks 1–12 daily |
| 2 | **System design (HLD) depth** | The senior-level differentiator. The resume lacks explicit design ownership | Section 9, Weeks 5–11 |
| 3 | **Messaging/streaming (Kafka, SQS)** is absent from the resume | Almost every senior backend loop touches async/event-driven design | Section 6.8, Week 4 |
| 4 | **Caching (Redis)** is absent | Core to scale discussions | Section 6.9, Week 4 |
| 5 | **AWS only lists EC2 and S3** | Senior roles expect RDS, SQS/SNS, Lambda, EKS, ALB, CloudWatch, IAM | Section 6.10, Week 6 |
| 6 | **Observability and production ownership** (metrics, tracing, SLOs, on-call) not visible | Seniors are expected to run what they build | Section 6.6 / 6.10 |
| 7 | **Concurrency and JVM tuning** are listed but not evidenced | Frequent deep-dive area for Java seniors | Sections 6.3, 6.4, Weeks 2–3 |
| 8 | **Impact framing**: metrics lack baseline, scope and "how" | Interviewers probe every number | Section 1.4, Section 10 |
| 9 | **Non-CS degree (Electronics)** | Expect OS/networking/CS fundamentals questions | Section 6.14, Week 5 |
| 10 | **Leadership / mentoring signals** are thin | Senior bar includes influence beyond your own tasks | Section 10 |

### 1.4 Resume & Profile Fixes (Do in Week 1; Finalize in Week 5)

**Positioning**
- [ ] Change the headline to **"Senior Software Engineer (Java / Backend)"**, or "Senior Backend Engineer | Java, Spring Boot, Microservices". Tier-1 backend loops treat "full-stack" as a weaker signal. Keep React as a supporting skill.
- [ ] Update "7+ Years" to the actual figure (about 7.5+), or keep it consistent everywhere.

**Summary**
- [ ] Cut the summary from ~7 lines to **3 lines**: what you build, at what scale, and the 2–3 strongest outcomes. Remove the long acronym expansions (e.g. "Representational State Transfer (REST)"); recruiters and ATS recognize REST and CI/CD.

**Bullets: rewrite with Action + Scale + Mechanism + Result**
- Weak: *"Improved system reliability and performance by 30%."*
- Strong template: *"Reduced p95 latency of the job-management API from X ms to Y ms (30%) by [introducing caching / fixing N+1 queries / async processing], serving 10K+ daily transactions."*
- [ ] For every number, be able to answer: *baseline? how measured? what did **you** do vs the team?*
- [ ] Add bullets showing **ownership and design decisions** (why Kubernetes, why this DB schema, what trade-off you made).
- [ ] Add **mentoring / code-review leadership** if true (reviewed N PRs/week, onboarded N engineers, wrote design docs).
- [ ] Add **production incidents** you resolved (root cause → fix → prevention).

**Skills section**
- [ ] Only list what you can defend for 15 minutes in an interview. Trim to Java, Spring Boot, Microservices, Kafka (once learned), PostgreSQL, Redis (once learned), AWS (list the services you actually use), Docker, Kubernetes, CI/CD.
- [ ] Do **not** add Kafka/Redis/AWS services until you have built something with them during this plan (Weeks 4–6). Then add them honestly.
- [ ] Remove generic items (Singleton, Factory, SDLC, "Production Support") from the skills list. Show them through experience instead.

**Details to be ready to explain**
- [ ] Gap between graduation (May 2018) and first job (Feb 2019). Prepare one calm, honest sentence.
- [ ] "10M+ users" at TCS: be ready to explain whether this was the user base of the product, the data volume, or your component's load.
- [ ] Kotlin and Quarkus: be ready to describe exactly what you built and why Quarkus was chosen (startup time, memory, native image).
- [ ] Link a **GitHub project** with a clean README, tests and a Docker setup (see Week 6 capstone).
- [ ] Refresh LinkedIn: same headline, an "About" section with 3 achievements, skills pinned, "Open to Work" visible to recruiters only.

---

## 2. Target Companies & Interview Anatomy

### 2.1 Company Tiers (Apply in Reverse Order: C → B → A)

| Tier | Examples (India-hiring focus) | Notes |
|---|---|---|
| **A: Top tier-1 product / big tech** | Google, Amazon, Microsoft, Meta, Apple, Atlassian, Uber, Adobe, Salesforce, Nvidia, Stripe, LinkedIn | DSA + HLD + behavioral heavy. Java is less central at some (Google/Meta), but Amazon, Microsoft, Uber, Atlassian, LinkedIn and Salesforce use plenty of it |
| **B: Strong product / fintech / unicorns** | Flipkart, PhonePe, Razorpay, CRED, Swiggy, Zomato, Walmart Global Tech, PayPal, Intuit, ServiceNow, VMware/Broadcom, Cisco, Oracle | Heavy Java usage. Good DSA + LLD + HLD |
| **C: Finance-tech tier-1 and quality product firms** | Goldman Sachs, JPMorgan, Morgan Stanley, Barclays, American Express, Visa, Mastercard, Deutsche Bank, Thoughtworks | Java depth, concurrency, DB and design. Your banking background helps |

> **Level calibration (be realistic):** With ~7.75 years, expect targets like Amazon SDE-II (sometimes SDE-III), Microsoft SDE-2/Senior, Uber/Atlassian/Flipkart senior (SDE-2/3, P4–P5), Google L4/L5, and Goldman/JPM VP-level roles. Companies calibrate by interview performance, not years. Verify current level names and ladders on levels.fyi and company career pages. Do not anchor on titles; anchor on scope.

### 2.2 Typical Loop Structure

| Stage | What to expect | Prep emphasis |
|---|---|---|
| Recruiter screen | Background, notice period, compensation expectations, motivation | Crisp 90-second intro; don't state numbers too early |
| Online assessment (OA) | 2–3 DSA problems in 60–120 min (Amazon, Microsoft, many B-tier) | Section 7 |
| Phone/virtual screen | 1 DSA round (45–60 min) | Medium-level speed and clarity |
| Onsite / virtual loop (3–5 rounds) | 2 DSA · 1 HLD · 1 LLD or Java deep-dive · 1 hiring manager/behavioral (Amazon: leadership principles in *every* round plus a bar-raiser) | Sections 7–10 |
| Team match / HR / offer | Compensation, leveling, notice period | Section 14 |

### 2.3 What "Senior" Means in Interviews

| Dimension | Interviewer is looking for |
|---|---|
| Technical depth | You explain *why* (internals, trade-offs), not just *what* |
| Design | You drive the design: clarify requirements, pick trade-offs, quantify, anticipate failure |
| Ownership | You've shipped, operated and improved production systems |
| Influence | Mentoring, design reviews, cross-team collaboration |
| Ambiguity | You structure vague problems without being led |

---

## 3. 12-Week Roadmap at a Glance

| Week | Dates (Mon–Sun) | Theme | Key Deliverables |
|---|---|---|---|
| 1 | Nov 30 – Dec 6 | Baseline, resume fix, DSA foundations (arrays, hashing, two pointers) | Diagnostic mock; resume v1; 20 problems |
| 2 | Dec 7 – Dec 13 | Core Java + Collections + Java 8–21 | 25 problems; core Java notes |
| 3 | Dec 14 – Dec 20 | Concurrency + JVM/GC | Concurrency mini-projects; 25 problems |
| 4 | Dec 21 – Dec 27 | Kafka + Redis + caching | Kafka + Redis mini-project |
| 5 | Dec 28 – Jan 3 | Spring Boot deep dive + DB + CS fundamentals | 25 problems; DB/Spring notes |
| 6 | Jan 4 – Jan 10 | Microservices patterns + AWS + capstone build | Capstone repo on GitHub; **start applications to Tier C** |
| 7 | Jan 11 – Jan 17 | HLD fundamentals + LLD patterns | 3 HLD designs; 3 LLD designs; first real mocks |
| 8 | Jan 18 – Jan 24 | HLD practice + DSA (trees, graphs, heaps) | **Tier B applications + referral requests**; 2 mocks |
| 9 | Jan 25 – Jan 31 | DSA (DP, backtracking) + behavioral stories | Story bank complete; 2 mocks |
| 10 | Feb 1 – Feb 7 | Mixed timed practice, weak-area repair | Tier B interviews begin; 3 mocks |
| 11 | Feb 8 – Feb 14 | Company-specific prep, **Tier A applications** | Company-tagged practice; 3 mocks |
| 12 | Feb 15 – Feb 21 | Polish, simulate full loops, rest | 2 full-loop simulations; offer strategy |

> **Rolling adjustment:** If you get an early Tier-A interview, **delay it** (ask for 2–3 weeks) and use Tier C/B interviews as practice. Interview skill is built by doing real interviews.
> Weeks 3–5 overlap with the year-end holidays. Treat that as a bonus block for deeper study, and don't skip rest days.

---

## 4. Daily & Weekly Routine

### 4.1 Weekday (≈ 2.5 hrs)

| Block | Time | Activity |
|---|---|---|
| Morning | 60–75 min | **DSA:** 2 problems (1 new + 1 revisit/pattern review) |
| Evening | 60 min | **Topic study:** that week's technical module (reading + notes) |
| Evening | 20–30 min | **Active recall:** answer 8–10 questions aloud without notes; record weak ones |

### 4.2 Weekend

| Day | Plan |
|---|---|
| **Saturday (5 hrs)** | 90 min timed DSA set (3 problems, 90 min). 2 hrs system design or LLD (design + write-up). 1 hr hands-on coding project. 30 min review of the week's errors |
| **Sunday (4–5 hrs)** | 90 min mock interview (peer or platform). 90 min weak-area repair. 60 min behavioral story practice. 30 min weekly review + planning next week. **Take at least 2 hrs off** |

### 4.3 Rules That Make This Work

1. **Time-box DSA problems.** Spend up to 25 min on a medium problem. If stuck, study the solution, then re-solve it from scratch **the next day**.
2. **Explain aloud** while solving. Communication is scored.
3. **Write code in plain Java, no IDE assist** (a plain editor or the platform's editor) at least 3 times a week.
4. **Keep an error log**: problem, the mistake, the pattern missed, the date to revisit.
5. **One rest day per week.** Burnout is the top failure mode of 12-week plans.
6. **Spaced repetition:** revisit problems after 1, 7 and 21 days.

---

## 5. Week-by-Week Detailed Plan

### Week 1 (Nov 30 – Dec 6): Baseline & Foundations

**Goals:** know where you stand; fix the resume; build the DSA habit.
- [ ] **Diagnostic:** solve 3 mixed medium problems in 90 minutes. Note time per problem and weak patterns.
- [ ] Resume v1 (Section 1.4). Ask 1–2 trusted seniors to review it.
- [ ] Set up a tracker (Section 16), a Java scratch project for DSA, and a notes repo.
- [ ] **DSA (20 problems):** arrays, strings, hashing (HashMap/HashSet), two pointers, sliding window. Patterns: Two Sum, Group Anagrams, Longest Substring Without Repeating Characters, Container With Most Water, 3Sum, Subarray Sum Equals K, Product of Array Except Self.
- [ ] **Java:** refresh `String` (immutability, pool, `StringBuilder`), `equals`/`hashCode` contract, `Comparable` vs `Comparator`, and the time complexity of each collection.
- [ ] Draft your **90-second introduction** (Section 10.1).
- [ ] Skim **System Design Primer** (overview only).

### Week 2 (Dec 7 – Dec 13): Core Java, Collections, Java 8–21

- [ ] Work through Sections 6.1 and 6.2 fully.
- [ ] **DSA (25 problems):** linked lists, stacks/queues, binary search, intervals. Examples: Reverse Linked List, Detect Cycle, Merge Two Sorted Lists, LRU Cache (implement manually *and* via `LinkedHashMap`), Valid Parentheses, Daily Temperatures (monotonic stack), Search in Rotated Sorted Array, Merge Intervals.
- [ ] **Hands-on:** implement your own `HashMap` (simplified, with chaining), and write a small program using Streams, `Optional`, records, sealed interfaces and switch pattern matching.
- [ ] **Recall:** 40 core Java questions aloud (use the question lists in Section 6).

### Week 3 (Dec 14 – Dec 20): Concurrency & JVM

- [ ] Sections 6.3 and 6.4 fully.
- [ ] **DSA (25 problems):** recursion, trees (traversals, BST, LCA), heaps (Top-K, merge K lists).
- [ ] **Hands-on (must do):**
  - [ ] Implement a thread-safe **bounded blocking queue** (`wait/notify`, then `ReentrantLock + Condition`).
  - [ ] Implement a **producer–consumer** with `BlockingQueue`.
  - [ ] Build a simple **rate limiter** (token bucket) that is thread-safe.
  - [ ] Write a deliberate **deadlock** and diagnose it with `jstack`.
  - [ ] Write a deliberate **memory leak**, capture a heap dump, find it in VisualVM or Eclipse MAT.
  - [ ] Run a small CPU-bound and IO-bound workload with platform threads vs **virtual threads (Java 21)** and compare.
- [ ] Read GC logs for a basic Spring Boot app under load (G1 vs ZGC).

### Week 4 (Dec 21 – Dec 27): Kafka, Redis, Caching *(closes your resume gap)*

- [ ] Sections 6.8 and 6.9.
- [ ] **DSA (20 problems):** graphs (BFS/DFS, islands, topological sort), union-find.
- [ ] **Hands-on mini-project (essential):** a Spring Boot **order service → Kafka → notification/inventory consumer** using Docker Compose (Kafka + Zookeeper/KRaft + Redis + Postgres).
  - [ ] Idempotent consumer with a dedupe key.
  - [ ] Retry with backoff + **dead-letter topic**.
  - [ ] **Cache-aside** with Redis and a TTL, plus cache invalidation on update.
  - [ ] Measure the latency difference with and without the cache.
- [ ] **Checkpoint 1 (Sunday):** a mock DSA interview and a 45-minute concept quiz (core Java + concurrency + Kafka). Rate each area 1–5.

### Week 5 (Dec 28 – Jan 3): Spring Boot, Databases, CS Fundamentals

- [ ] Sections 6.5, 6.7 and 6.14.
- [ ] **DSA (25 problems):** binary search on answer, backtracking (subsets, permutations, combination sum, N-Queens), tries.
- [ ] **Hands-on:**
  - [ ] Reproduce and fix an **N+1 query** problem with JPA (`JOIN FETCH` / `@EntityGraph`).
  - [ ] Demonstrate each **transaction isolation level** anomaly in two PostgreSQL sessions.
  - [ ] Use `EXPLAIN (ANALYZE)` to compare queries before and after adding a composite index.
  - [ ] Demonstrate `@Transactional` self-invocation failure and its fix.
- [ ] Finalize **resume v2** (add Kafka/Redis only if built).

### Week 6 (Jan 4 – Jan 10): Microservices, AWS, Capstone

- [ ] Sections 6.6, 6.10, 6.11, 6.12, 6.13.
- [ ] **DSA (20 problems):** 1-D dynamic programming (climbing stairs, house robber, coin change, LIS, word break).
- [ ] **Capstone project (publish on GitHub):** an **Order & Payment platform** with 3 services (API gateway, order service, payment service), Kafka events, Redis caching, PostgreSQL, Docker Compose, a Kubernetes manifest set (or Helm chart), Spring Security with JWT, Micrometer + Prometheus/Grafana metrics, OpenTelemetry tracing, Resilience4j circuit breaker + retry, **Testcontainers** integration tests, and a README with an architecture diagram and trade-off notes.
- [ ] Deploy the services to AWS (EC2/EKS or ECS) or at least a minikube/kind cluster. Use the free tier cautiously.
- [ ] **Start applications to Tier C** (Section 13) and request referrals.

### Week 7 (Jan 11 – Jan 17): HLD + LLD Foundations

- [ ] Sections 8 and 9 start.
- [ ] **HLD (3 designs, each 45 min + 30 min review):** URL shortener, rate limiter, notification system.
- [ ] **LLD (3 designs, coded in Java):** parking lot, LRU cache (production quality), logger/pub-sub.
- [ ] **DSA (20 problems):** 2-D DP, intervals, greedy mix.
- [ ] **First real mocks:** 1 DSA mock + 1 HLD mock with a peer or a platform.

### Week 8 (Jan 18 – Jan 24): HLD Practice + DSA Mix

- [ ] **HLD (3 designs):** news feed, chat system, payment/wallet system (use your banking/invoicing background).
- [ ] **LLD (2 designs):** BookMyShow, Splitwise.
- [ ] **DSA (20 problems):** mixed timed sets; focus on error-log weak patterns.
- [ ] **Applications to Tier B** with referrals. Update the tracker.
- [ ] 2 mocks (1 DSA, 1 HLD).

### Week 9 (Jan 25 – Jan 31): Behavioral + Advanced DSA

- [ ] Complete the **story bank** (Section 10): 8–10 stories, each written in STAR form and practiced aloud.
- [ ] **HLD (2 designs):** distributed cache, Kafka-like queue/job scheduler.
- [ ] **DSA (20 problems):** hard-ish mediums: graph variations, DP on strings, sliding-window maximum, trie problems.
- [ ] 2 mocks (1 behavioral with someone senior; 1 coding).

### Week 10 (Feb 1 – Feb 7): Timed Practice & Real Interviews Begin

- [ ] Run **mixed timed blocks**: 2 problems in 60 min, daily.
- [ ] **HLD (2 designs):** e-commerce order system and ride-sharing / location service.
- [ ] Take Tier B/C interviews as live practice. After each, write a **debrief** (what was asked, what went wrong, what to fix).
- [ ] 3 mocks.

### Week 11 (Feb 8 – Feb 14): Company-Specific Prep

- [ ] For each target company, do the following:
  - [ ] Read the engineering blog and recent system-design talks.
  - [ ] Solve their **company-tagged** problems (last 6 months).
  - [ ] Prepare 3 questions to ask each interviewer.
  - [ ] **Amazon:** map your stories to the Leadership Principles (Section 10.3).
  - [ ] **Google/Microsoft:** emphasize problem solving, testing and clean code.
  - [ ] **Uber/Atlassian/Flipkart:** emphasize scalability, ownership and practical design.
  - [ ] **Goldman/JPM:** emphasize Java concurrency, collections, DB and design patterns; expect puzzles as well.
- [ ] **Tier A applications** (with referrals).
- [ ] 3 mocks, at least 1 full 4-round simulation.

### Week 12 (Feb 15 – Feb 21): Polish & Simulate

- [ ] 2 **full-loop simulations** (4–5 back-to-back rounds, with breaks as in a real loop).
- [ ] Re-solve your 30 hardest error-log problems from scratch.
- [ ] Rehearse all 4 resume projects (Section 11) at 5-minute and 15-minute versions.
- [ ] Prepare the **offer strategy** (Section 14).
- [ ] Taper: lighter load in the last 2 days. Sleep, exercise, and review one-page cheat sheets only.

> **After Week 12:** continue 1.5 hrs/day of maintenance (1 DSA problem + 1 topic review) while interviews and offers progress.

---

## 6. Technical Modules: Checklists & Questions

For each module, **you should be able to answer the questions aloud in 2–3 minutes with a concrete example**.

### 6.1 Core Java & Collections

**Checklist**
- [ ] OOP pillars and SOLID, with real examples from your projects
- [ ] `equals`/`hashCode` contract; what breaks if violated
- [ ] String immutability, string pool, `intern()`, `StringBuilder` vs `StringBuffer`
- [ ] Exception hierarchy; checked vs unchecked; try-with-resources; custom exceptions
- [ ] Generics (type erasure, wildcards, PECS)
- [ ] Inner/static nested/anonymous classes; `final`, `finally`, `finalize` (deprecated)
- [ ] Immutability: how to design an immutable class
- [ ] Serialization pitfalls; `Cloneable` issues
- [ ] Autoboxing pitfalls; `Integer` cache (-128 to 127)
- [ ] Interfaces vs abstract classes; default and static methods

**Collections internals**
- [ ] `HashMap`: hashing, bucket index, collisions, treeification (linked list → red-black tree at 8 entries when table size ≥ 64), resize at load factor 0.75, why capacity is a power of two
- [ ] `ConcurrentHashMap` (Java 8+): CAS plus synchronized on bin head, why no null keys/values, size computation, vs `Hashtable` vs `Collections.synchronizedMap`
- [ ] `ArrayList` vs `LinkedList`; growth factor; `CopyOnWriteArrayList`
- [ ] `TreeMap`, `LinkedHashMap` (access-order → LRU), `PriorityQueue`, `ArrayDeque`
- [ ] Fail-fast vs fail-safe iterators; `ConcurrentModificationException`
- [ ] `HashSet` internals; `EnumMap`/`EnumSet`

**Must-answer questions**
1. What happens when two keys have the same hash? What if their `equals` is wrong?
2. Why did Java 8 change `HashMap` bucket structure?
3. How does `ConcurrentHashMap` achieve thread safety in Java 8+ vs earlier versions?
4. Design an immutable class holding a `Date` and a `List`.
5. How would you implement an LRU cache in Java in 10 lines? In a thread-safe way?
6. Why is `String` a popular `HashMap` key?
7. Explain the `Comparable`/`Comparator` contract and common bugs (e.g. integer overflow in subtraction comparators).

### 6.2 Java 8 → 21 Features

**Checklist**
- [ ] **Java 8:** lambdas, functional interfaces, method references, Streams (lazy evaluation, short-circuiting, `flatMap`, `collect` with `groupingBy`/`partitioningBy`/`toMap`), `Optional`, `CompletableFuture`, `java.time`
- [ ] **Java 9–11:** modules (concept), `var` (10), `List.of`/`Map.of`, `HttpClient`, String methods
- [ ] **Java 14–17:** records, sealed classes/interfaces, text blocks, switch expressions, pattern matching for `instanceof`, helpful NPE messages
- [ ] **Java 21 (LTS):** **virtual threads**, record patterns, pattern matching for `switch`, sequenced collections, generational ZGC
- [ ] Preview or evolving (know at a conceptual level): structured concurrency, scoped values

**Must-answer questions**
1. When would parallel streams hurt performance? What pool do they use?
2. What are the pitfalls of using `Optional` as fields or parameters?
3. Records vs Lombok `@Value` vs plain classes: trade-offs?
4. What problem do **virtual threads** solve? When do they *not* help (CPU-bound work, pinning with `synchronized` blocks around blocking I/O, thread-local misuse)?
5. Sealed classes: how do they enable exhaustive `switch` and better domain modeling?
6. Why did you move from Java 8 to 17/21 in your current project (if you were involved)? What was the migration effort, and what broke? *(Prepare a real answer.)*

### 6.3 Concurrency & Multithreading *(High priority for Java seniors)*

**Checklist**
- [ ] Thread lifecycle; `Runnable` vs `Callable`; daemon threads; interrupts and cooperative cancellation
- [ ] **Java Memory Model:** visibility, atomicity, ordering, happens-before, `volatile`, instruction reordering, double-checked locking (why `volatile` is needed)
- [ ] `synchronized` (monitor, biased locking removed in newer JDKs), `wait/notify`, `ReentrantLock`, `Condition`, `ReadWriteLock`, `StampedLock`
- [ ] Atomics, CAS, ABA problem, `LongAdder`
- [ ] **Executors:** `ThreadPoolExecutor` core/max/queue/rejection policy; how to size pools (CPU-bound vs I/O-bound; Little's Law); why not `Executors.newFixedThreadPool` with unbounded queues in production
- [ ] `CompletableFuture`: composition, exception handling, custom executors
- [ ] `ForkJoinPool`, work stealing
- [ ] Synchronizers: `CountDownLatch`, `CyclicBarrier`, `Semaphore`, `Phaser`, `Exchanger`
- [ ] Concurrent collections; `BlockingQueue` variants
- [ ] Deadlock, livelock, starvation: detection, prevention (lock ordering, `tryLock`)
- [ ] `ThreadLocal` risks with thread pools and virtual threads
- [ ] Virtual threads (Java 21)

**Must-answer questions**
1. `volatile` vs `synchronized` vs `AtomicInteger`: when to use each?
2. Why does double-checked locking need `volatile`?
3. How would you size a thread pool for a service making 50 ms DB calls at 2,000 req/s?
4. How do you detect and fix a deadlock in production?
5. What happens when a `ThreadPoolExecutor` queue is full and max threads are running?
6. Design a thread-safe LRU cache / rate limiter / bounded blocking queue.
7. How does `CompletableFuture` differ from `Future`? How do you handle timeouts and exceptions?
8. How did you use multithreading at Synechron (ServiceBench)? Describe the problem, the design, and the result *(prepare in detail; this is on your resume)*.

### 6.4 JVM Internals & Performance Tuning

**Checklist**
- [ ] Memory areas: heap (young/old), metaspace, stack, code cache; object allocation and escape analysis
- [ ] Class loading: parent delegation, custom class loaders, class-unloading issues
- [ ] JIT: interpreter → C1 → C2, tiered compilation, warm-up and why benchmarks need JMH
- [ ] **GC:** G1 (default), ZGC, Shenandoah, Parallel; stop-the-world pauses; GC tuning goals (latency vs throughput); reading GC logs
- [ ] Container awareness: `-XX:MaxRAMPercentage`, memory limits in Kubernetes, `OOMKilled` vs `OutOfMemoryError`
- [ ] Troubleshooting: `jps`, `jstack`, `jmap`, `jcmd`, `jstat`, JFR, async-profiler, VisualVM, Eclipse MAT
- [ ] Common problems: memory leaks (static collections, listeners, `ThreadLocal`), `OutOfMemoryError` types, high CPU, thread-pool starvation, GC thrashing, connection leaks

**Must-answer questions**
1. Walk through how you'd debug a service whose latency spiked after a deploy.
2. How do you find a memory leak in production?
3. G1 vs ZGC: when would you choose each?
4. What causes `OutOfMemoryError: Metaspace`? How do you resolve it?
5. How does a JVM behave in a container with a 1 GB memory limit?
6. **Your 30% performance improvement:** what did profiling show, what did you change, and how did you validate it?

### 6.5 Spring & Spring Boot

**Checklist**
- [ ] IoC/DI: constructor vs field injection, bean scopes, lifecycle callbacks, circular dependencies, `@Primary`/`@Qualifier`
- [ ] **Auto-configuration:** how `@SpringBootApplication`, `@Conditional*` and `spring.factories` / `AutoConfiguration.imports` work; writing a custom starter
- [ ] **AOP and proxies:** JDK vs CGLIB; **`@Transactional` self-invocation**, rollback rules (checked vs unchecked), propagation (`REQUIRED`, `REQUIRES_NEW`, `NESTED`), isolation, read-only
- [ ] **Spring MVC:** request lifecycle (`DispatcherServlet`), filters vs interceptors, `@ControllerAdvice`, validation, content negotiation
- [ ] **Spring Data JPA/Hibernate:** entity lifecycle, first/second-level cache, lazy vs eager, **N+1 problem**, `@EntityGraph`, `JOIN FETCH`, batch size, pagination pitfalls, optimistic locking (`@Version`), dirty checking, `LazyInitializationException`
- [ ] **Spring Security:** filter chain, authentication vs authorization, JWT, OAuth2/OIDC, CSRF, CORS, method security
- [ ] **Spring Boot 3:** Jakarta EE namespace, Java 17 baseline, observability with Micrometer, GraalVM native images (concept)
- [ ] Actuator, profiles, `@ConfigurationProperties`, externalized config
- [ ] **WebFlux vs MVC:** when reactive helps (and when virtual threads make MVC sufficient)
- [ ] Spring vs Quarkus: startup, memory, build-time DI, native images (you listed Quarkus, so be ready)

**Must-answer questions**
1. How does Spring resolve a circular dependency? Why is it discouraged?
2. Why does `@Transactional` not work when called from within the same class?
3. How do you solve the N+1 problem? Which approach did you use, and why?
4. Explain the difference between `REQUIRED` and `REQUIRES_NEW` with an example.
5. How does Spring Boot decide which beans to auto-configure?
6. How would you secure a REST API with JWT? What are the risks (token revocation, storage, expiry)?
7. How would you make your API idempotent?
8. Walk through what happens from an HTTP request arriving at Tomcat to the controller returning JSON.

### 6.6 Microservices & Distributed Systems

**Checklist**
- [ ] Service boundaries (DDD, bounded contexts), monolith → microservices trade-offs, when **not** to use microservices
- [ ] Communication: sync (REST/gRPC) vs async (events/queues); API versioning; backward compatibility; contract testing (Pact)
- [ ] **Resilience:** timeouts, retries with exponential backoff and jitter, circuit breaker, bulkhead, rate limiting, fallbacks (Resilience4j)
- [ ] **Data consistency:** 2PC drawbacks, **Saga** (orchestration vs choreography), **Outbox pattern**, CDC, eventual consistency, **idempotency keys**
- [ ] CQRS and event sourcing (concepts and trade-offs)
- [ ] Service discovery, API gateway, config management, service mesh (concept)
- [ ] **Observability:** the three pillars (logs, metrics, traces), correlation IDs, RED/USE metrics, SLI/SLO/SLA, alerting
- [ ] CAP theorem and PACELC; consistency models; quorum; leader election basics
- [ ] Deployment strategies: rolling, blue-green, canary, feature flags

**Must-answer questions**
1. How do you handle a distributed transaction across Order and Payment services?
2. What is the outbox pattern, and what problem does it solve?
3. How do you design retries safely without causing retry storms?
4. How do you version an API without breaking clients?
5. How do you trace a request across 6 services?
6. How would you break a monolith into services incrementally?
7. **Your Hilti OnTrack microservices:** how were boundaries decided? How do services communicate? How are failures handled? How do you deploy and roll back?

### 6.7 Databases (SQL, PostgreSQL, MongoDB)

**Checklist**
- [ ] ACID; **isolation levels** and anomalies (dirty read, non-repeatable read, phantom, write skew); **MVCC** in PostgreSQL
- [ ] Indexing: B-tree, composite index (leftmost-prefix rule), covering index, partial index, cardinality, when indexes hurt; reading `EXPLAIN ANALYZE`
- [ ] Joins and join algorithms; query optimization; pagination (offset vs keyset)
- [ ] Locking: optimistic vs pessimistic, `SELECT ... FOR UPDATE`, deadlocks in DBs
- [ ] Connection pooling (HikariCP sizing), connection leaks
- [ ] Replication, read replicas and replication lag, partitioning, **sharding** (strategies, hot keys, resharding)
- [ ] PostgreSQL specifics: VACUUM, bloat, WAL, JSONB, indexes on JSONB
- [ ] **MongoDB:** document modeling (embed vs reference), indexes, aggregation pipeline, replica sets, sharding, write concern/read concern, when NOT to use Mongo
- [ ] SQL vs NoSQL selection with trade-offs
- [ ] Schema migrations (Flyway/Liquibase), zero-downtime migrations

**Must-answer questions**
1. A query is slow in production. Walk through your diagnosis.
2. Explain a composite index `(a, b, c)`. Which queries can use it?
3. How do you prevent double-spend/oversell under concurrency? (Locking, constraints, idempotency.)
4. How would you paginate 100M rows efficiently?
5. Why did you pick MongoDB for Ericsson OSS Navigator? What were the access patterns?
6. How do you do a zero-downtime schema change on a large table?
7. Write SQL: second-highest salary; top-N per group using window functions; find duplicates; running totals.

### 6.8 Messaging & Streaming (Kafka) *(New Skill: Build It in Week 4)*

**Checklist**
- [ ] Topics, partitions, offsets, consumer groups, brokers, replication (leader/follower, ISR)
- [ ] Producer: acks (`0/1/all`), idempotent producer, batching, compression, partitioner and keys
- [ ] Consumer: offset commits, rebalancing, `max.poll.interval.ms`, lag monitoring
- [ ] Delivery semantics: at-most-once / at-least-once / exactly-once (transactions, idempotent consumers)
- [ ] Ordering guarantees (per-partition) and how keys preserve order
- [ ] DLQ/retry topics, poison messages, schema evolution (Avro/Schema Registry)
- [ ] Log compaction; retention
- [ ] Kafka vs RabbitMQ vs SQS/SNS: when to use which
- [ ] Kafka Streams / stream processing basics (concept)

**Must-answer questions**
1. How do you guarantee ordering for one customer's events?
2. How do you handle duplicate messages? How do you achieve effectively-once processing?
3. What triggers a consumer rebalance and what is its impact?
4. How do you size partitions for a topic that must handle 50K msg/s?
5. A consumer is lagging. What do you check?

### 6.9 Caching (Redis)

**Checklist**
- [ ] Patterns: cache-aside, read-through, write-through, write-behind
- [ ] Invalidation strategies; TTLs; **cache stampede / thundering herd** (locking, request coalescing, jittered TTLs); cache penetration (null caching, bloom filters); hot keys
- [ ] Redis data structures (strings, hashes, lists, sets, sorted sets, streams, HyperLogLog), persistence (RDB/AOF), eviction policies (LRU/LFU), replication, Sentinel, Cluster
- [ ] Distributed locks (and the caveats of Redlock debates), rate limiting with Redis
- [ ] Local (Caffeine) vs distributed cache; two-level caching
- [ ] HTTP caching and CDN (ETag, Cache-Control)

**Must-answer questions**
1. How do you keep cache and DB consistent?
2. How do you prevent a cache stampede for a very hot key?
3. How would you implement a leaderboard? A rate limiter?
4. Where did you (or could you) use caching in OnTrack to cut latency?

### 6.10 Cloud, Containers & CI/CD

**AWS (go beyond EC2/S3)**
- [ ] Compute: EC2, ECS/EKS, Lambda (cold starts, limits)
- [ ] Storage/data: S3 (consistency, storage classes, presigned URLs), RDS/Aurora, DynamoDB (partition key design), ElastiCache
- [ ] Messaging: SQS (standard vs FIFO, visibility timeout, DLQ), SNS, EventBridge, MSK (managed Kafka)
- [ ] Networking: VPC, subnets, security groups, ALB/NLB, Route 53, CloudFront
- [ ] Security/ops: IAM (least privilege, roles), Secrets Manager, CloudWatch (logs/metrics/alarms), X-Ray
- [ ] Reliability: multi-AZ vs multi-region, auto scaling, health checks

**Docker & Kubernetes**
- [ ] Image layers, multi-stage builds, small/secure base images, running as non-root, JVM in containers
- [ ] K8s objects: Pod, Deployment, Service, Ingress, ConfigMap, Secret, HPA, StatefulSet, Job/CronJob
- [ ] Liveness vs readiness vs startup probes; resource requests/limits; rolling updates and rollbacks; PodDisruptionBudgets
- [ ] Debugging: `kubectl logs/describe/exec`, `CrashLoopBackOff`, `OOMKilled`, `ImagePullBackOff`

**CI/CD**
- [ ] Pipeline stages (build → test → scan → package → deploy), artifact management, environment promotion, secrets handling, quality gates (SonarQube), rollback strategy, trunk-based vs GitFlow
- [ ] Infrastructure as Code (Terraform basics)

**Must-answer questions**
1. Describe your Jenkins pipeline for OnTrack end to end. How did you reach a 40% reduction in deployment time?
2. A pod keeps restarting. How do you debug it?
3. How would you do a zero-downtime deployment and rollback of a service with a DB schema change?
4. How do you manage secrets and configuration across environments?

### 6.11 Testing & Code Quality

- [ ] Test pyramid; unit vs integration vs contract vs end-to-end
- [ ] JUnit 5, Mockito (mocks vs spies vs stubs; when over-mocking hurts), AssertJ
- [ ] **Testcontainers** for realistic DB/Kafka tests; `@SpringBootTest` vs slice tests (`@WebMvcTest`, `@DataJpaTest`)
- [ ] TDD, test data builders, flaky tests, mutation testing (concept)
- [ ] Coverage: what the number does and doesn't tell you
- [ ] **Your 66% → 98% coverage story:** which areas were hardest? Did you test behavior or just lines? What bugs did it catch? Did it change release confidence? Prepare honest, specific answers.
- [ ] Code review practices; refactoring safely; static analysis

### 6.12 Frontend (React): Supporting Skill

Know enough to discuss your full-stack work credibly. This is rarely a primary focus in backend-leaning loops.
- [ ] React rendering model, hooks (`useState`, `useEffect`, `useMemo`, `useCallback`), virtual DOM and reconciliation, keys
- [ ] State management: Redux (actions/reducers/store), context, when you don't need Redux
- [ ] Performance: code splitting, lazy loading, memoization, list virtualization. Explain how you achieved the **25% page-load reduction**.
- [ ] REST integration, error/loading states, auth token handling, CORS

### 6.13 Security Basics

- [ ] OWASP Top 10 (injection, broken auth, XSS, CSRF, SSRF, insecure deserialization)
- [ ] Authentication vs authorization; OAuth2 flows; JWT pitfalls; password hashing (bcrypt/argon2)
- [ ] TLS basics; secrets management; least privilege; input validation; rate limiting; audit logging
- [ ] Banking/insurance angle: PII handling, encryption at rest/in transit, compliance awareness

### 6.14 CS Fundamentals (Operating Systems & Networking)

**Operating systems**
- [ ] Process vs thread; context switching; scheduling; virtual memory; paging; deadlock conditions; mutex vs semaphore; user vs kernel mode; I/O models (blocking, non-blocking, epoll)

**Networking**
- [ ] TCP vs UDP; 3-way handshake; congestion/flow control; HTTP/1.1 vs 2 vs 3; HTTPS/TLS handshake; DNS resolution; load balancing (L4 vs L7); keep-alive; WebSockets vs SSE vs long polling
- [ ] "What happens when you type a URL into the browser?" (practice a 3-minute answer)

---

## 7. Data Structures & Algorithms

### 7.1 Targets

| Item | Target |
|---|---|
| Total problems solved in 12 weeks | **~220–260** (including revisits) |
| Mix | ~25% easy (warm-up) · ~60% medium · ~15% hard |
| Core list | **NeetCode 150** + ~50 company-tagged mediums |
| Timed mocks | 20+ |

### 7.2 Pattern Plan

| Pattern | Problems (approx.) | Week |
|---|---|---|
| Arrays, strings, hashing | 20 | 1 |
| Two pointers, sliding window | 15 | 1 |
| Stack / monotonic stack, queues | 12 | 2 |
| Linked lists | 10 | 2 |
| Binary search (incl. on answer) | 12 | 2, 5 |
| Trees (DFS/BFS, BST, LCA, serialization) | 20 | 3 |
| Heap / priority queue (Top-K, merge K) | 10 | 3 |
| Graphs (BFS/DFS, topological sort, union-find, Dijkstra) | 20 | 4, 8 |
| Backtracking | 12 | 5 |
| Tries | 5 | 5 |
| Dynamic programming (1-D, 2-D, strings, knapsack) | 25 | 6–9 |
| Intervals, greedy | 10 | 7 |
| Bit manipulation, math | 5 | 9 |
| Design-style (LRU, LFU, Min Stack, Twitter feed, Time-based KV) | 8 | 2, 9 |

### 7.3 Approach That Scores Well in Interviews

1. **Clarify:** inputs, constraints, edge cases, duplicates, ordering, sizes.
2. **Brute force first**, with its complexity. Then optimize using a pattern.
3. **State your approach before coding** and get a nod from the interviewer.
4. **Code cleanly** with meaningful names, small helper methods and no cryptic one-liners.
5. **Dry-run** with an example and an edge case. Don't wait for the interviewer to find bugs.
6. **State time/space complexity.** Discuss trade-offs and follow-ups.

### 7.4 Java-Specific Tips

- Know the APIs cold: `ArrayDeque`, `PriorityQueue` (with comparators), `TreeMap` (`floorKey`, `ceilingKey`), `Arrays.sort`/`Collections.sort`, `StringBuilder`, `Integer.compare` (avoid subtraction overflow).
- Prefer `ArrayDeque` over `Stack`; use `long` where sums can overflow; use `int[]` instead of `List<Integer>` where performance matters.
- Practise writing without autocomplete (platform editors).
- Avoid heavy stream-based solutions in timed rounds unless they're clearer.

### 7.5 Weekly DSA Cadence

- Mon–Fri: 2 problems/day (1 new, 1 revisit or pattern review)
- Saturday: 3-problem timed set (90 min)
- Sunday: review error log; re-solve 3 old failures
- Never skip the **review**. That is where retention comes from.

---

## 8. Low-Level Design (LLD)

### 8.1 What Is Evaluated

Clean OOP modeling, SOLID, appropriate design patterns (not forced), extensibility, concurrency awareness, testability and code quality, usually in 45–60 minutes of actual Java code.

### 8.2 Design Patterns to Know with Java Examples

- [ ] **Creational:** Singleton (thread-safe: enum / holder idiom), Factory, Abstract Factory, Builder, Prototype
- [ ] **Structural:** Adapter, Decorator, Facade, Proxy, Composite
- [ ] **Behavioral:** Strategy, Observer, Command, State, Template Method, Chain of Responsibility, Iterator
- [ ] Anti-patterns: God class, anemic domain model (and when it's acceptable), over-engineering

### 8.3 LLD Problem List (Code at Least 10 in Java)

| Priority | Problem | Key concepts |
|---|---|---|
| ★★★ | Parking lot | Strategy, entities, extensibility |
| ★★★ | LRU / LFU cache | Data structures, thread safety |
| ★★★ | Rate limiter (token bucket / sliding window) | Concurrency, Strategy |
| ★★★ | BookMyShow / ticket booking | Concurrency on seats, locking, state |
| ★★★ | Splitwise | Graph/balances, simplification |
| ★★ | Elevator system | State, scheduling |
| ★★ | Logger framework | Chain of Responsibility, singleton, async appenders |
| ★★ | Pub-sub / event bus | Observer, threading |
| ★★ | Vending machine / ATM | State pattern |
| ★★ | Notification service | Strategy, Factory, retry |
| ★★ | In-memory file system | Composite |
| ★★ | Thread-safe bounded blocking queue; task scheduler | Concurrency |
| ★ | Chess / Tic-Tac-Toe / Snake & Ladder | Modeling basics |
| ★ | Library management; hotel booking | Entities and relationships |

### 8.4 LLD Answer Framework

1. Clarify requirements and scope (functional and non-functional; concurrency needs?).
2. Identify entities and their relationships; sketch classes and interfaces.
3. Define core APIs/methods.
4. Apply patterns *only where they add value*, and explain why.
5. Handle edge cases and concurrency (locks, atomicity, immutability).
6. Write clean code for the core flow; discuss extensions (new payment type, new vehicle type, etc.).
7. Discuss testing.

---

## 9. High-Level Design / System Design (HLD)

### 9.1 Framework (Use Every Time: ~45 Minutes)

| Step | Time | What to do |
|---|---|---|
| 1. Requirements | 5 min | Functional scope, non-functional goals (scale, latency, availability, consistency, durability), out-of-scope |
| 2. Estimation | 3–5 min | Users, QPS (avg and peak), storage per year, bandwidth, read:write ratio |
| 3. API & data model | 5 min | Key endpoints, entities, primary access patterns |
| 4. High-level architecture | 10 min | Client → LB → services → cache → DB/queue → async workers; draw it |
| 5. Deep dive | 15 min | The 1–2 hardest parts: partitioning, hot keys, consistency, fan-out, concurrency, failure handling |
| 6. Bottlenecks & trade-offs | 5 min | SPOFs, scaling, monitoring, security, cost, alternatives you rejected and why |

### 9.2 Building Blocks to Master

- [ ] Load balancers (L4/L7, algorithms), reverse proxy, API gateway, CDN
- [ ] SQL vs NoSQL vs wide-column vs key-value vs search (Elasticsearch) vs object stores
- [ ] Caching layers and invalidation
- [ ] Queues/streams (Kafka, SQS), pub-sub, backpressure, DLQ
- [ ] Sharding and consistent hashing; replication; leader/follower; quorum
- [ ] ID generation (Snowflake, UUID, ticket servers)
- [ ] Rate limiting, idempotency, retries, circuit breakers
- [ ] Consistency models; CAP/PACELC; transactions in distributed systems (saga, outbox)
- [ ] Search/typeahead (tries, inverted index); geo (geohash, quadtree)
- [ ] Observability and capacity planning

### 9.3 Practice Problem List (Do 16–18 Designs)

| Order | Design | Learn |
|---|---|---|
| 1 | URL shortener | ID generation, caching, DB choice |
| 2 | Rate limiter (distributed) | Algorithms, Redis, consistency |
| 3 | Notification system | Queues, retries, fan-out, templates, priority |
| 4 | News feed / timeline | Fan-out on write vs read, ranking, caching |
| 5 | Chat / messaging app | WebSockets, ordering, presence, delivery receipts |
| 6 | **Payment / wallet system** | Idempotency, double-entry ledger, saga, reconciliation (leverages your banking background) |
| 7 | **E-commerce order & inventory** | Oversell prevention, saga, outbox (maps to your invoicing/job-management modules) |
| 8 | Distributed cache | Eviction, consistent hashing, replication |
| 9 | Message queue / Kafka-like system | Log storage, partitions, consumer groups |
| 10 | Job scheduler / cron service | Time-based triggers, exactly-once-ish, leader election |
| 11 | Ride sharing / location service | Geo indexing, matching, real-time updates |
| 12 | File storage / Drive / Dropbox | Chunking, dedupe, sync, metadata vs blobs |
| 13 | Typeahead / search autocomplete | Trie, ranking, caching |
| 14 | Web crawler | Politeness, dedupe, frontier |
| 15 | Metrics/logging platform | Ingestion, time-series, aggregation |
| 16 | API gateway / feature-flag service | Config distribution, low-latency reads |
| 17 | Video streaming (concepts) | CDN, transcoding pipeline |
| 18 | Ticket booking (BookMyShow) HLD | Seat locking, high contention |

### 9.4 How to Practice a Design (Per Problem: ~75 Minutes)

1. 45 min: design on paper/whiteboard tool, speaking aloud (record yourself).
2. 15 min: compare with a reference (Alex Xu, ByteByteGo, engineering blogs).
3. 15 min: write a **one-page summary** (requirements, diagram, key trade-offs, failure modes) in your notes repo.
4. Revisit each design in 2 weeks and re-explain it from memory in 15 minutes.

### 9.5 Senior-Level Signals

- You **ask clarifying questions** before drawing anything.
- You **quantify** (QPS, storage, latency) and let numbers drive choices.
- You **state trade-offs explicitly** ("I chose X over Y because..., the cost is..., we'd revisit if...").
- You **cover failure modes** (what if the cache is down? the queue backs up? a region fails?).
- You mention **operability**: monitoring, alerts, deployment, migration, cost.
- You **tie to real experience** ("In OnTrack we handled a similar situation by...").

---

## 10. Behavioral Preparation

### 10.1 Your 90-Second Introduction (Draft: Edit with True Details)

> "I'm a senior Java backend engineer with about seven and a half years of experience building microservices and web applications across telecom, insurance/banking and hi-tech. I started at TCS working on telecom applications on Spring and MongoDB serving a very large user base, then moved to L&T Infotech where I built end-to-end features and raised our test coverage from 66% to 98%. At Synechron I worked on a high-throughput backend processing millions of transactions a month, and for the last [X] months at Xoriant I've been building the OnTrack platform for Hilti using Java 17/21, Spring Boot, Kubernetes and Jenkins, where I improved performance by about 30% and cut deployment time by 40%. I enjoy [system design / performance / owning features end to end], and I'm now looking for a senior role where I can work on [scale / distributed systems / a product with large impact]."

Practice until it takes 75–90 seconds and sounds natural. Prepare the **"Why are you leaving?"** (growth-oriented, never negative) and **"Why this company?"** answers.

### 10.2 Build a Story Bank (8–10 Stories, Written Using STAR)

**STAR:** Situation (2 sentences) → Task (1) → Action (**the longest part, focused on "I"**) → Result (quantified) → Learning.

| # | Theme | Seed from your resume (verify details are true and fill in specifics) |
|---|---|---|
| 1 | Biggest technical achievement | The 30% performance improvement at OnTrack |
| 2 | Improving quality / raising the bar | Coverage 66% → 98% at LTI |
| 3 | Ownership under ambiguity | Delivering job management and invoicing modules with product owners |
| 4 | Delivering under a tight deadline | Onshore/offshore coordination at Synechron |
| 5 | Failure / mistake and what you learned | A production issue or bad design call (must be real) |
| 6 | Conflict / disagreement | Technical disagreement with a teammate or stakeholder |
| 7 | Influence without authority / mentoring | Code reviews, onboarding, introducing a practice |
| 8 | Customer/stakeholder focus | Translating business needs into technical solutions |
| 9 | Process or automation improvement | CI/CD and the 40% deployment-time reduction |
| 10 | Handling a production incident | Root cause → fix → prevention |

**Rules:** one story can serve multiple questions; every story needs numbers; each should be 2–3 minutes spoken; avoid "we" without clarifying your role; never blame others.

### 10.3 Amazon-Style Leadership Principles (If Targeting Amazon)

Prepare **at least 2 stories for each** of: Customer Obsession, Ownership, Invent and Simplify, Are Right A Lot, Learn and Be Curious, Hire and Develop the Best, Insist on the Highest Standards, Think Big, Bias for Action, Frugality, Earn Trust, Dive Deep, Have Backbone; Disagree and Commit, Deliver Results (and the newer Strive to be Earth's Best Employer and Success and Scale Bring Broad Responsibility). Confirm the current list on Amazon's careers site. Expect repeated deep follow-ups: *"What exactly did you do? What was the data? What would you do differently?"*

### 10.4 Common Questions to Rehearse

- Tell me about yourself / walk me through your resume.
- Describe a time you handled a major production outage.
- Tell me about a time you disagreed with your manager or architect.
- Describe the most complex system you've designed. What would you change now?
- Tell me about a time you made a decision with incomplete information.
- How do you mentor junior engineers? Give a concrete example.
- How do you prioritize competing tasks/stakeholders?
- Describe a time you simplified something complex.
- What are your strengths/weaknesses (a real weakness plus mitigation)?
- Where do you see yourself in 3–5 years? (IC growth to Staff vs management; be genuine.)
- Why are you leaving your current company? Why this company?

### 10.5 Questions to Ask Interviewers

- How does the team handle on-call and incident reviews?
- What does the path from Senior to Staff look like here, and what's expected?
- What are the biggest technical challenges the team will tackle in the next 6–12 months?
- How are design decisions made and documented?
- How do you measure success for this role in the first 6 months?

---

## 11. Resume Deep-Dive Question Bank

Interviewers pick the **most impressive-sounding line** and probe until your knowledge ends. Prepare a **diagram + a 5-minute and 15-minute story** for each project.

### 11.1 Xoriant: OnTrack (Hilti), Feb 2025 – Present

- What is OnTrack? Who are the users? What's the architecture (draw it)?
- Which microservices did *you* own? How did they communicate? Sync vs async? Why?
- What changed between Java 17 and 21 in your codebase? Any migration challenges?
- Why Kotlin and Quarkus for part of the system? What did you build with them? Compare with Spring Boot.
- How did you measure the "30% improvement"? What was the baseline, the bottleneck and the fix?
- How do you support **10K+ daily transactions**? What are the peak QPS and p95/p99 latencies? What happens at 10× load?
- Walk through the **job management** and **invoicing** modules: data model, state transitions, idempotency, failure handling, audit requirements.
- How did the CI/CD pipeline work (Jenkins → Docker → Kubernetes)? How did you reduce deployment time by 40%? Rollback process?
- What does your Kubernetes setup look like (replicas, probes, HPA, config/secrets)?
- How did you get a 25% page-load improvement in React/Redux? Which tools measured it?
- Describe a production incident you handled and the lessons learned.
- Which AWS services does it use and how?

### 11.2 Synechron: ServiceBench, Sept 2022 – Jan 2025

- What does ServiceBench do (OEM product)? What data and traffic flowed through it?
- How did you reach "millions of transactions per month"? What's that in TPS at peak?
- Explain your **multithreading** design: thread pools, synchronization, shared state, failure handling.
- Why **JDBC** rather than JPA for these components? How did you handle connection pooling, batching, prepared statements, transactions?
- How did you get a 20% improvement in processing efficiency? What did profiling show?
- PostgreSQL: schema, indexes, slow queries, partitioning?
- How were REST APIs designed for **scalability and high availability**?
- How did you coordinate across onshore/offshore time zones? Any conflict or escalation?

### 11.3 LTI: SPM Field Development, Nov 2021 – Sept 2022

- Describe the architecture (Spring MVC + Hibernate + React). What did "SPM" do?
- How did you improve coverage from 66% to 98%? What strategy, what tools, and what bugs did it uncover? Was it worth it?
- JPA/Hibernate problems you faced (N+1, lazy loading, transactions)?
- How did you collaborate with QA and DevOps on releases?

### 11.4 TCS: Ericsson OSS Navigator, Feb 2019 – Nov 2021

- What is OSS (Operations Support Systems) in telecom? What did the navigator do?
- "Real-time data processing for 10M+ users": what did that mean concretely (data volumes, throughput, latency)?
- Why MongoDB? Data model? Indexes? Any scaling problems?
- How did Angular + Node.js + Spring fit together?
- Biggest challenge? Biggest thing you learned in your first 2–3 years?

### 11.5 Cross-Cutting Questions

- Which project are you most proud of, and why?
- If you rebuilt OnTrack today, what would you change architecturally?
- What would you do to make your most recent system 10× more scalable and reliable?
- You've worked on four different systems. What patterns recur? What did you learn about trade-offs?

---

## 12. Mock Interview Plan

| Week | Mock type | Count | Source |
|---|---|---|---|
| 1 | Diagnostic coding | 1 | Self-timed |
| 4 | DSA + concept quiz | 2 | Peer / platform |
| 7 | DSA + HLD | 2 | Peer / senior colleague / platform |
| 8 | DSA + HLD | 2 | Pramp / interviewing.io / peer |
| 9 | Behavioral + coding | 2 | Senior mentor |
| 10 | Mixed | 3 | Mixed |
| 11 | Mixed + full loop | 3 | Mixed |
| 12 | 2 full-loop simulations | 2 | Peer group |

**Where to find mocks:** friends in tier-1 companies, ex-colleagues, LinkedIn/Blind/Discord communities, Pramp, interviewing.io, paid mock services (choose ones led by active interviewers).

**After every mock (10-minute debrief):**
1. Where did I lose the most points? (Pattern recognition, communication, bugs, design depth, time)
2. What exact action will I take this week to fix it?
3. Add the missed problem/topic to the error log.

**Self-mocks:** record your screen and voice for a timed problem. Review for filler words, long silences and unclear explanations.

---

## 13. Job Search & Application Strategy

### 13.1 Channels (Use All)

| Channel | Effectiveness | Notes |
|---|---|---|
| **Employee referrals** | Highest | Message 3–5 people per target company; send a 5-line pitch + resume; follow up politely |
| **LinkedIn recruiters / Jobs** | High | Optimize the profile; set job alerts; message recruiters directly |
| **Company career pages** | Medium | Apply directly even when you also have a referral |
| **Job platforms** | Medium | Naukri, Instahyre, Cutshort, Hirist, Wellfound |
| **Hiring events / hackathons / referral drives** | Medium | Watch for company hiring drives and walk-ins |
| **Communities** | Medium | Tech meetups, Blind, Discord, Twitter/X, college alumni networks |
| **Search firms** | Medium | Good for Tier B/C and finance-tech |

### 13.2 Referral Message Template

> Hi [Name], I'm a senior Java backend engineer (7.5 yrs; microservices on Spring Boot/Kubernetes; currently at Xoriant building Hilti's OnTrack platform; improved performance ~30% and cut deploy time ~40%). I'm very interested in the [Role / Job ID] at [Company]. Would you be open to referring me? Happy to share my resume and a short summary of why I'm a fit. Thanks for considering it!

### 13.3 Application Volume & Sequencing

- **Total:** 40–60 quality applications over 8 weeks (don't spray; tailor the top 10).
- **Order:** Tier C first (Week 6) → Tier B (Week 8) → Tier A (Week 11). Use early rounds as live practice.
- **Pace:** aim for ~2–3 interviews per week by Weeks 10–12, with offers clustered in the same window (essential for negotiation leverage).
- **Tailor the resume** per role: mirror the job description's keywords (honestly), highlighting relevant bullets first.
- **Track everything** (Section 16.3): company, role, date, referral, stage, next step, notes.

### 13.4 Notice Period Planning (India)

- Check your contract's notice period now. Many companies accept 60–90 days; some allow buyout or early release.
- Tell recruiters your **actual** notice period early and ask whether they can wait or whether a buyout is acceptable.
- Don't resign before you hold a written offer and have completed background verification requirements.

---

## 14. Offer Evaluation & Negotiation

### 14.1 Before Negotiating

- [ ] Research compensation structure on **levels.fyi, Glassdoor, Blind and AmbitionBox**. Verify the current structure by company: base, bonus, RSUs/ESOPs (vesting schedule and cliff), joining/relocation bonus, retention, benefits.
- [ ] Understand **leveling**: ask what level you're being hired at and the typical scope and progression. Levels matter more than a small salary delta for long-term growth.
- [ ] Compare on **total compensation** (annualized, post-vesting, tax-aware), not just fixed salary.

### 14.2 Negotiation Principles

1. **Never give a number first** if you can avoid it. Say you're focused on finding the right fit and are open to a competitive package for the level. If pressed, give a researched range anchored at the upper end.
2. **Competing offers** are your strongest leverage. Time them so they land close together (hence the sequencing in Section 13.3).
3. **Be warm and factual.** Express enthusiasm first, then ask: *"Is there flexibility on the equity/sign-on component given my other offer and the scope of the role?"*
4. **Negotiate level first** (it affects everything), then equity/sign-on, then base.
5. **Get it in writing.** Confirm all components, joining date, and any notice-period buyout before resigning.
6. Avoid ultimatums; keep the relationship positive.

### 14.3 Choosing Between Offers (Scorecard)

| Factor | Weight (adjust) |
|---|---|
| Total compensation | 25% |
| Level / growth path | 20% |
| Team, manager and tech stack quality | 20% |
| Scope and impact of the work | 15% |
| Learning and brand value | 10% |
| Work-life balance / location | 10% |

---

## 15. Final Week & Interview-Day Checklist

### 15.1 Final Week (Week 12)

- [ ] Re-solve your hardest 30 error-log problems (no peeking).
- [ ] One-page cheat sheets reviewed: Java concurrency, JVM/GC, Spring transaction rules, DB isolation levels, Kafka semantics, HLD framework, STAR stories.
- [ ] Rehearse project walkthroughs and the intro aloud.
- [ ] Test your setup: internet, camera, microphone, IDE/editor, whiteboard tool, charger, quiet room, backup hotspot.
- [ ] Sleep 7–8 hours for the last 3 nights; light exercise; no cramming the final evening.

### 15.2 Interview Day

- [ ] Eat well; hydrate; join 5–10 minutes early.
- [ ] Have water, a notebook, a pen, and your resume open (not for reading, just for reference).
- [ ] **Think aloud.** Silence is the enemy. Share partial progress and ask clarifying questions.
- [ ] If stuck: restate the problem, try a smaller example, name the brute force, ask for a hint without apologizing. Interviewers evaluate how you recover.
- [ ] If you make a mistake: acknowledge, fix, move on.
- [ ] Between rounds, reset: breathe, drink water. One bad round doesn't end the loop.
- [ ] After each round, write a 3-line debrief immediately.
- [ ] Send a short thank-you to the recruiter after the loop.

### 15.3 If You Get Rejected

Rejection is normal, even for strong engineers. Within 48 hours: write the debrief, identify the one or two root causes (e.g. DSA speed, HLD depth, communication), update your plan, and ask the recruiter about the re-apply window (often 6–12 months). Then schedule the next interview. Momentum matters.

---

## 16. Trackers & Templates

### 16.1 Daily Log (Copy per Day)

```
Date:
DSA problems (name · pattern · time · result):
 1.
 2.
Topic studied:
Recall score (x/10):
Mistakes / new learnings:
Tomorrow's first task:
```

### 16.2 Error Log

| Date | Problem / topic | What I got wrong | Pattern / concept missed | Revisit on (1d / 7d / 21d) | Done? |
|---|---|---|---|---|---|
| | | | | | |

### 16.3 Application Tracker

| Company | Tier | Role / Level | Applied on | Referral (who) | Stage | Next step / date | Notes |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

### 16.4 Self-Rating Matrix (Update Weeks 1, 4, 8, 12; Scale 1–5)

| Area | W1 | W4 | W8 | W12 | Target |
|---|---|---|---|---|---|
| DSA: arrays/strings/hashing | | | | | 4+ |
| DSA: trees/graphs | | | | | 4 |
| DSA: DP/backtracking | | | | | 3.5+ |
| Core Java & collections | | | | | 4.5 |
| Concurrency | | | | | 4+ |
| JVM/GC/performance | | | | | 3.5+ |
| Spring/Spring Boot/JPA | | | | | 4.5 |
| Microservices patterns | | | | | 4+ |
| Databases | | | | | 4 |
| Kafka/Redis | | | | | 3.5+ |
| AWS/K8s/CI-CD | | | | | 3.5+ |
| LLD | | | | | 4 |
| HLD | | | | | 4 |
| Behavioral | | | | | 4 |

### 16.5 Weekly Review (Sunday, 30 min)

1. What did I finish vs plan? (Be honest.)
2. Which areas improved? Which didn't?
3. What are the top 3 weaknesses from mocks/errors?
4. What will I change next week? (One concrete adjustment.)
5. Energy level 1–5, and am I resting enough?

---

## 17. Resources

### 17.1 Books

| Topic | Book |
|---|---|
| Java fundamentals and design | *Effective Java* (Joshua Bloch) |
| Concurrency | *Java Concurrency in Practice* (Brian Goetz et al.) |
| JVM / performance | *Java Performance* (Scott Oaks); *Optimizing Java* |
| Modern Java | *Modern Java in Action* (Urma, Fusco, Mycroft) |
| Distributed systems and data | ***Designing Data-Intensive Applications*** (Martin Kleppmann): the single most valuable book for senior interviews |
| System design interviews | *System Design Interview* vol. 1 and 2 (Alex Xu) |
| Microservices | *Building Microservices* (Sam Newman); *Microservices Patterns* (Chris Richardson) |
| Kafka | *Kafka: The Definitive Guide* |
| Spring | *Spring in Action*; official Spring Boot reference documentation |
| Design patterns | *Head First Design Patterns*; *Refactoring* (Martin Fowler) |
| Databases | *High Performance PostgreSQL*-style material; the PostgreSQL docs on MVCC and indexes |
| Algorithms | *Cracking the Coding Interview* (as a reference, not a bible) |

### 17.2 Online Practice and Learning

- **DSA:** LeetCode (company-tagged lists), NeetCode 150 roadmap and videos, the "Blind 75" list, Striver's SDE sheet, GeeksforGeeks (for reference)
- **System design:** ByteByteGo, System Design Primer (GitHub), High Scalability, engineering blogs (Uber, Netflix, Airbnb, Stripe, Atlassian, Flipkart, Razorpay, PhonePe), Hello Interview, Gaurav Sen and similar YouTube channels
- **LLD:** Refactoring.Guru (patterns), Awesome-LLD GitHub repositories, coded solutions you write yourself
- **Java depth:** Baeldung, Oracle/OpenJDK docs, Aleksey Shipilëv's JVM articles, Nicolai Parlog's Java 21 content, "Inside Java"
- **Spring:** spring.io guides, Vlad Mihalcea (JPA/Hibernate/DB performance), Spring Boot reference docs
- **Cloud/K8s:** AWS Skill Builder (free tier courses), Kubernetes official tutorials, KodeKloud labs
- **Mocks:** Pramp, interviewing.io, peers via LinkedIn/Discord
- **Compensation and company intel:** levels.fyi, Glassdoor, Blind, AmbitionBox, LeetCode Discuss interview experiences

### 17.3 Certifications (Optional; Only If They Fit the Timeline)

Interviews matter far more than certificates. If you want one, an **AWS Developer Associate / Solutions Architect Associate** has the best payoff for your AWS gap. Study its material in Week 6, but don't let the exam derail the plan.

---

## Final Notes

1. **Consistency beats intensity.** Twelve weeks of steady work will outperform two frantic weeks.
2. **Depth beats breadth in interviews.** For each topic, be able to go three "why?" levels deep with a real example.
3. **Your best asset is real production experience.** Tie every concept to something you built, measured or fixed, but don't claim anything you can't defend.
4. **Treat early interviews as training data.** Do not skip them out of fear, and do not save all your confidence for the dream company.
5. **Protect your health.** Sleep, exercise and rest days are part of the plan.

*Good luck, Rahul. Revisit and adjust this plan every Sunday based on your results.*
