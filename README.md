# Machine Table Workbench

An interactive tool for learning machine-table functionalism. You build a machine table, feed it inputs, and watch its state diagram run. You can then test whether two machines with different insides can ever be told apart from the outside.

Made by Qianle Yu as an extra credit project for Philosophy 329, *Minds, Machines and Persons* (Fall 2026).

## Use it

Open `index.html` in any web browser. There's nothing to install, and it works on a phone.

The tool also runs at `https://yqil1.github.io/machine-table-workbench/`.

## What it does

- **Build and run a machine table.** Each state has, for every input, an output and a next state. Press an input and the current state lights up in the diagram, with every step recorded in a log.
- **Compare two machines.** Machines A and B read the same inputs side by side. The checker looks at every pair of states the two machines can be in together, so its verdict covers every possible input sequence, not just the ones you tried. If the machines differ, it shows the shortest input sequence that tells them apart. If they don't, it shows which of B's states do the same job as each of A's.
- **Find redundant states.** It flags states within one machine that do exactly the same work, and gives the size of the smallest table with that machine's behavior.
- **Save and share.** You can copy both machines as text and load them back later.

## Examples and exercises

The built-in examples are:

- Fodor's Coke machine, from "The Mind-Body Problem" (*Scientific American*, 1981): a 10¢ Coke, paid with nickels and dimes.
- A four-state Coke machine that behaves exactly like Fodor's but also counts its sales.
- A renamed, reordered copy of the Coke machine.
- A Coke machine that differs from Fodor's in one cell.
- Two machines that agree for eight inputs and differ on the ninth.
- A simplified professor who can be HAPPY, ANGRY or FURIOUS, paired with a person in a box following a notepad.

Six exercises, each with answers you can reveal, cover:

- states defined by their roles rather than their names or what realizes them;
- why defining states in terms of each other isn't a vicious circle;
- behaviorism versus functionalism: same inputs and outputs, different insides;
- why no finite test can show that two systems behave the same;
- the worry that machine-table states are "total states";
- multiple realizability.

## How it was made

The code was written with Claude (Anthropic), working from the course materials, and so were the drafts of the exercises. I chose the project and the examples, and I tested the tool by working through every exercise and checking each answer against the course handout.

The tool is a single self-contained HTML file with no libraries. The only outside resources it loads are its fonts, from Google Fonts.
