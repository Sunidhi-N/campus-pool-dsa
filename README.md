# Campus Pool

A campus ride-sharing website built as a Data Structures and Algorithms project.
Students can find rides, post their own, book seats, join waitlists and see
which places they can reach from a pickup point.

## How to run
1. Download campus-pool-site.html
2. Open it in any browser

No installation or internet connection needed. Data resets when you refresh.

## What you can do
- Search rides by pickup, destination, time and fare
- Book a seat, or join a waitlist if the ride is full
- Undo your last booking
- Post a ride, and cancel it later
- Save favourite routes
- See popular routes
- Explore the campus map: places reachable within a distance, or with the fewest stops

## Data structures and algorithms used
| Feature | Used |
|---|---|
| Destination lookup, duplicate ride check, popular routes, saved routes | Hash table (chaining) |
| Time window, fare range, earliest/latest ride, cancel ride | Binary Search Tree |
| Sort by fare / seats | Quick sort |
| Sort by time, best match | Merge sort |
| Destination autocomplete | Binary search |
| Keyword search | Linear search |
| Waiting list | Queue |
| Undo booking | Stack |
| Reachable places | Graph (DFS and BFS) |

All of these are written from scratch in JavaScript. The small "dsa" button
at the bottom right of the page shows which algorithm ran, how many
comparisons it made and the time taken.

