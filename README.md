# Persistent Priority Queue

A persistent priority queue implementation using a binary min-heap
and file-based JSON storage.

## Overview

This project implements a priority queue whose state persists
between program executions.

The queue supports:

- Insert
- Extract minimum
- Extract maximum
- Peek minimum
- Peek maximum
- Update priority
- Delete an item
- Check whether the queue is empty

## Real‑World Use Cases

Priority queues are widely used in scenarios where tasks or resources must be processed based on importance:
- Task Scheduling: Execute higher‑priority jobs first in operating systems or workflow managers.  
- Job Queues: Manage background tasks in web applications (e.g., sending emails, processing uploads).  
- Resource Allocation: Assign limited resources (like CPU time or bandwidth) to the most critical tasks.  
- Networking: Prioritize packets in routers for quality of service.

## Project Structure

```text
persistent-priority-queue/
├── module.py
├── storage.py
├── test_module.py
├── data.json
└── README.md

```bash
git add README.md
