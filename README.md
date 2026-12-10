# Employee Onboarding (`x_snc_employee_o_0`)

## Problem & Solution

### Problem Statement
Employee onboarding spans multiple independent functions—**HR Onboarding**, **IT Provisioning**, **Information Security**, **Finance & Payroll**, and **Facilities**—working across disconnected queues and varying SLA windows. Without unified tracking tied to joining-date urgency:
- **New Hires** risk arriving on Day-1 without laptops, VPN/repository access, or completed KYC verification.
- **Hiring Managers & HR Leads** lack real-time visibility into cross-team bottlenecks until deadlines have already slipped.
- **Fulfillment Teams** rely on manual follow-ups rather than risk-prioritized task orchestration.

### Solution
**Employee Onboarding (`x_snc_employee_o_0`)** is a scoped ServiceNow application that centralizes onboarding intake, automates workstream task creation, evaluates Day-1 readiness deterministically, triggers idempotent human-in-the-loop escalations, generates Now Assist executive summaries, and surfaces live operational metrics on the **Day-One Readiness Dashboard**.

---

## Technical Architecture & Application Details

- **Application Name:** `Employee Onboarding`
- **Application Scope:** `x_snc_employee_o_0`
- **Portal Entry Point:** Employee Center (`/esc`)

### 1. Data Model (Custom Tables)

| Table Label | Technical Name | Description | Key Fields |
| :--- | :--- | :--- | :--- |
| **Onboarding Case** | `x_snc_employee_o_0_onboarding_case` | Master lifecycle record for each new hire | `number`, `employee`, `hiring_manager`, `role_title`, `department`, `work_location` (`remote`, `hybrid`, `office`), `joining_date`, `onboarding_status` (`new`, `in_progress`, `at_risk`, `completed`), `readiness_score` (0–100), `risk_level` (`low`, `medium`, `high`), `risk_explanation`, `ai_summary`, KYC details (`first_name`, `last_name`, `personal_email`, `contact_number`, `pan_number`) |
| **Onboarding Task** | `x_snc_employee_o_0_onboarding_task` | Workstream tasks and automated escalations linked to a case | `number`, `onboarding_case`, `short_description`, `description`, `workstream`, `criticality`, `due_date`, `avg_completion_days`, `task_status` (`pending`, `in_progress`, `blocked`, `overdue`, `completed`), `assignment_group` (`sys_user_group`) |
| **Onboarding Task Rule** | `x_snc_employee_o_0_onboarding_task_rule` | Configurable rule definitions used to spawn tasks at intake | `role_title`, `department`, `work_location`, `short_description`, `workstream`, `criticality`, `avg_completion_days`, `assignment_group`, `active` |

---

### 2. Core Application Files & Logic

#### Server-Side Scripting
- **Script Include — `OnboardingReadinessEngine` (`x_snc_employee_o_0.OnboardingReadinessEngine`):**
  - `evaluateCase(caseSysId)`: Core entry point invoked on case and task updates.
  - `_getDaysUntilJoining(joiningDateStr)`: Computes calendar days remaining until `joining_date`.
  - **Readiness Score Calculation (`0–100`):** Starts from task completion ratio (`completedTasks / totalTasks`, excluding `[ESCALATION]` tasks) and applies deterministic penalties for blocked tasks (`-20` each), overdue tasks (`-15` each), open critical/high tasks (`-10` each), tight joining windows (`<= 2` days or `<= 5` days below 50% completion), and effort bottlenecks (`avg_completion_days > daysLeft`).
  - **Risk Classification & Explanation (`_buildRiskExplanation`):** Evaluates `low`, `medium`, or `high` risk and writes a plain-English `risk_explanation` identifying blocked, overdue, critical, and bottleneck tasks.
  - **Status Lifecycle Transitions:**
    - Transitions `onboarding_status` to `at_risk` when `risk_level === 'high'`.
    - Automatically transitions `onboarding_status` to `completed` with `readiness_score = 100` and `risk_level = low` when all standard tasks are completed.
  - **Idempotent Escalation (`_ensureEscalationTask` & `_resolveGroupSysId`):** Checks for existing open `[ESCALATION]` tasks (`short_description STARTSWITH '[ESCALATION] '`, `task_status != 'completed'`) before inserting `[ESCALATION] Human-in-the-Loop Readiness Review Required` assigned to `HR Onboarding`, preventing duplicate escalation tasks across repeated record saves.

#### Business Rules & Automation
- **Case Creation Task Rule Generator (Business Rule on `x_snc_employee_o_0_onboarding_case`):** Matches active `x_snc_employee_o_0_onboarding_task_rule` records by role, department, and work location on intake and inserts workstream tasks assigned to fulfillment groups (`HR Onboarding`, `IT Provisioning`, `Information Security`, `Finance & Payroll`, `Facilities`) with computed SLA due dates.
- **Readiness Evaluation Triggers (Business Rules on `x_snc_employee_o_0_onboarding_task` and `x_snc_employee_o_0_onboarding_case`):** Calls `new OnboardingReadinessEngine().evaluateCase(caseSysId)` after insert/update events to keep `readiness_score`, `risk_level`, `risk_explanation`, `onboarding_status`, and escalation state synchronized.

#### Generative AI (Now Assist)
- **Now Assist Skill — `Onboarding Readiness Executive Summary`:** Synthesizes case readiness metrics, pending workstreams, and `risk_explanation` into a structured 3-bullet `ai_summary` on `x_snc_employee_o_0_onboarding_case` covering **Status & Bottlenecks**, **Day-1 Timeline Impact**, and **Recommended Next Action**.

#### Analytics & Dashboards (Platform Analytics / PAR Metadata)
- **Dashboard — `Day-One Readiness Dashboard`** (tracked via `par_dashboard_user_metadata`, `par_dashboard_widget`, and `par_dashboard_canvas` metadata files):
  - **Single-Score KPIs:** `Active Onboarding Cases`, `Completed Cases`, `Open Onboarding Tasks`, `At-Risk Hires`
  - **Visual Breakdowns:** `Department-wise Onboarding Cases`, `Onboarding Case by Status`, `Readiness Score by Employee`, `Pending Tasks by Workstream`

#### Source Control Repository Structure
When synced via ServiceNow Studio Source Control, the repository tracks application metadata under the application `sys_id` directory referenced by `sn_source_control.properties`:
- `sn_source_control.properties` — Maps the repository path to the scoped application directory
- `<app_sys_id>/sys_app_<app_sys_id>.xml` — Application scope definition (`x_snc_employee_o_0`)
- `<app_sys_id>/update/` — Scoped metadata XML files (tables, dictionary entries, Script Includes, Business Rules, ACLs, cross-scope privileges, Now Assist skill configs, and PAR dashboard artifacts)
- `<app_sys_id>/author_elective_update/` — Elective developer configurations and sample/seed metadata
