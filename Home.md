<html>
<body>
<!--StartFragment--><h1 data-start="351" data-end="417">RingFit – Real-Time Lakehouse Architecture for Fitness Ring Data</h1>
<h2 data-start="419" data-end="441">📌 Project Overview</h2>
<p data-start="443" data-end="669"><strong data-start="443" data-end="454">RingFit</strong> is a real-time data engineering project that implements a <strong data-start="513" data-end="539">Lakehouse architecture</strong> using <strong data-start="546" data-end="623">Databricks, Azure ADLS Gen2, Kafka, Azure Data Factory, and Unity Catalog</strong> for a <strong data-start="630" data-end="668">fitness ring manufacturing company</strong>.</p>
<p data-start="671" data-end="944">The fitness ring continuously captures health and activity data from users and streams it to backend systems. This project focuses on building a <strong data-start="816" data-end="869">scalable, secure, and governed analytics platform</strong> while keeping <strong data-start="884" data-end="917">operational systems decoupled</strong> from analytical workloads.</p>
<hr data-start="946" data-end="949">
<h2 data-start="951" data-end="986">🏗️ Project Scope and Background</h2>
<p data-start="988" data-end="1070">RingFit manufactures <strong data-start="1009" data-end="1032">smart fitness rings</strong> worn by end users. These rings track:</p>
<ul data-start="1072" data-end="1155">
<li data-start="1072" data-end="1108">
<p data-start="1074" data-end="1108">Heart rate (high-volume streaming)</p>
</li>
<li data-start="1109" data-end="1127">
<p data-start="1111" data-end="1127">Workout sessions</p>
</li>
<li data-start="1128" data-end="1155">
<p data-start="1130" data-end="1155">Gym entry and exit events</p>
</li>
</ul>
<p data-start="1157" data-end="1261">The data is transmitted in real time to backend systems and later processed for analytics and reporting.</p>
<p data-start="1263" data-end="1283">The objective is to:</p>
<ul data-start="1284" data-end="1468">
<li data-start="1284" data-end="1318">
<p data-start="1286" data-end="1318">Collect batch and streaming data</p>
</li>
<li data-start="1319" data-end="1366">
<p data-start="1321" data-end="1366">Process data using <strong data-start="1340" data-end="1366">Medallion Architecture</strong></p>
</li>
<li data-start="1367" data-end="1411">
<p data-start="1369" data-end="1411">Enforce governance using <strong data-start="1394" data-end="1411">Unity Catalog</strong></p>
</li>
<li data-start="1412" data-end="1468">
<p data-start="1414" data-end="1468">Enable analytics without impacting operational systems</p>
</li>
</ul>
<hr data-start="1470" data-end="1473">
<h2 data-start="1475" data-end="1504">🎯 High-Level Requirements</h2>
<ul data-start="1506" data-end="1749">
<li data-start="1506" data-end="1553">
<p data-start="1508" data-end="1553">Real-time ingestion of fitness ring telemetry</p>
</li>
<li data-start="1554" data-end="1590">
<p data-start="1556" data-end="1590">CDC handling for user profile data</p>
</li>
<li data-start="1591" data-end="1626">
<p data-start="1593" data-end="1626">High-throughput streaming support</p>
</li>
<li data-start="1627" data-end="1660">
<p data-start="1629" data-end="1660">Secure and governed data access</p>
</li>
<li data-start="1661" data-end="1696">
<p data-start="1663" data-end="1696">Cost-controlled compute resources</p>
</li>
<li data-start="1697" data-end="1749">
<p data-start="1699" data-end="1749">Separation of operational and analytical pipelines</p>
</li>
</ul>
<hr data-start="1751" data-end="1754">
<h2 data-start="1756" data-end="1774">📊 Data Sources</h2>
<h3 data-start="1776" data-end="1828">Dataset 1 – Ring Device Registration (Azure SQL)</h3>
<ul data-start="1829" data-end="1946">
<li data-start="1829" data-end="1847">
<p data-start="1831" data-end="1847">User ID creation</p>
</li>
<li data-start="1848" data-end="1883">
<p data-start="1850" data-end="1883">Fitness Ring Device ID generation</p>
</li>
<li data-start="1884" data-end="1919">
<p data-start="1886" data-end="1919">Hardware address (Ring UID / MAC)</p>
</li>
<li data-start="1920" data-end="1946">
<p data-start="1922" data-end="1946">Stored in cloud database</p>
</li>
</ul>
<hr data-start="1948" data-end="1951">
<h3 data-start="1953" data-end="1995">Dataset 2 – User Profile (Kafka – CDC)</h3>
<ul data-start="1996" data-end="2083">
<li data-start="1996" data-end="2028">
<p data-start="1998" data-end="2028">Created via RingFit mobile app</p>
</li>
<li data-start="2029" data-end="2083">
<p data-start="2031" data-end="2047">CDC event types:</p>
<ul data-start="2050" data-end="2083">
<li data-start="2050" data-end="2057">
<p data-start="2052" data-end="2057"><code data-start="2052" data-end="2057">new</code></p>
</li>
<li data-start="2060" data-end="2070">
<p data-start="2062" data-end="2070"><code data-start="2062" data-end="2070">update</code></p>
</li>
<li data-start="2073" data-end="2083">
<p data-start="2075" data-end="2083"><code data-start="2075" data-end="2083">delete</code></p>
</li>
</ul>
</li>
</ul>
<hr data-start="2085" data-end="2088">
<h3 data-start="2090" data-end="2131">Dataset 3 – Heart Rate Stream (Kafka)</h3>
<ul data-start="2132" data-end="2204">
<li data-start="2132" data-end="2155">
<p data-start="2134" data-end="2155">Continuous BPM events</p>
</li>
<li data-start="2156" data-end="2182">
<p data-start="2158" data-end="2182">High volume, low latency</p>
</li>
<li data-start="2183" data-end="2204">
<p data-start="2185" data-end="2204">Real-time ingestion</p>
</li>
</ul>
<hr data-start="2206" data-end="2209">
<h3 data-start="2211" data-end="2253">Dataset 4 – Gym Login / Logout (Kafka)</h3>
<ul data-start="2254" data-end="2345">
<li data-start="2254" data-end="2298">
<p data-start="2256" data-end="2298">Detected via ring scanners at partner gyms</p>
</li>
<li data-start="2299" data-end="2345">
<p data-start="2301" data-end="2345">Login and logout captured as separate events</p>
</li>
</ul>
<hr data-start="2347" data-end="2350">
<h3 data-start="2352" data-end="2392">Dataset 5 – Workout Sessions (Kafka)</h3>
<ul data-start="2393" data-end="2458">
<li data-start="2393" data-end="2430">
<p data-start="2395" data-end="2430">Start and stop events from the ring</p>
</li>
<li data-start="2431" data-end="2458">
<p data-start="2433" data-end="2458">Workout metadata captured</p>
</li>
</ul>
<hr data-start="2460" data-end="2463">
<h2 data-start="2465" data-end="2510">⚙️ Operational Requirements (Out of Scope)</h2>
<p data-start="2512" data-end="2559">These are <strong data-start="2522" data-end="2558">not implemented in the Lakehouse</strong>:</p>
<ol data-start="2561" data-end="2730">
<li data-start="2561" data-end="2640">
<p data-start="2564" data-end="2585"><strong data-start="2564" data-end="2585">User Profile Sync</strong></p>
<ul data-start="2589" data-end="2640">
<li data-start="2589" data-end="2640">
<p data-start="2591" data-end="2640">Kafka CDC → Cloud DB sync via operational service</p>
</li>
</ul>
</li>
<li data-start="2642" data-end="2730">
<p data-start="2645" data-end="2674"><strong data-start="2645" data-end="2674">Gym Session Consolidation</strong></p>
<ul data-start="2678" data-end="2730">
<li data-start="2678" data-end="2730">
<p data-start="2680" data-end="2730">Login + Logout merged into a single session record</p>
</li>
</ul>
</li>
</ol>
<p data-start="2732" data-end="2804">➡ Best practice: Operational workloads are <strong data-start="2775" data-end="2788">decoupled</strong> from analytics.</p>
<hr data-start="2806" data-end="2809">
<h2 data-start="2811" data-end="2844">🗄️ Storage Design (ADLS Gen2)</h2>
<pre class="overflow-visible! px-0!" data-start="2846" data-end="3141"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span>/data_zone           → Raw ingested data (landing zone)
/chkpt_zone          → Streaming checkpoints
/bronze_db           → Bronze Delta tables
/silver_db           → Silver curated tables
/gold_db             → Gold business datasets
/ringfit-metastore-root → Unity Catalog metadata
</span></span></code></div></div></pre>
<ul data-start="3143" data-end="3243">
<li data-start="3143" data-end="3197">
<p data-start="3145" data-end="3197">High durability and encryption provided by ADLS Gen2</p>
</li>
<li data-start="3198" data-end="3243">
<p data-start="3200" data-end="3243">No direct access to Silver/Gold directories</p>
</li>
</ul>
<hr data-start="3245" data-end="3248">
<h2 data-start="3250" data-end="3284">🔐 Data Security Implementation</h2>
<h3 data-start="3286" data-end="3319">Governance with Unity Catalog</h3>
<p data-start="3321" data-end="3379">All data access flows through <strong data-start="3351" data-end="3368">Unity Catalog</strong>, ensuring:</p>
<ul data-start="3381" data-end="3448">
<li data-start="3381" data-end="3410">
<p data-start="3383" data-end="3410">Fine-grained access control</p>
</li>
<li data-start="3411" data-end="3433">
<p data-start="3413" data-end="3433">Centralized metadata</p>
</li>
<li data-start="3434" data-end="3448">
<p data-start="3436" data-end="3448">Auditability</p>
</li>
</ul>
<h3 data-start="3450" data-end="3466">Access Model</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Layer | Access
-- | --
data_zone | Read-only
chkpt_zone | Read/Write
Bronze | Read/Write
Silver | Read/Write
Gold | Read-only (Analysts)

