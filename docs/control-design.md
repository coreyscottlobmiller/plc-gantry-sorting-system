# Control design and development

The original report describes a state-machine architecture divided into initialisation, setup, search, restack, hover/focus, checker, sort, failed search, stop and re-initialisation. The diagram below is the team's original design evidence.

![Final overall state diagram](../images/states/overall-final.png)

## Operating sequence

| State or routine | Purpose |
| --- | --- |
| Dormant | Await start command |
| Initialisation / setup | Provide warning and establish a reference position |
| Search | Locate the initial stack using position inputs and contact detection |
| Restack | Transfer disks to a working stack at H4 |
| Hover / focus | Reposition for the checking routine |
| Checker | Classify disk height using vertical sensors |
| Sort | Move disks to H0, H1 or H2 according to classification |
| Failed search | Handle absence of a detected stack |
| Stop / re-initialisation | Stop handling and controlled return to the reference state |

## Sub-state diagrams

The following are original report images; click to enlarge.

### Initialisation
![Initialisation](../images/states/initialisation.png)

### Search
![Search](../images/states/search.png)

### Restack
[Open full-resolution restack sub-state diagram](../images/states/restack.png)

### Focus
![Focus](../images/states/focus.png)

### Checker
[Open full-resolution checker sub-state diagram](../images/states/checker.png)

## Iterative design

Earlier flowcharts were revised as the team refined search, restacking and height classification.

| Design evidence | Original diagram |
| --- | --- |
| Overall logic | [Figure 2](../images/flow/overall-logic.png) |
| V2 search and restack | [Figure 3](../images/flow/v2-search-restack.png) |
| V2 check and replace | [Figure 4](../images/flow/v2-check-place.png) |
| V3 search and restack | [Figure 5](../images/flow/v3-search-restack.png) |
| V3 checker and replace | [Figure 6](../images/flow/v3-check-place.png) |

[Return to project overview](../README.md)
