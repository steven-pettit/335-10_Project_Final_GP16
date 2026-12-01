# CPSC 335 Final Project Report

Export this file as a PDF named `Report_<Theme>_<LastName1>_<LastName2>.pdf` and submit it on Canvas.

## 1. Team and project
- Project option: ShipSmart
- Student A Steven pettit: Coding
- Student B Christina Castillo: Report
- Why we chose this project (2-3 sentences):
We chose this project because it was appealing to see how a simple app that controlled deliveries could be optimized. It was super interesting to see how
doubling, merging, and sorting all drastically changed the timing and expectations of the program.

## 2. Links
- Live app (Streamlit Community Cloud): https://organic-winner-vpqw9vwx6j5gfx4gj-8501.app.github.dev/
- GitHub repository: https://github.com/steven-pettit/335-10_Project_Final_GP16

## 3. Self-check result
Paste a screenshot of `python check_project.py` (the summary lines).
<img width="674" height="224" alt="image" src="https://github.com/user-attachments/assets/e16cb975-d4a4-4931-b5c3-40606c9403b5" />


## 4. Big-O table
| Part | Function | Time complexity | One sentence: why |
|---|---|---|---|
| 1 | build_index |O(n) |This is because each record is processed only one, giving O(n)|
| 2 | merge_sort |O(nlogn) |This is because the list is divided into 2 small halves and is merged afterward with each level taking all the elements in.| 
| 2 | lower_bound | O(logn)|The list repeatedly halves the search until it finds the elements position.|
| 3 | MinHeap.push / pop |O(logn) |Since the element moves up or down the whole heap (which has a logarithmic height) to maintain heap order|
| 4 | greedy_select |O(nlogn) |This is because it looks through all the items (n) and scans to select an item |
| 5 | dp_select |O(n x C) |This fills a table for each item and each possible capacity giving you n x C |
| 6 | bfs_reachable |O(V+E) |Since it visits each vertices and looks at each edge |
| 6 | dijkstra |O((V+E)logV) |It takes in vertices and edges using priority queue, along with heap operations being logarithmic |
| 6 | mst_kruskal |O(ElogE) |It sorts edges by weight, and looks to select edges without creating cycles |
| 7 | kmp_search |O(n+m) |It processess the patern and scans only|
| 8 | tour_brute_force |O(n x n!) |It looks at factorially possible routes and caculates the cost of each|
| 8 | tour_heuristic |O(k x n^3) |This is because the 2-opt improvement pass can examine many route-edge combinations which can take up to n^3 each time |

Where V are the number of verticies, E are the number of edges, and k is the number of 2-opt improvement passes.

## 5. Doubling test (Speed report tab)
Run the doubling test for TWO functions. For each, paste the table (or a screenshot) and answer:]
<img width="1853" height="747" alt="image" src="https://github.com/user-attachments/assets/2e64a7c2-225c-4cda-ba4d-fd641ce1cf9c" />
<img width="1815" height="779" alt="image" src="https://github.com/user-attachments/assets/745f5e8a-2c43-4613-a77b-f9d8fcebe341" />
- What ratio do you see when n doubles?
  When n doubles, it can be seen in the dp_select function that it ranges from 1.45 to 2.32. This matches the O(nxC) complexity when the capacity stays the same. Since the items doublee, so does the workload.
  Along with that, for merge sort the ratios cluster around 2. This is also consistent with O(nlogn) complexity since the runtime increases around 2 times when the input doubles. 
- Does it match your Big-O? If not, why might that be?
  It does match with my Big-O, which is to be expected.

## 6. Greedy vs dynamic programming
Using your app, describe one setting where greedy loses to DP. Give the numbers from both, and explain in your own words why greedy's choice was worse.
One setting where greedy loses to DP is when the van limit is 150 and the candidates to consider are 1. Greedy has a delivery value of 498 while Dp is 511. Greedy misses 13 delivery values while dynamic programming 
checks every capacity and finds the best mix. This is due to the fact that greedy picks based on the best value per kg first, which can completely miss better alternatives.

## 7. The NP-hard part
- Up to how many stops does brute force finish in under 5 seconds on your laptop?
  It stops at 9 orders.
- In one example, how far was the heuristic from the exact answer?
  The heuristic was spot on the exact answer.
- In 2-3 sentences: why can't we use brute force for 50 stops?
  We cant use brute force for 50 stops because it has to look at all the possible routes and since it grows factorially, it very quickly expands into not a plausibile solution. It becomes so large that it doesnt get
  each route evaluated in a timely manner making it unplausible.
  
## 8. Limitations
Two limitations of your app or of the simulated data.
1. One limitation is the fact that this is all simulated without any real world ties.
2. The second limitation is the limitations on the numbers, although there are many numbers imported, an infinite number of combinations can be made and the app does not factor in every single one.

## 9. Contributions
Each student writes 2-3 sentences on what they built and tested.

Christina Castillo - Mutually we brainstormed on each major decision and how it would be implemented into the code. I tested each part making sure each standard was met and seeing how we could adap the code in better ways. 
Along with that I worked on most of the report.

Steven Pettit - I worked on the bulk of the code as I was very confident in my ability to put together a working program without errors arising. Along with tests that checked each individual part's involvement with another. 
Finally I helped with the report when needed.