</div></div>
<hr data-start="3637" data-end="3640">
<h2 data-start="3642" data-end="3665">🧠 Resource Policies</h2>
<p data-start="3667" data-end="3701">To control cost and compute usage:</p>
<ul data-start="3703" data-end="3845">
<li data-start="3703" data-end="3732">
<p data-start="3705" data-end="3732">Restricted cluster creation</p>
</li>
<li data-start="3733" data-end="3759">
<p data-start="3735" data-end="3759">Auto-termination enabled</p>
</li>
<li data-start="3760" data-end="3784">
<p data-start="3762" data-end="3784">Approved VM types only</p>
</li>
<li data-start="3785" data-end="3813">
<p data-start="3787" data-end="3813">Job clusters for pipelines</p>
</li>
<li data-start="3814" data-end="3845">
<p data-start="3816" data-end="3845">Shared clusters for analytics</p>
</li>
</ul>
<hr data-start="3847" data-end="3850">
<h2 data-start="3852" data-end="3885">🔄 Data Ingestion Architecture</h2>
<h3 data-start="3887" data-end="3915">Cloud Database Ingestion</h3>
<ul data-start="3916" data-end="4004">
<li data-start="3916" data-end="3945">
<p data-start="3918" data-end="3945">Azure Data Factory with CDC</p>
</li>
<li data-start="3946" data-end="4004">
<p data-start="3948" data-end="4004">Writes to <code data-start="3958" data-end="3979">/data_zone/reg-user</code> and <code data-start="3984" data-end="4004">/data_zone/gym-log</code></p>
</li>
</ul>
<h3 data-start="4006" data-end="4025">Kafka Ingestion</h3>
<ul data-start="4026" data-end="4165">
<li data-start="4026" data-end="4053">
<p data-start="4028" data-end="4053">Kafka ADLS Sink Connector</p>
</li>
<li data-start="4054" data-end="4122">
<p data-start="4056" data-end="4063">Topics:</p>
<ul data-start="4066" data-end="4122">
<li data-start="4066" data-end="4080">
<p data-start="4068" data-end="4080">User Profile</p>
</li>
<li data-start="4083" data-end="4102">
<p data-start="4085" data-end="4102">Heart Rate Stream</p>
</li>
<li data-start="4105" data-end="4122">
<p data-start="4107" data-end="4122">Workout Session</p>
</li>
</ul>
</li>
<li data-start="4123" data-end="4165">
<p data-start="4125" data-end="4165">Output: JSON files in <code data-start="4147" data-end="4165">/data_zone/kafka</code></p>
</li>
</ul>
<p data-start="4167" data-end="4239">➡ Ingestion pipelines are <strong data-start="4193" data-end="4212">fully decoupled</strong> from Lakehouse processing.</p>
<hr data-start="4241" data-end="4244">
<h2 data-start="4246" data-end="4271">🥉 Bronze Layer Design</h2>
<ul data-start="4273" data-end="4430">
<li data-start="4273" data-end="4301">
<p data-start="4275" data-end="4301">Raw replica of source data</p>
</li>
<li data-start="4302" data-end="4338">
<p data-start="4304" data-end="4338">No transformation or deduplication</p>
</li>
<li data-start="4339" data-end="4373">
<p data-start="4341" data-end="4373">Uses <strong data-start="4346" data-end="4373">Kafka Multiplex Pattern</strong></p>
</li>
<li data-start="4374" data-end="4430">
<p data-start="4376" data-end="4430">Single Spark job loads all Kafka topics into one table</p>
</li>
</ul>
<hr data-start="4432" data-end="4435">
<h2 data-start="4437" data-end="4462">🥈 Silver Layer Design</h2>
<p data-start="4464" data-end="4508">Creates <strong data-start="4472" data-end="4507">five high-quality entity tables</strong>:</p>
<ol data-start="4510" data-end="4617">
<li data-start="4510" data-end="4529">
<p data-start="4513" data-end="4529">Registered Users</p>
</li>
<li data-start="4530" data-end="4560">
<p data-start="4533" data-end="4560">User Profiles (CDC handled)</p>
</li>
<li data-start="4561" data-end="4581">
<p data-start="4564" data-end="4581">Heart Rate Events</p>
</li>
<li data-start="4582" data-end="4597">
<p data-start="4585" data-end="4597">Gym Sessions</p>
</li>
<li data-start="4598" data-end="4617">
<p data-start="4601" data-end="4617">Workout Sessions</p>
</li>
</ol>
<p data-start="4619" data-end="4628">Includes:</p>
<ul data-start="4629" data-end="4700">
<li data-start="4629" data-end="4644">
<p data-start="4631" data-end="4644">Deduplication</p>
</li>
<li data-start="4645" data-end="4662">
<p data-start="4647" data-end="4662">CDC merge logic</p>
</li>
<li data-start="4663" data-end="4679">
<p data-start="4665" data-end="4679">Data cleansing</p>
</li>
<li data-start="4680" data-end="4700">
<p data-start="4682" data-end="4700">Schema enforcement</p>
</li>
</ul>
<hr data-start="4702" data-end="4705">
<h2 data-start="4707" data-end="4730">🥇 Gold Layer Design</h2>
<p data-start="4732" data-end="4767">Business-ready analytical datasets:</p>
<ul data-start="4769" data-end="4870">
<li data-start="4769" data-end="4784">
<p data-start="4771" data-end="4784">User Age Bins</p>
</li>
<li data-start="4785" data-end="4805">
<p data-start="4787" data-end="4805">Completed Workouts</p>
</li>
<li data-start="4806" data-end="4827">
<p data-start="4808" data-end="4827">Workout BPM Summary</p>
</li>
<li data-start="4828" data-end="4847">
<p data-start="4830" data-end="4847">Gym Visit Summary</p>
</li>
<li data-start="4848" data-end="4870">
<p data-start="4850" data-end="4870">Health Trend Metrics</p>
</li>
</ul>
<p data-start="4872" data-end="4881">Supports:</p>
<ul data-start="4882" data-end="4939">
<li data-start="4882" data-end="4896">
<p data-start="4884" data-end="4896">Aggregations</p>
</li>
<li data-start="4897" data-end="4904">
<p data-start="4899" data-end="4904">Joins</p>
</li>
<li data-start="4905" data-end="4916">
<p data-start="4907" data-end="4916">Datamarts</p>
</li>
<li data-start="4917" data-end="4939">
<p data-start="4919" data-end="4939">Optional star schema</p>
</li>
</ul>
<hr data-start="4941" data-end="4944">
<h2 data-start="4946" data-end="4971">🧩 Unity Catalog Setup</h2>
<h3 data-start="4973" data-end="4984">Catalog</h3>
<pre class="overflow-visible! px-0!" data-start="4985" data-end="5008"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">ringfit_catalog</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="5010" data-end="5021">Schemas</h3>
<pre class="overflow-visible! px-0!" data-start="5022" data-end="5048"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">bronze</span></span><span>
silver
gold
</span></span></code></div></div></pre>
<h3 data-start="5050" data-end="5062">Security</h3>
<ul data-start="5063" data-end="5210">
<li data-start="5063" data-end="5168">
<p data-start="5065" data-end="5084">Group-based access:</p>
<ul data-start="5087" data-end="5168">
<li data-start="5087" data-end="5113">
<p data-start="5089" data-end="5113"><code data-start="5089" data-end="5113">ringfit_data_engineers</code></p>
</li>
<li data-start="5116" data-end="5141">
<p data-start="5118" data-end="5141"><code data-start="5118" data-end="5141">ringfit_data_analysts</code></p>
</li>
<li data-start="5144" data-end="5168">
<p data-start="5146" data-end="5168"><code data-start="5146" data-end="5168">ringfit_ml_engineers</code></p>
</li>
</ul>
</li>
<li data-start="5169" data-end="5210">
<p data-start="5171" data-end="5210">Row and column-level security supported</p></li></ul><!--EndFragment-->
</body>
</html>
RingFit – End-to-End Real-Time Lakehouse Architecture

