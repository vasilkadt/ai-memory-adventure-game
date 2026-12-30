# AI Memory Adventure Game

A 3D adventure game featuring AI-driven characters with persistent conversational memory and
state-aware interactions.

> **Status:** early planning. There is no playable version yet.

<!-- TODO: add a cover image or short gameplay GIF -->

## About the game

Players explore a 3D world and talk to its characters. The characters remember past conversations,
but they do not simply believe everything they are told: what a player says is checked against what
is actually true in the game world.

For example, a player might tell a guard, "I already returned the key." If the game world shows that
the key is still missing, the guard's reply can take that into account.

### Story and setting

_To be added._

### Characters

_To be added._

### Gameplay and controls

_To be added._

## Research

This project is academic AI research, demonstrated through a game. Its core contribution is
detecting when a player's claim conflicts with the verified state of the game world. Each checked
claim is classified as one of the following:

| Result | Meaning |
|---|---|
| Supported | The game world confirms the claim |
| Contradicted | The game world shows the claim is false |
| Unverifiable | The game world can neither confirm nor rule out the claim |

The [project constitution](.specify/memory/constitution.md) describes the research principles and
project rules.

### Experiments and results

_To be added._

## Screenshots and videos

_To be added._

## Technology

| Part | Planned technology |
|---|---|
| 3D game and game rules | Godot 4 |
| AI backend and experiments | Python |
| Storage | SQLite |
| Conflict detection | PyTorch / Hugging Face |
| Dialogue and memory retrieval | Lightweight local models, to be chosen |

The game is designed to run its AI models locally. The reference machine is a Mac with M2 Pro and
16 GB of memory.

## Getting started

### Requirements

_To be added._

### Installation

_To be added._

### Running the game

_To be added._

### Running the tests and experiments

_To be added._

## Project structure

_To be added once the first feature is in place._

## Development

The project uses [GitHub Spec Kit](https://github.com/github/spec-kit): each feature gets an approved
spec and plan before its code is written.

## License

Released under the [MIT License](LICENSE).
