# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with this repository.

## Project Overview

This is a demonstration project showcasing a Shakespeare Programming Language (SPL) implementation that solves a combinatorial graph theory problem: enumerating all graphs on 6 vertices that contain at least one triangle.

## Key Files

- `triangle_graphs.spl` - The main SPL program
- `README.md` - Documentation explaining the algorithm and SPL mechanics

## SPL Syntax Notes

When modifying the SPL code:

- Characters (variables) must be declared in the dramatis personae at the top
- Only 2 characters can be on stage at once
- "big" multiplies by 2 (use for powers of 2)
- "cat" = 1, "pig" = -1 (or any positive/negative noun)
- "Remember thyself" pushes to stack, "Recall thy thoughts" pops
- "Open your heart" outputs a number
- Scene/Act jumps use "let us proceed to"

## Running the Program

```bash
# Using Python shakespearelang
pip install shakespearelang
shakespeare run triangle_graphs.spl
```

## Mathematical Context

- 6 vertices, 15 possible edges, 20 possible triangles
- 32,768 total graphs, 31,912 contain at least one triangle
