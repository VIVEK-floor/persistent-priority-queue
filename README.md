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