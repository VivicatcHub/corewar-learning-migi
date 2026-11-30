# Learn How to Make Corewar Champions (SNAKE, MIGI Method)

The goal of this repository is to learn how to create a Corewar champion that can live inside another champion's code.

> [!NOTE]
> Requires **Linux x86-64** (and `libncursesw` for the `-gui` mode).
> Each `corewar-migi-N` binary is a **modified Corewar VM**: it checks a custom victory condition at every cycle and prints `The player 1 (...) has won.`, `Victory condition not reached` or `Victory condition failed`.

Part of [corewar-learning](https://github.com/VivicatcHub/corewar-learning).

## How to Use

Build your champion with the provided Epitech assembler:

```bash
./asm my_champion.s     # creates my_champion.cor
```

Run it against a level:

```bash
./corewar-migi-1 my_champion.cor
```

If you want to see it visually:

```bash
./corewar-migi-1 my_champion.cor -gui
```

Or test every `.cor` of the folder against every level with `tester.sh`:

```bash
./tester.sh  # all levels
./tester.sh corewar-migi-2  # a single level
```

## How to Win

### 1.

Create a champion that moves into the enemy's code.

### 2.

Create a champion that moves into the enemy's code even if it has an `add` protection.

### 3.

Create a champion that moves into the enemy's code even if it has several `add` protections.
