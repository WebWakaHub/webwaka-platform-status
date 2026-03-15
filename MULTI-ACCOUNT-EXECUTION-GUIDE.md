# WebWaka OS v4 - Multi-Account Execution Guide

This guide explains how to spawn and manage parallel Manus windows to execute the 26-epic sequence simultaneously.

## System Architecture

The parallel implementation system uses a central queue (`queue.json`) in the `webwaka-platform-status` repository to coordinate multiple Manus instances. This ensures:
1. No overlap or duplicate work
2. Exact priority order is maintained
3. Global progress tracking

## How to Spawn Parallel Windows

To maximize implementation speed while maintaining 100% thoroughness, follow these steps:

### Step 1: Open Multiple Windows
Open 3-5 separate browser windows or tabs, each logged into a Manus instance.

### Step 2: Initialize Each Instance
In each new window, paste the following prompt to initialize the instance as a worker node:

```text
ACTIVATE PARALLEL WORKER NODE.

Your task is to join the WebWaka OS v4 parallel implementation factory.
1. Check the queue at /tmp/webwaka-platform-status/queue.json
2. Find the FIRST epic with status "PENDING"
3. Claim it by updating its status to "IN_PROGRESS" and setting "assigned_to" to your instance ID
4. Execute the epic with 100% thoroughness (7 Invariants, 5-Layer QA)
5. When complete, update status to "DONE" and automatically claim the next "PENDING" epic

Do not wait for further instructions. Begin immediately by checking the queue.
```

### Step 3: Monitor Progress
You can monitor the global progress by checking the `queue.json` file or by running a simple script to visualize the status.

## Worker Node Protocol

Every Manus instance MUST follow this strict protocol:

1. **Check Queue:** Read `queue.json` before starting any work.
2. **Claim Epic:** Update `queue.json` to lock the epic (`IN_PROGRESS`).
3. **Execute:** Implement the epic with 100% thoroughness (no shortcuts).
4. **Verify:** Run 5-Layer QA and ensure 7 Invariants compliance.
5. **Complete:** Update `queue.json` to `DONE` and set `progress_percentage` to 100.
6. **Auto-Queue:** Immediately loop back to Step 1 to claim the next epic.

## Critical Mandates for All Nodes

- **Thoroughness > Speed:** Never skip tests, documentation, or edge cases.
- **NO assumptions:** Always consult the Blueprint and Roadmap.
- **Nigeria-First:** Integrate Yournotify/Termii/Paystack where applicable.
- **Reuse Cores:** Leverage `webwaka-core`, `webwaka-commerce`, `webwaka-transport`, and `webwaka-cross-cutting`.
