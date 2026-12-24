# Learning guide

Covers only what changed after commit `8af8eb5`. Everything up to that commit is Brandon's own work and isn't explained here.

**Labels**

- **NEW**: Claude wrote it. Learn it from scratch.
- **MOVED**: Brandon's code, now in a different file. Any edits made on the way are listed.
- **MIXED**: some of each. The entry says which part is which.

**Quick map**

| # | Feature | Label | Open first | PRs |
|---|---|---|---|---|
| 1 | Project setup and docs | NEW | `README.md` | 1, 2, 3, 18 |
| 2 | Automatic tests | NEW | `tests/test_sorting_steps.py` | 4, 5, 9 |
| 3 | Shared hash function | MOVED | `dsa_hash.py` | 6 |
| 4 | Sorting steps split from the UI | MOVED | `sorting_steps.py` | 7 |
| 5 | Searching steps split from the UI | MOVED | `searching_steps.py` | 8 |
| 6 | Shared playback frame | MOVED | `playback_frame.py` | 10, 22 |
| 7 | Quick sort | NEW | `sorting_steps.py` | 11 |
| 8 | Selection sort | NEW | `sorting_steps.py` | 12 |
| 9 | Binary search tree | NEW | `bst_steps.py` | 14, 20 |
| 10 | Dijkstra's shortest path | NEW | `dijkstra_steps.py` | 15 |
| 11 | Hash table | NEW | `hash_table_steps.py` | 16, 19 |
| 12 | Quiz questions and revision text | NEW | `Quiz.py` | 13, 17 |

Not changed at all: `array_vis.py`, `queue_vis.py`, `stack_vis.py`, `linked_list_vis.py`.

**Checking who wrote a line:** use `git blame -w <file>`. Some files had their line endings changed, so plain
`git blame` points at Claude's commits even for lines Brandon wrote. `-w` ignores that. It can't follow code that
moved to another file, so use the labels here for that.

**The one idea to learn first:** an algorithm runs to the end straight away and saves a "photo" of every step
in a list. The screen then plays the photos back. Brandon's sorts already worked this way. The later work put
the photo-taking in its own files (`*_steps.py`) with no buttons or windows in them.

---

## 1. Project setup and docs (NEW)

**What it is:** `requirements.txt` lists the libraries to install. `.gitignore` stops Git saving junk files that
Python makes. `CLAUDE.md`, `ROADMAP.md` and `LOG.md` are the rules, to-do list and diary for Claude's sessions.

**Why this way:** one install command is easier than a list of libraries to install by hand. The `__pycache__`
files are rebuilt by Python whenever they're needed, so storing them only adds clutter.

**Open first:** `README.md`, then `requirements.txt`.

**Interview questions**
1. What does `requirements.txt` do, and what could go wrong because it doesn't pin version numbers?
2. Why shouldn't `__pycache__` be in Git?
3. How would someone run this project on a new computer?

## 2. Automatic tests (NEW)

**What it is:** small programs in `tests/` that check the app still works. They check that every sort really sorts,
that every quiz answer is one of its options, and that the main window opens. GitHub runs them on every pull
request and every push to main (`.github/workflows/checks.yml`).

**Why this way:** the algorithm files have no UI, so most tests are quick and need no window. Tests that do need a
window skip themselves if there's no screen. On GitHub, `xvfb` provides a pretend screen.

**Open first:** `tests/test_sorting_steps.py`, then `tests/conftest.py`.

**Interview questions**
1. Why test a sort on an empty list, a one-item list and a list of duplicates?
2. What is a pytest fixture, and what does the `display` one do?
3. All the tests pass but a button is broken. How can that happen? (Section 6 has a real example.)

## 3. Shared hash function (MOVED)

**What it is:** the hash that decides which line of `DSA Types Database.txt` holds each topic.

**What's yours:** the hash formula and the "try the next line" probing. Your formula had three copies: one in
`Main.py` and two in the database generator script.

**What Claude changed:** put one copy in `dsa_hash.py`, shortened a few lines, and split it into `hash_index`,
`place_index` and `retrieve`. The results are the same.

**Why this way:** saving and looking up must use the same formula. With three copies, changing one and
forgetting another would make topics impossible to find.

**Open first:** `dsa_hash.py`, then `hashDataRetrieve` in `Main.py`.

