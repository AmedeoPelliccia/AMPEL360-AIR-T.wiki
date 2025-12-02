<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Software Documentation</h1>
<p>The <strong>XX-40_Software/</strong> bucket contains all software-related documentation for each ATA chapter, organized into 10 functional bands following DO-178C principles.</p>
<hr>
<h2>Band Structure</h2>
<pre><code class="language-mermaid">flowchart TB
    subgraph SW["XX-40_SOFTWARE/"]
        B00["00_GENERAL"]
        B10["10_CONTROL_LOGIC"]
        B20["20_DIAGNOSTICS_BITE"]
        B30["30_INTERFACES_BUSES"]
        B40["40_APPLICATIONS_HMI"]
        B50["50_SAFETY_SUPERVISION"]
        B60["60_TOOLING_EMULATION"]
        B70["70_TESTS"]
        B80["80_AUTOCODING_CONFIG"]
        B90["90_DATA_MODELS_SCHEMAS"]
        B95["95_NN_INTEGRATION"]
    end
    
    B00 --&gt; B10 --&gt; B20 --&gt; B30 --&gt; B40
    B50 --&gt; B60 --&gt; B70 --&gt; B80 --&gt; B90 --&gt; B95
    
    style B00 fill:#e8f5e9
    style B50 fill:#ffebee
    style B95 fill:#e3f2fd
</code></pre>
<hr>
<h2>Band Definitions</h2>
<h3>Band 00 — General</h3>
<p>Overview, architecture, design rules, safety classification.</p>
<pre><code>XX-40-00_GENERAL/
├── XX-40-00-01_SW_Overview.md
├── XX-40-00-02_SW_Architecture.md
├── XX-40-00-03_SW_Design_Rules.md
├── XX-40-00-04_SW_Safety_Classification.md
└── ASSETS/
    └── DIAGRAMS/
</code></pre>
<p><strong>Content:</strong></p>
<ul>
<li>Software scope and boundaries</li>
<li>Component architecture diagrams</li>
<li>Design standards (MISRA, etc.)</li>
<li>DAL allocation per component</li>
</ul>
<h3>Band 10 — Control Logic</h3>
<p>Core control algorithms and state machines.</p>
<pre><code>XX-40-10_CONTROL_LOGIC/
├── XX-40-10-00_General/
├── XX-40-10-01_Mode_Manager/
├── XX-40-10-02_Controller_A/
└── XX-40-10-03_Controller_B/
</code></pre>
<p><strong>Content:</strong></p>
<ul>
<li>Control law specifications</li>
<li>State machine definitions</li>
<li>Mode transition logic</li>
<li>Simulink/Stateflow models</li>
</ul>
<h3>Band 20 — Diagnostics/BITE</h3>
<p>Built-in test equipment and fault management.</p>
<pre><code>XX-40-20_DIAGNOSTICS_BITE/
├── XX-40-20-01_BITE_Design/
├── XX-40-20-02_Fault_Catalog/
└── XX-40-20-03_Health_Monitoring/
</code></pre>
<p><strong>Content:</strong></p>
<ul>
<li>BITE architecture</li>
<li>Fault detection algorithms</li>
<li>Fault isolation procedures</li>
<li>Health monitoring logic</li>
</ul>
<h3>Band 30 — Interfaces/Buses</h3>
<p>Network stack and bus bindings.</p>
<pre><code>XX-40-30_INTERFACES_BUSES/
├── XX-40-30-01_Network_Stack/
├── XX-40-30-02_AFDX_Bindings/
├── XX-40-30-03_CAN_Bindings/
└── XX-40-30-04_Discrete_IO/
</code></pre>
<p><strong>Content:</strong></p>
<ul>
<li>AFDX virtual link definitions</li>
<li>CAN message catalogs</li>
<li>A429 label assignments</li>
<li>Discrete I/O mapping</li>
</ul>
<h3>Band 40 — Applications/HMI</h3>
<p>User-facing applications and crew interfaces.</p>
<pre><code>XX-40-40_APPLICATIONS_HMI/
├── XX-40-40-01_System_Page/
├── XX-40-40-02_Crew_Alerting/
└── XX-40-40-03_Maintenance_Interface/
</code></pre>
<p><strong>Content:</strong></p>
<ul>
<li>EICAS/ECAM synoptic pages</li>
<li>Crew alerting logic</li>
<li>CMS/CMCS interfaces</li>
<li>EFB applications</li>
</ul>
<h3>Band 50 — Safety Supervision</h3>
<p>Safety monitors and fallback logic.</p>
<pre><code>XX-40-50_SAFETY_SUPERVISION/
├── XX-40-50-01_Safety_Supervisor/
├── XX-40-50-02_Limit_Monitors/
└── XX-40-50-03_Fallback_Logic/
</code></pre>
<p><strong>Content:</strong></p>
<ul>
<li>Safety monitor specifications</li>
<li>Limit checking algorithms</li>
<li>Degraded mode handling</li>
<li>Watchdog implementations</li>
</ul>
<h3>Band 60 — Tooling/Emulation</h3>
<p>Development and test environments.</p>
<pre><code>XX-40-60_TOOLING_EMULATION/
├── XX-40-60-01_SIL_Framework/
├── XX-40-60-02_HIL_Framework/
└── XX-40-60-03_Emulator_Config/
</code></pre>
<p><strong>Content:</strong></p>
<ul>
<li>Software-in-the-loop setup</li>
<li>Hardware-in-the-loop configuration</li>
<li>Plant models</li>
<li>Stimulation tools</li>
</ul>
<h3>Band 70 — Tests</h3>
<p>Test strategy, vectors, and coverage.</p>
<pre><code>XX-40-70_TESTS/
├── XX-40-70-01_Test_Strategy/
├── XX-40-70-02_Test_Vectors/
├── XX-40-70-03_Coverage_Reports/
└── XX-40-70-04_Test_Results/
</code></pre>
<p><strong>Content:</strong></p>
<ul>
<li>Test plans per DAL</li>
<li>Unit test cases</li>
<li>Integration test cases</li>
<li>MC/DC coverage analysis</li>
</ul>
<h3>Band 80 — Autocoding/Config</h3>
<p>Parameter sets and configuration packs.</p>
<pre><code>XX-40-80_AUTOCODING_CONFIG/
├── XX-40-80-01_Parameter_Sets/
├── XX-40-80-02_Config_Packs/
└── XX-40-80-03_Tuning_Data/
</code></pre>
<p><strong>Content:</strong></p>
<ul>
<li>Aircraft configuration parameters</li>
<li>Loadable software parts</li>
<li>Calibration data</li>
<li>Autocode generation rules</li>
</ul>
<h3>Band 90 — Data Models/Schemas</h3>
<p>Signal dictionaries and data definitions.</p>
<pre><code>XX-40-90_DATA_MODELS_SCHEMAS/
├── XX-40-90-01_Signal_Dictionary/
├── XX-40-90-02_Log_Format_Schema/
└── XX-40-90-03_Parameter_Database/
</code></pre>
<p><strong>Content:</strong></p>
<ul>
<li>Signal catalogs (name, type, range, units)</li>
<li>Log file formats</li>
<li>Parameter databases</li>
<li>JSON/XML schemas</li>
</ul>
<h3>Band 95 — NN Integration</h3>
<p>Neural network and ML components.</p>
<pre><code>XX-40-95_NN_INTEGRATION/
├── XX-40-95-01_Model_Specification/
├── XX-40-95-02_Training_Data/
├── XX-40-95-03_Inference_Engine/
└── XX-40-95-04_Safety_Envelope/
</code></pre>
<p><strong>Content:</strong></p>
<ul>
<li>NN architecture specifications</li>
<li>Training dataset documentation</li>
<li>Inference runtime configuration</li>
<li>Safety wrapper definitions</li>
<li>Explainability documentation</li>
</ul>
<hr>
<h2>DAL Allocation</h2>
<p>Software components are classified per DO-178C:</p>

