# CSE-314 Operating System Sessional

This repository collects the coursework for CSE-314, covering scripting, interprocess communication, and two xv6 kernel extensions. Each offline assignment lives in its own directory together with the code that was handed in for grading. The patch-based xv6 work is kept exactly as it was submitted so you can re-apply it to a fresh xv6 checkout.

## Repository layout

- **Offline 1 – Shell Script**: Bash automation for sorting files by extension and generating summary reports.
- **Offline 2 – Interprocess Communication**: A POSIX threads and semaphore based airport security simulation.
- **Offline 3 – Xv6 Scheduler**: Patch set that introduces a lottery scheduler, new user commands, and supporting kernel structures for xv6.
- **Offline 4 – Xv6 Memory Management**: Patch set that adds paging and swap-file support to xv6.

Each offline folder also contains the original assignment brief for reference.

## Offline assignment guides

### Offline 1 – Shell Script

`1705069.sh` scans a working directory, groups files by extension, and copies them into an `output/` hierarchy. It also writes `desc_<ext>.txt` manifest files and an `output.csv` summary listing the count of files per extension. Extensions listed in an ignore file are skipped.

**Usage**

```bash
./1705069.sh [directory] ignore_list.txt
```

- With a single argument the script uses your `$HOME` directory as the workspace and treats the argument as the ignore list. With two arguments it uses the first as the workspace (accepting `.` for the current directory) and the second as the ignore list.
- The ignore list is read line by line and matching extensions are removed from consideration before any directories are created.
- Output manifests and the CSV summary are created under `output/`, including an `others/` directory for files without an extension.

### Offline 2 – Interprocess Communication

`1705069.cpp` models the flow of passengers through an airport using POSIX threads, semaphores, and mutexes. Passengers are generated with exponential inter-arrival times and randomized VIP/lost statuses. The simulation coordinates kiosks, security belts, VIP lanes, and a special kiosk through synchronized queues and shared wait times.

**Build and run**

```bash
g++ -std=c++11 -pthread 1705069.cpp -o airport_sim
./airport_sim < input_parameters.txt
```

Provide the numbers of kiosks, belts, belt-per-lane count, and timing parameters on standard input as expected by `init()`. The program logs each passenger’s progress with timestamps derived from a high-resolution clock.

### Offline 3 – Xv6 Scheduler

The scheduler submission is packaged as `1705069.patch`. Apply it on top of a stock xv6 source tree (e.g., MIT’s xv6-public) and rebuild.

```bash
cd /path/to/xv6
patch -p1 < ../Offline\ 3\ -\ Xv6\ Scheduler/1705069.patch
make qemu-nox
```

**Key additions**

- `struct proc` now tracks ticket counts, tick accumulation, and an `inuse` flag for lottery scheduling.
- The scheduler computes the total tickets among runnable processes and randomly selects a winner every scheduling cycle.
- New system calls `settickets`, `getpinfo`, and `yield` expose scheduler controls to user space.
- User commands such as `ps` query the new `pstat` structure to print ticket and tick information.
- A Mersenne Twister RNG (`rand.c`/`rand.h`) replaces the legacy pseudo-random helper, ensuring uniform ticket selection.
- The Makefile bundles the new commands (`_ps`, `_shutdown`, `_fetch`, etc.) into the xv6 file system image.

### Offline 4 – Xv6 Memory Management

This assignment ships two patches:

1. `paging.patch` – the lightweight swap file helper used by xv6’s disk subsystem.
2. `1705069.patch` – the full virtual memory extension.

The included `README.txt` summarizes how the grader applied `paging.patch` to the provided xv6 tree. Apply the patches to a clean xv6 checkout in the same order before building.

**Highlights**

- Swap-file helpers (`createSwapFile`, `readFromSwapFile`, `writeToSwapFile`, `removeSwapFile`) extend the xv6 file system to support paging to disk.
- Page table entries gain `PTE_A` (accessed) and `PTE_PG` (paged out) flags, with corresponding per-process metadata for tracking pages in RAM vs. on disk.
- `allocproc()` initializes swap accounting and automatically creates swap files for user processes (`pid > 2`).
- On exit, user processes remove their swap files to keep the file system tidy.

## Working with xv6 submissions

Both xv6 assignments are preserved as patches to avoid committing MIT’s xv6 sources. To experiment locally:

1. Clone the relevant upstream xv6 tree (`git clone https://github.com/mit-pdos/xv6-public.git`).
2. Copy the desired patch file from this repository.
3. Apply the patch (`patch -p1 < /path/to/patchfile`).
4. Build with `make qemu-nox` (or your preferred target).

The xv6 directories included alongside the patches are empty placeholders—the patches are the authoritative source of the submission.

## Improvement opportunities for the xv6 work

- **Initialize and maintain the `inuse` flag.** The lottery scheduler introduces an `inuse` marker on each process, and the `ps` user command prints it, but no kernel code updates the field after allocation. Setting the flag when a slot is claimed or released will make the diagnostics accurate.
- **Fix the `add` user program’s buffer allocation.** `add.c` allocates a `struct mystat` but never reserves storage for the `nums` array before dereferencing it, leading to undefined behaviour. Allocating `ct->nums` based on `ct->sz` (or embedding the array in the struct) would make the helper safe.
- **Harden the scheduler for degenerate ticket totals.** `scheduler()` calls `random_at_most(total_runnable_tickets())` without guarding against a zero-ticket sum. Adding a fast path when `total_runnable_tickets()` returns zero will avoid unnecessary RNG work and clarify the intent.
- **Document and expose page-replacement selection.** The memory-management patch defaults `pr_algo` to FIFO in `allocproc()` with no user-visible way to switch algorithms. Providing an interface (e.g., a system call) would make it easier to experiment with the NFU logic already present in the kernel.

These touch points offer concrete next steps if you plan to extend or refactor the xv6 assignments beyond their submission state.
