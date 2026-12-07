# Staycation Booking Records

hii, this simple project leverages various Data Structures and Algorithms (DSA) to manage staycation bookings at Singapore hotels:
- Sorting (Bubble, Selection, Insertion, Merge)
- Searching (Linear and Binary)

It comes in two parts: the original Python menu app for the terminal, and a web page that animates each algorithm step by step and runs the real Python behind it.

have fun learning :))

## What's inside

| File | What it does |
| --- | --- |
| `functionfile.py` | The booking data and every algorithm: sorts, searches, price range and printing |
| `StaycationBookingRecords.py` | The terminal menu app that calls `functionfile.py` |
| `index.html` | The web UI: animated key cards, Python code view, and a live Python panel |

## The algorithms

| Menu | What it does | Algorithm | Sorts or searches by | Time |
| --- | --- | --- | --- | --- |
| 1 | Display all records | — | — | O(n) |
| 2 | Sort records | Bubble sort | Customer name | O(n²) |
| 3 | Sort records | Selection sort | Package name | O(n²) |
| 4 | Sort records | Insertion sort | Cost per pax | O(n²) |
| 5 | Find and update a booking | Linear search | Customer name | O(n) |
| 6 | Find and update a booking | Binary search (sorts by package first) | Package name | O(log n) |
| 7 | List bookings in a price range | Linear scan | Cost per pax | O(n) |
| 8 | Sort records | Merge sort | Number of pax | O(n log n) |

## Run the terminal app

You need Python 3.

```bash
python StaycationBookingRecords.py
```

Pick a number from the menu. Searches ignore upper and lower case but need the full name, e.g. `faith` or `hotel g singapore`.

## Run the web UI

The page loads `functionfile.py` and runs it in the browser with [Pyodide](https://pyodide.org), so serve the folder rather than double-clicking the file:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

- **Pick an algorithm** from the tabs, then press **Play** or step through it. The booking cards move as the algorithm runs, and the matching line of Python is highlighted.
- **Real Python panel:** after each run, the page calls the actual functions in `functionfile.py` on the same bookings. It shows what they print and whether the result matches the animation.
- **Update a booking** after a search. The change is made by the real `linsearch` or `binarySearch`, and the page answers its Y/N prompts for you.
- **Edit the table** to change, add or remove bookings. Edits are kept in your browser only.

If you do open `index.html` straight from disk, the Python panel shows a button to choose `functionfile.py` instead.

The page needs an internet connection the first time, to download Pyodide (about 10 MB) and the fonts.

## Bugs fixed along the way

- **Merge sort** copied only `NoOfPax` for leftover items, so guest counts ended up attached to the wrong customers. It now copies whole records.
- **Selection sort** swapped inside its inner loop and could leave packages out of order. It now swaps once per pass, comparing names in upper case so binary search agrees with its order.
- **Binary search** updated `theValues[i]` instead of `theValues[mid]`, so it could edit the wrong booking, and printed "Not found" even after a successful update. Both are fixed.
- **Price range** (menu option 7) moved out of the menu loop into `rangelist()` in `functionfile.py`, so the web page can call it too.
