# FC Barcelona 2015 UEFA Champions League Final Passing Network

A football analytics project that reconstructs FC Barcelona's passing network from the 2015 UEFA Champions League Final against Juventus using StatsBomb event data.

The project extracts every completed pass, computes each player's average on-ball position, measures passing connections between teammates, and visualizes the team's passing structure on a football pitch.

---

## Overview

This project demonstrates how event data can be transformed into a passing network that highlights team structure, player involvement, and passing relationships.

Each player is represented by a node positioned at their average passing location, while connections between players are drawn according to the number of successful passes exchanged.

---

## Features

- Processed StatsBomb event data from the 2015 UEFA Champions League Final
- Extracted completed passes and player locations
- Calculated average passing positions for every Barcelona player
- Computed passing frequencies between teammates
- Filtered low-frequency passing combinations for improved visualization
- Generated a professional passing network using mplsoccer
- Customized player labels for improved readability
- Exported a high-resolution visualization

---


## Visualization

The visualization includes:

- Node size proportional to total completed passes
- Edge thickness proportional to passing frequency
- Average player positions
- Barcelona club colors
- Player labels
- High-resolution export

---

## Dataset

This project uses the free StatsBomb Open Data dataset.

---

## Future Improvements

- Progressive passing analysis
- Interactive passing networks
- Passing centrality metrics
- NetworkX graph analysis
- Expected Threat (xT)
- Multi-match comparisons
- Team comparison dashboards

---

## Output

![Passing Network](passnetwork/barcelona_pass_network_2015.png)
