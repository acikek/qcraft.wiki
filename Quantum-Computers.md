## Background

In qCraft, a **Quantum Computer** (QC) is a machine that will swap an area of the world with another QC. These areas are defined by a **pylon system** that must match at both stations. No energy is required to initiate the process, but the station at which it begins will need coolant.

## Setup

To begin, you will need to create two entangled QCs; the method is the same as [creating entangled qBlocks](wiki/Entangled-Blocks). Once you have both, they can be placed anywhere in the world. 

<img align="right" src="https://user-images.githubusercontent.com/26909391/158041260-64d3467e-d854-4e6e-ba8d-c3a2ebc90bdf.png" width="300">

The pylon system is based on the four cardinal directions around the QC block (North, South, East, West), and the bases can be at most 8 blocks away from the QC.

The pylon base blocks must be special ODBs that depend on the cardinal direction they are placed at. Every face must resolve to obsidian except the one that faces the QC itself, which must be a gold block. For example, at the North pylon, the base block would would have a gold block as its South face. 

<img align="left" src=https://user-images.githubusercontent.com/26909391/158041729-e34134bd-d558-47a5-b348-c71ad5d7690a.png width="300">

The pylons can then be extended upwards with regular obsidian blocks, but they must be the same height. The pylon bases count as a height of 1, so it's technically optional. There is no limit on pylon height.
 