**Interview questions**
1. Two topics hash to the same line. What happens when saving, and when looking up?
2. What happens if you call `retrieve` with a name that isn't in the database? How would you fix that?
3. Why use `ast.literal_eval` rather than `eval` to turn a line into a dictionary?

## 4. Sorting steps split from the UI (MOVED)

**What it is:** bubble, insertion and merge sort now live in `sorting_steps.py` as functions. You give one a list
and it gives back the list of steps to draw.

**What's yours:** the three algorithms, the colours and the messages.

**What Claude changed:** bubble and insertion sort called themselves again for each step (recursion); they now use
loops. Merge sort is still recursive. The functions use a copy of the list and return the steps, where your
versions stored them in `self.states`.

**Why this way:** without buttons mixed in, a sort can be tested in milliseconds. Loops also avoid Python's limit
on how deep recursion can go.

**Open first:** `sorting_steps.py`, then `bubbleFrame` in `sorting_vis.py` to see it being used.

**Interview questions**
1. Why separate the algorithm from the UI?
2. Why is a copy of the list saved at every step? What would you see if you saved the same list each time?
3. Merge sort stayed recursive but bubble sort didn't. Why does recursion suit merge sort better?

## 5. Searching steps split from the UI (MOVED)

**What it is:** the same split for linear and binary search, in `searching_steps.py`.

**What's yours:** both algorithms, the colours and the messages.

**What Claude changed:** linear search went from recursion to a loop. Binary search was already a `while` loop.
One small fix: typing something that isn't a whole number now stops with a message. Before, it showed the message
and carried on.

**Why this way:** same reason as sorting: easy to test, and the screen code gets shorter.

**Open first:** `searching_steps.py`, then `start_searching_simulation` in `searching_vis.py`.

**Interview questions**
1. Why must the data be sorted for binary search, and where does the app make sure it is?
2. Your linear search carries on after it finds a match. Why, and what does that cost?
3. How does binary search know the value isn't there?

## 6. Shared playback frame (MOVED)

**What it is:** one class, `PlaybackFrame`, that draws the bars and runs the slider and the ◀◀ ◀| ▷ |▶ ▶▶ buttons.

**What's yours:** nearly all of the playback and drawing code. Sorting and searching each had their own copy.

**What Claude changed:** merged the copies into a parent class and added "hooks", which are methods each child fills
in. `unpack_state` says how to read a saved step and `build_header_widgets` adds extra widgets. Two small fixes:
dragging the sorting slider shows the message for the right step, and starting a new sort clears the old steps.

**Why this way:** a playback fix now happens once. It's inheritance doing its normal job: shared parts in the
parent, differences in the children. The hash table page reuses it too.

**Bug this caused (now fixed):** the move deleted `import copy` from `sorting_vis.py`, but `start_both` still used
`copy.deepcopy`, so clicking "Compare Both" gave a `NameError`. It worked at `8af8eb5`. No test clicked that button, so
nothing caught it. PR 22 put the import back and added a test that does click it.

**Open first:** `playback_frame.py`, then `parentFrame` in `sorting_vis.py`.

**Interview questions**
1. What does `PlaybackFrame` do, and what must each child class provide?
2. How does the animation wait between steps without freezing the window? (Look for `after`.)
3. How did "Compare Both" break, and how does the new test catch it?

## 7. Quick sort (NEW)

**What it is:** pick the last item as the "pivot". Put everything smaller or equal on its left and everything bigger
on its right. The pivot is now in its final place. Do the same to each side.

**Why this way:** using the last item as the pivot (called Lomuto partitioning) needs only one moving boundary, so
it's easy to animate. The downside is that already-sorted data is its worst case. The dropdown now uses a table of
names and classes (`FRAME_CLASSES`), so a new sort is one new entry instead of another `elif`.

**Open first:** `quick_sort_steps` in `sorting_steps.py`, then `quickFrame` in `sorting_vis.py`.

**Interview questions**
1. Walk through one partition of `[4, 9, 1, 7, 3]`.
2. When is quick sort O(n²), and how could you choose a better pivot?
3. Compare quick sort and merge sort for speed, memory and stability.

## 8. Selection sort (NEW)

**What it is:** find the smallest item, swap it to the front, then repeat with the rest.

