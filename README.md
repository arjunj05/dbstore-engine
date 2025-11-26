BuzzDB Lab 3

**Overview**
- `buzzdb_lab3.cpp` is a single-file C++ implementation of a minimal B+ tree backed storage engine.
- Components: page abstraction (`SlottedPage`), `StorageManager` (file I/O), `BufferManager` (page cache), a templated `BTree` (inner/leaf nodes), and a test harness.
- Uses `buzzdb.dat` as the on-disk page file.

**Build**
- Compile with:

```bash
g++ -fdiagnostics-color -std=c++17 -O3 -Wall -Werror -Wextra buzzdb_lab3.cpp -o a.out
```

**Run**
- Run all tests / default behavior:

```bash
./a.out
```

- Run a single test by index (e.g. test 7):

```bash
./a.out 7
```

**Notes**
- The file is intentionally self-contained; inspect `buzzdb_lab3.cpp` for implementation details and tests.
- This README is intentionally concise — see the source for specifics.
