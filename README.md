# Persistent Priority Queue

A persistent priority queue implementation using a binary min-heap and file-based JSON storage.

## Overview

This project implements a priority queue whose state persists between program executions.

The queue supports:

- Insert
- Extract minimum
- Extract maximum
- Peek minimum
- Peek maximum
- Update priority
- Delete an item
- Check whether the queue is empty

The main implementation is provided in `module.py`.

## Project Structure

```text
persistent-priority-queue/
│
├── module.py          # Main priority queue implementation
├── storage.py         # JSON-based persistent storage
├── test_module.py     # Unit tests
├── data.json          # Persistent queue data
└── README.md          # Project documentation