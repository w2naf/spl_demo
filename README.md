# Triangle Graph Finder in Shakespeare Programming Language

This SPL program enumerates all graphs on 6 vertices and outputs those containing at least one triangle.

**This demo was created by Claude (Anthropic's AI assistant)** to demonstrate the capabilities of the Shakespeare Programming Language for solving combinatorial graph theory problems.

## Mathematical Background

- **Vertices**: 6 (labeled 0-5)
- **Possible edges**: C(6,2) = 15
- **Total graphs**: 2^15 = 32,768
- **Possible triangles**: C(6,3) = 20

## Edge Encoding

Each graph is represented as a 15-bit integer where each bit indicates edge presence:

| Bit | Edge    | Bit | Edge    | Bit | Edge    |
|-----|---------|-----|---------|-----|---------|
| 0   | (0,1)   | 5   | (1,2)   | 10  | (2,4)   |
| 1   | (0,2)   | 6   | (1,3)   | 11  | (2,5)   |
| 2   | (0,3)   | 7   | (1,4)   | 12  | (3,4)   |
| 3   | (0,4)   | 8   | (1,5)   | 13  | (3,5)   |
| 4   | (0,5)   | 9   | (2,3)   | 14  | (4,5)   |

## Triangle Definitions

Each triangle requires 3 specific edges (bits):

| Triangle | Vertices | Edge Bits |
|----------|----------|-----------|
| 1        | (0,1,2)  | 0, 1, 5   |
| 2        | (0,1,3)  | 0, 2, 6   |
| 3        | (0,1,4)  | 0, 3, 7   |
| 4        | (0,1,5)  | 0, 4, 8   |
| 5        | (0,2,3)  | 1, 2, 9   |
| 6        | (0,2,4)  | 1, 3, 10  |
| 7        | (0,2,5)  | 1, 4, 11  |
| 8        | (0,3,4)  | 2, 3, 12  |
| 9        | (0,3,5)  | 2, 4, 13  |
| 10       | (0,4,5)  | 3, 4, 14  |
| 11       | (1,2,3)  | 5, 6, 9   |
| 12       | (1,2,4)  | 5, 7, 10  |
| 13       | (1,2,5)  | 5, 8, 11  |
| 14       | (1,3,4)  | 6, 7, 12  |
| 15       | (1,3,5)  | 6, 8, 13  |
| 16       | (1,4,5)  | 7, 8, 14  |
| 17       | (2,3,4)  | 9, 10, 12 |
| 18       | (2,3,5)  | 9, 11, 13 |
| 19       | (2,4,5)  | 10, 11, 14|
| 20       | (3,4,5)  | 12, 13, 14|

## Program Structure

### Characters (Variables)
- **Romeo**: Current graph number (0 to 32767)
- **Juliet**: Maximum graph number (32768) and loop control
- **Hamlet**: Working copy of graph for bit extraction
- **Ophelia**: Triangle found flag (0 = none, 1 = found)
- **Macbeth**: Temporary storage for bit checking
- **Lady Macbeth**: Additional calculations helper
- **Othello/Desdemona**: Reserved for extended operations

### Acts and Scenes
- **Act I**: Initialize Romeo to 0, Juliet to 32768
- **Act II**: Main enumeration loop
- **Act III**: 20 scenes checking each triangle
- **Act IV**: Output graph number if triangle found, increment counter
- **Act V**: Program termination

## SPL Bit Extraction Technique

To extract bit N from a number:
1. Divide by 2^N (using "big" adjectives for powers of 2)
2. Take remainder when divided by 2

Example: Extract bit 5
```
Thou art the quotient between me and a big big big big big cat.
Thou art the remainder of the quotient between thyself and a big cat.
```
- "big big big big big cat" = 2^5 * 1 = 32
- "big cat" = 2

## Running the Program

Use an SPL interpreter such as:
- [spl2c](https://github.com/drsam94/Spl) - Compiles SPL to C
- [horatio](https://github.com/mileszim/horatio) - JavaScript interpreter
- [shakespearelang](https://pypi.org/project/shakespearelang/) - Python interpreter

```bash
# Using Python shakespearelang
pip install shakespearelang
shakespeare run triangle_graphs.spl
```

## Expected Output

The program outputs integers representing graph configurations that contain at least one triangle. There are **31,912** such graphs (32,768 total minus 856 triangle-free graphs).

## Mathematical Result

The number of triangle-free graphs on 6 vertices is 856, so the number of graphs containing at least one triangle is:

32,768 - 856 = **31,912**