This diagram mirrors the full system view shown in your document.

Diagram
flowchart TB
    subgraph Sources
        Ring[Fitness Ring]
        App[RingFit Mobile App]
        Gym[Fitness Center Scanners]
        DB[(Azure SQL<br/>Cloud DB)]
    end

    subgraph Streaming
        Kafka[Kafka Topics]
    end

    subgraph Ingestion
        ADF[Azure Data Factory<br/>CDC Pipelines]
        Sink[Kafka ADLS<br/>Sink Connector]
    end

    subgraph Storage["Azure ADLS Gen2"]
        DataZone[/data_zone/]
        Chkpt[/chkpt_zone/]
        Meta[/ringfit-metastore-root/]
    end

    subgraph Databricks
        Bronze[Bronze Layer<br/>Delta Tables]
        Silver[Silver Layer<br/>Curated Tables]
        Gold[Gold Layer<br/>Analytics & Datamarts]
    end

    subgraph Governance
        UC[Unity Catalog]
    end

    Ring --> Kafka
    App --> Kafka
    Gym --> Kafka
    DB --> ADF

    Kafka --> Sink
    Sink --> DataZone
    ADF --> DataZone

    DataZone --> Bronze
    Bronze --> Silver
    Silver --> Gold

    Bronze --> Chkpt

    UC --> Bronze
    UC --> Silver
    UC --> Gold

