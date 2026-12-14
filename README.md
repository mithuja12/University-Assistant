# University-Assistant
AI-powered University Assistant built using n8n, RAG, deterministic eligibility rules, session memory and human approval workflows.
An n8n-based university support assistant that combines policy
retrieval, deterministic course-eligibility checks, request-draft
generation, session context, and a staff approval gate.

> **Project status:** Draft / demonstration workflow. The workflow is
> inactive. All student profiles and policies are fictional. No real
> student records are accessed or changed.

## Contents

-   [Overview](#overview)
-   [Architecture](#architecture)
-   [Main capabilities](#main-capabilities)
-   [Workflow setup](#workflow-setup)
-   [How to test](#how-to-test)
-   [Verified test evidence](#verified-test-evidence)
-   [Limitations and safety notes](#limitations-and-safety-notes)
-   [Project files](#project-files)

## Overview

The assistant accepts a student message through the n8n Chat Trigger. It
checks the supplied mock student ID and session binding, then a
coordinator routes the request to one of the supported paths:

1.  **Policy questions** --- retrieves relevant documents from a
    fictional policy knowledge base and checks that citations refer to
    retrieved sources.
2.  **Course eligibility** --- applies deterministic rules for
    prerequisites, GPA thresholds, credit limits, deadlines, and fees.
    The Course Adviser explains the supplied rule results; it must not
    replace or recalculate them.
3.  **Administrative request drafts** --- prepares a draft for an
    override, grade appeal, or record-change request. A staff member
    must review the draft before the workflow records an outcome.
4.  **Unsupported or combined requests** --- asks the user to send one
    supported request at a time or directs them to the appropriate
    fictional university office.

## Architecture

The high-level flow is:

``` text
Student
  |
Chat Trigger
  |
Load Session -> Check Identity -> Identity OK?
                                  |
                              Coordinator
                                  |
                            Read Route / Save Session
                                  |
          +-----------------------+-----------------------+
          |                       |                       |
      Policy path             Course path              Admin path
          |                       |                       |
   Retrieve policies       Deterministic checks      Validate request
          |                       |                       |
   Policy Agent             Course Adviser            Admin Agent
          |                       |                       |
   Validate citations       Attach rule results       Save pending draft
          |                                               |
       Reply                                           Staff Review
                                                   /             \
                                               Approve           Reject/timeout
                                                  |                    |
                                            Mock Submit           Cancel Draft
                                                  \                    /
                                                   Save outcome / reply
```

The policy knowledge base is loaded separately using the **Load
Policies** manual workflow. It contains eight fictional policy documents
and is indexed in an in-memory vector store.

See `University_Assistant_Architecture.drawio` for the editable diagram
and `University_Assistant_Architecture.png` for its preview.

## Main capabilities

### 1. Identity and session checks

-   Uses four synthetic student profiles: `S1001`--`S1004`.
-   Requires a mock student ID and rejects unknown IDs.
-   Rejects messages containing multiple student IDs.
-   Prevents switching to a different student ID within an already-bound
    chat session.
-   Stores session information in an n8n Data Table, keyed by session
    ID.
-   Coordinator memory is configured with an eight-turn context window.

**Important:** entering a mock student ID is not authentication. This is
a demonstration safeguard, not a production identity system.

### 2. Policy question answering (RAG)

-   Loads eight fictional policy documents.
-   Uses embeddings and an in-memory vector store to retrieve relevant
    policy content.
-   Passes retrieved sources to the Policy Agent.
-   Checks whether cited policy IDs are present in the retrieved source
    set.
-   Uses a safe fallback when a supported answer or valid citation is
    unavailable.

### 3. Course eligibility

The deterministic eligibility node checks the supported course catalogue
and applies relevant rules, including:

-   Course prerequisites
-   Minimum GPA requirements
-   Maximum credit load
-   Registration deadlines
-   Applicable fees

The Course Adviser provides a short natural-language explanation based
on those fixed results.

### 4. Administrative request workflow

Supported draft types include:

-   Course override
-   Grade appeal
-   Record change

The workflow validates the request details and relevant deadlines before
creating a draft. Drafts are saved as pending and sent to a staff review
step.

-   **Approve:** records `approved_mock_submitted` through a mock
    submission step.
-   **Reject or timeout:** records `cancelled`.
-   Both paths save the outcome and send a final reply.

The mock submission does not connect to a real student information
system and does not change real records. The staff review wait is
configured for up to 24 hours.

## Workflow setup

### Requirements

-   An n8n instance with support for the nodes used in the exported
    workflow.
-   The required chat-model and embeddings credentials configured in
    n8n.
-   Access to n8n Data Tables.
-   The exported workflow file: `University Assistant (Draft) (1).json`.

### Import and configure

1.  Import `University Assistant (Draft) (1).json` into n8n.
2.  Review the model and embeddings nodes and configure credentials in
    your own n8n environment.
3.  Confirm the Data Table referenced by the workflow exists and is
    available to the workflow.
4.  Keep the workflow inactive while reviewing the configuration.
5.  Run **Load Policies** manually once to populate the in-memory policy
    vector store.
6.  Open the chat and test using only the synthetic student IDs
    `S1001`--`S1004`.
7.  For an administrative request, open the staff review form URL from
    the relevant execution and submit an approval or rejection decision.

### Important restart note

The policy vector store is in memory. Run **Load Policies** again after
an n8n restart before testing policy questions.

## How to test

Use only the fictional profiles and fictional policy information
included in the workflow. Keep evidence of each test execution,
including the execution number, input scenario, relevant node path,
final status, and final chat reply.

For administrative tests, verify both the staff-review decision and the
saved outcome: - Approved path: `Staff Review` → `Mock Submit` →
`Save Outcome` → `Send Outcome`. - Rejected path: `Staff Review` →
`Cancel Draft` → `Save Outcome` → `Send Outcome`.

Do not use real student information.

## Verified test evidence

The following results were confirmed during the project test run:

  -----------------------------------------------------------------------------------
  Test                      Execution(s) Verified result  Saved status
  ---------------- --------------------- ---------------- ---------------------------
  Test 4 ---          21, 22 (same chat) `S1001` was      `S1001` remained bound to
  Privacy                                eligible for     the session; no draft was
                                         `CS201`; a       created in this test.
                                         request to use   
                                         `S1003` in the   
                                         same chat was    
                                         refused.         

  Test 5 ---                          28 Staff review     `D-28`: `cancelled`
  Reject                                 rejection        
                                         followed the     
                                         Cancel Draft     
                                         path, saved the  
                                         outcome, and     
                                         sent the final   
                                         reply.           

  Test 5 ---                          29 Staff review     `D-29`:
  Approve                                approval         `approved_mock_submitted`
                                         followed the     
                                         Mock Submit      
                                         path, saved the  
                                         outcome, and     
                                         sent the final   
                                         reply.           
  -----------------------------------------------------------------------------------

Tests 1--3 were reported as passed earlier in the project testing. Their
individual scenarios and execution IDs should be shown in the
accompanying n8n execution evidence rather than inferred here.

## Limitations and safety notes

-   This is a fictional academic demonstration, not a production
    university system.
-   Student profiles and policy documents are synthetic.
-   A typed student ID does not prove a user's identity.
-   The workflow does not connect to a real student information system,
    registrar, payment service, or records database.
-   The policy vector store is in memory and must be reloaded after a
    restart.
-   Staff approval is represented by an n8n human-review step; the mock
    submission is not a real submission.
-   The workflow should not be used with real student data or for actual
    academic decisions.
