<div align="center">

<sub>HELM GROUP　 /　 ACCOUNTING TECHNOLOGY　 /　 FREEPORT, IL</sub>

# Bradley Matera

**ERP Support Specialist**

<kbd>Viewpoint Vista</kbd>　<kbd>SQL Server</kbd>　<kbd>Crystal Reports</kbd>　<kbd>SSRS</kbd>　<kbd>Power Platform</kbd>

</div>

---

I used to work on roofs. Now I support the software that tracks construction work at **Helm Group**. I help accounting and operations teams troubleshoot Vista, trace report totals back to the source and automate repetitive paperwork.

## Where did the extra ten hours come from?

Say a crew logged six hours in the morning and four in the afternoon. Vista shows ten hours, but the job cost report shows twenty. Here’s one way that can happen.

```mermaid
flowchart LR
    A["Morning · 6 h"] --> C["Two matches · 12 h"]
    B["Afternoon · 4 h"] --> D["Two matches · 8 h"]
    C --> E["Report · 20 h"]
    D --> E
    A --> F["Time entries · 10 h"]
    B --> F
    classDef source fill:#082a40,stroke:#4fbbca,color:#f1fbff
    classDef duplicate fill:#fff0cc,stroke:#d69218,color:#533200
    classDef total fill:#903a18,stroke:#ed9854,color:#ffffff
    classDef actual fill:#09594f,stroke:#49caba,color:#ffffff
    class A,B source
    class C,D duplicate
    class E total
    class F actual
```

*Illustrative example using sample data.*

Each time entry matched two rows in a second table. The report added up all four rows. I’d start by finding the join that doubled the hours.

| Check | What I look for |
| :--- | :--- |
| **01　Vista** | Are we looking at the same company, job, phase and pay period? |
| **02　SQL Server** | Using read-only T-SQL, where does one time entry first turn into two rows? Does the join include the company and the rest of the key? |
| **03　Reporting** | Do the detail lines and totals agree with Vista? Does the fix hold up on a second job? |

## What I’m working on at Helm

**ERP support workbench**  
I’m putting verified SQL examples, troubleshooting notes and Employee Portal checklists in SharePoint so another person can pick up where I left off.

**Construction accounting and reporting**  
I maintain Crystal Reports and build SSRS reports. I’m learning how payroll, billing and job costs fit together, especially when a pay period crosses year-end.

**Document automation**  
I’m using Power Automate, Copilot Studio and OCR to extract information and assemble documents in Microsoft 365. I use explicit rules to match records and check amounts.

**AI at Helm**  
I write an internal newsletter for coworkers about practical uses of AI, where it can go wrong and how to check the results.

<details>
<summary><strong>Working with me on a Vista issue?</strong></summary>

Send the screen or report name, the filters you used, what you expected and what you saw. If you can reproduce it, include the shortest steps that get you there.

Please use internal support channels for screenshots, payroll details, job numbers and company records.

</details>

---

<div align="center">

**B.S. in Web Development**  
<sub>AWS Certified Solutions Architect – Associate　 •　 AWS Certified AI Practitioner</sub>

</div>