2️⃣ RingFit Storage & Medallion Architecture

This closely resembles the storage design diagram in your document.

Diagram
flowchart LR
    ADLS[Azure ADLS Gen2]

    ADLS --> DZ[data_zone<br/>Raw Landing]
    ADLS --> CP[chkpt_zone<br/>Streaming State]
    ADLS --> BR[bronze_db]
    ADLS --> SI[silver_db]
    ADLS --> GO[gold_db]
    ADLS --> MS[ringfit-metastore-root<br/>Unity Catalog]

    DZ --> BR
    BR --> SI
    SI --> GO

3️⃣ Decoupled Ingestion vs Lakehouse Processing

This diagram reflects the “decouple ingestion from lakehouse” concept in your document.

Diagram
flowchart TB
    subgraph Ingestion_Pipelines["Ingestion Layer (Independent)"]
        ADF[Azure Data Factory]
        Sink[Kafka ADLS Sink]
    end

    subgraph Landing["Landing Zone"]
        DZ[data_zone]
    end

    subgraph Lakehouse["Databricks Lakehouse"]
        Bronze
        Silver
        Gold
    end

    ADF --> DZ
    Sink --> DZ

    DZ --> Bronze
    Bronze --> Silver
    Silver --> Gold

4️⃣ Unity Catalog – Security & Access Control Flow

This mirrors the governance explanation diagram from your document.

Diagram
flowchart LR
    Users[Users & Spark Jobs]
    UC[Unity Catalog]

    Users --> UC
    UC --> DZ[data_zone<br/>Read Only]
    UC --> BR[Bronze DB<br/>RW]
    UC --> SI[Silver DB<br/>RW]
    UC --> GO[Gold DB<br/>Read Only]

5️⃣ Kafka Multiplex Bronze Ingestion

This diagram visually explains the Kafka multiplex pattern mentioned in your design.

Diagram
flowchart LR
    K1[User Profile Topic]
    K2[Heart Rate Topic]
    K3[Workout Topic]

    Spark[Single Spark<br/>Streaming Job]

    Bronze[Bronze Kafka<br/>Multiplex Table]

    K1 --> Spark
    K2 --> Spark
    K3 --> Spark

    Spark --> Bronze

6️⃣ Resource & Compute Governance (Databricks)

This matches the resource policy / cluster control section.

Diagram
flowchart TB
    Users[Developers & Analysts]

    subgraph Databricks
        Policies[Cluster Policies]
        JobC[Job Clusters]
        SharedC[Shared Clusters]
    end

    Users --> Policies
    Policies --> JobC
    Policies --> SharedC