**Why this way:** it remembers the position of the smallest item and swaps once at the end of each pass. That means
at most n-1 swaps. The purple bar shows the smallest so far, so you can watch it change.

**Open first:** `selection_sort_steps` in `sorting_steps.py`.

**Interview questions**
1. Why is it still O(n²) when the list is already sorted?
2. How is it different from bubble sort, and when would fewer swaps matter?
3. Is it stable? Give a small example.

## 9. Binary search tree (NEW)

**What it is:** a third tab on the tree page. Smaller values go left and bigger values go right, so each comparison
rules out a whole branch. You can insert, search, delete and traverse.

Delete has three cases:
- **No children:** remove it.
- **One child:** the child moves up.
- **Two children:** replace it with the next biggest value, which is the smallest value in its right side (the
  "in-order successor").

**Why this way:** the tree is stored as dictionaries (`left`, `right`, `parent`) with the value as the key. That's
simple because duplicates aren't allowed. Deleting changes the tree's shape halfway through the animation, so each
delete step also saves a picture of the whole tree.

**What's yours:** the tab inherits from your `BinaryTreeVisualiser`, so the drawing and playback are mostly yours.
Claude also pulled repeated drawing lines in your `graph_vis.py` into one method, `show_state`.

**Open first:** `bst_steps.py` (`search_steps`, then `insert_steps`, then `delete_steps`), then
`BinarySearchTreeVisualiser` in `tree_vis.py`.

**Interview questions**
1. Why does the in-order successor keep the tree valid, and why does it never have a left child?
2. When does searching a BST become O(n), and what kind of tree prevents that?
3. Why does an in-order traversal give the values in sorted order?

## 10. Dijkstra's shortest path (NEW)

**What it is:** finds the shortest route from one node to the others when edges have weights. Always go to the
closest unfinished node, then check whether going through it makes any neighbour closer.

**Why this way:** a heap (`heapq`) hands back the closest node quickly. A heap can't easily update an old entry, so
the code adds a new one and skips the old one when it turns up. A `previous` dictionary remembers how each node was
reached, so the route can be traced backwards. The tests compare it with networkx on 25 random graphs.

**What's yours:** the graph page it runs on, including the weighted-graph option.

**Open first:** `dijkstra_steps.py`, then `visualize_dijkstra` in `graph_vis.py`.

**Interview questions**
1. Why does Dijkstra's algorithm fail with negative weights?
2. What does the heap do, and why does the code skip nodes that are already settled?
3. How is this different from your BFS, and when do they give the same route?

## 11. Hash table (NEW)

**What it is:** a page with 10 slots. A key goes in slot `key mod 10`. If that slot is taken, try the next one,
going back to 0 after 9 (linear probing).

A deleted key leaves an X, called a "tombstone". An empty slot tells a search to stop. If delete left the slot
empty, a search could stop too early and miss a key further along.

**Why this way:** `key mod 10` is easy to work out in your head and causes plenty of collisions to watch. Insert can
reuse a tombstone, but first it keeps looking in case the key is already stored further on.

This is separate from the hash in section 3. That one is yours and finds revision pages; this one is for teaching.

**Open first:** `hash_table_steps.py` (`insert_steps`, then `delete_steps`), then `hash_table_vis.py`.

**Interview questions**
1. Keys 12, 22 and 32 go in, then 22 is deleted. Why can't slot 3 simply be emptied?
2. What is the load factor, and why do tombstones count towards it here?
3. Compare linear probing with chaining.

## 12. Quiz questions and revision text (NEW)

**What it is:** 63 new questions, taking the pool from 61 to 124. They cover queues, searching, trees and the new
algorithms. There's also new revision text and a Hash Table topic.

**What's yours:** the whole quiz system (`Question`, the timer, the priority queue and the scoring) and the first 61
questions.

**Why this way:** Searching had no questions before. The revision text is edited in the generator script, which then
rebuilds the `.txt`, because each entry has to sit on the line its hash gives.

**Open first:** `question_pool` in `Quiz.py`, then `tests/test_quiz_pool.py`.

**Interview questions**
1. How does your quiz use a priority queue to order questions?
2. What do the tests check about each question, and what can't they check?
3. Why shouldn't you edit `DSA Types Database.txt` by hand?

---

## Things to revisit

Questions I got wrong, saved by the `/explain-change` skill. Ticked once I get them right.

_Nothing yet._