DAL | Failure Condition | Example Systems
-- | -- | --
A | Catastrophic | Flight control laws, fuel isolation
B | Hazardous | Engine control, autopilot
C | Major | ECS control, lighting
D | Minor | IFE, galley systems
E | No Effect | Logging, non-critical diagnostics


<hr>
<h2>Traceability</h2>
<p>Software documentation must maintain traceability:</p>
<pre><code class="language-mermaid">flowchart LR
    SYS["System Requirements&lt;br/&gt;XX-00-03"]
    SW["SW Requirements&lt;br/&gt;XX-40-00"]
    DES["SW Design&lt;br/&gt;XX-40-10/20/30"]
    CODE["Source Code"]
    TEST["Tests&lt;br/&gt;XX-40-70"]
    
    SYS --&gt; SW --&gt; DES --&gt; CODE
    CODE --&gt; TEST
    TEST -.-&gt;|verifies| SW
    TEST -.-&gt;|verifies| DES
</code></pre>
<p>Each band should reference:</p>
<ul>
<li>Parent requirements (from XX-00-03)</li>
<li>Interface definitions (from XX-00-05)</li>
<li>Test cases (in XX-40-70)</li>
</ul>
<hr>
<h2>Example: ATA 53 Fuselage Software</h2>
<pre><code>53-40_SOFTWARE/
├── 53-40-00_GENERAL/
│   ├── 53-40-00-01_SW_Overview.md
│   └── 53-40-00-04_SW_Safety_Classification.md
├── 53-40-10_CONTROL_LOGIC/
│   ├── 53-40-10-01_Anchors_Mode_Manager/
│   ├── 53-40-10-02_CO2_Capture_Controller/      ← BWB-specific
│   └── 53-40-10-03_Battery_TMS_Controller/
├── 53-40-20_DIAGNOSTICS_BITE/
│   └── 53-40-20-01_Fuselage_BITE/
├── 53-40-30_INTERFACES_BUSES/
│   ├── 53-40-30-02_AFDX_Bindings/
│   └── 53-40-30-03_CAN_Bindings/
├── 53-40-50_SAFETY_SUPERVISION/
│   └── 53-40-50-01_Pressure_Monitor/            ← BWB pressure vessel
├── 53-40-70_TESTS/
│   └── 53-40-70-01_Test_Strategy/
├── 53-40-90_DATA_MODELS_SCHEMAS/
│   └── 53-40-90-01_Signal_Dictionary/
└── 53-40-95_NN_INTEGRATION/
    └── 53-40-95-01_Predictive_Maintenance_NN/
</code></pre>
<hr>
<h2>Related Pages</h2>
<ul>
<li>[[OPT-IN Framework]]</li>
<li>[[Technology Subsystems]]</li>
<li>[[Certification Standards]]</li>
<li>[[Naming Conventions]]</li>
</ul></body></html><!--EndFragment-->
</body>
</html>