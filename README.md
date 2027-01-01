# AI Dungeon Narrator — Interactive Storytelling with Memory

A PyQt6 desktop text-adventure game where a **local LLM (Mistral via Ollama)**
acts as dungeon master: it narrates each scene and ends with exactly three
numbered choices, streaming its reply into a chat-style window. Two custom
data structures sit behind the narration — a story tree that records every
scene/choice, and a priority queue of player-pinned facts that are injected
into every prompt as "absolute facts" the model must not contradict. A threat
manager additionally introduces a random enemy (Fire Golem, Skeleton Warrior,
Orc, or Dragon) after enough turns, which the player defeats by using one of
its listed weaknesses.

## Features (wired in)

- **Streaming narration** — replies stream token-by-token from Ollama's
  `/api/generate` endpoint (`story_tree.py: query_ollama_streaming`), with a
  Stop button. Enter sends; Shift+Enter adds a newline.
- **Story tree** — each turn adds a `TreeNode` (scene, choice, threat state).
  Normally only the previous scene + latest choice go into the prompt;
  *Refresh* (or typing `full path`) includes/displays the whole path.
  Deleting a message reverts to the parent node and rolls back threat state.
- **Priority memory queue** — add facts from the UI in `priority: fact`
  format (e.g. `6: I have a sword`); up to 10 are kept in a heap
  (`story_queue.py`) and injected into every prompt. *Show Memories* lists
  them; *Clear All* resets story, memories, and threat state.
- **Threat system** (`threat_manager.py`, `enemies_type.json`) — a randomly
  chosen enemy is revealed once the turn counter reaches 8 (and at most
  every 8 turns after a defeat), with domain, powers, weaknesses, and hint
  injected into the prompt. Typing an action containing a weakness keyword
  defeats it deterministically, without an LLM call. All four committed
  enemies have threat level 10, so the prompt applies the "flee or die"
  rule set.

## Tech stack

- Python, PyQt6 (GUI)
- Ollama running locally with the `mistral` model, called via `requests`
- Standard-library `heapq` for the memory queue

No API keys or cloud services are used by the game.

## Setup

Prerequisites:

- Python 3.9+ (the original README suggests 3.9–3.11)
- [Ollama](https://ollama.com) installed and running, with the model pulled:

```bash
ollama pull mistral
ollama serve   # if not already running; the app expects http://localhost:11434
```

Clone and install (there is no `requirements.txt`):

```bash
git clone https://github.com/MuhammadAbdulrehman-bit/AI-Dungeon-Narrator.git
cd AI-Dungeon-Narrator
pip install PyQt6 requests
```

Run from the repo root — `threat_manager.py` opens `enemies_type.json` by
relative path:

```bash
python main.py
```

## How to play

1. Read the opening scene and type an action or a choice number (`1`, `2`,
   `3`), then press Enter.
2. Pin facts the narrator must respect via the memory box:
   `priority: fact`, then *Add Memory*.
3. Type `full path` to see the story so far, or click *Refresh* to force the
   full path into the next prompt.
4. When an enemy appears, use one of its weaknesses in your action to defeat
   it — or flee, since every enemy is threat level 10.

## Project structure

```text
main.py            PyQt6 chat UI, prompt assembly, game loop
story_tree.py      TreeNode, prompt builders, Ollama streaming client
story_queue.py     Priority-heap memory (max 10 facts)
threat_manager.py  Enemy scheduling, defeat checks, threat history/rollback
enemies_type.json  Enemy definitions (4 enemies, all threat level 10)
sda.py             Unrelated leftover script — not part of the game (see below)
llama_env/         Committed Windows virtualenv — not needed to run the game
```

## Environment variables

None. The Ollama endpoint (`http://localhost:11434`) and model name
(`mistral`) are hard-coded in `story_tree.py`; edit them there to use a
different host/model.

## Limitations / not wired in

- **Requires Ollama + `mistral` running locally.** There is no timeout or
  error handling around the Ollama request, so if Ollama is down the app
  will hang or raise instead of showing a friendly error. Streaming runs on
  the UI thread (kept responsive with `processEvents()`), so the window can
  feel sluggish during generation.
- **Memory is manual and session-only.** Facts are only what the player
  types in; nothing is extracted automatically, and nothing is saved to
  disk — closing the app loses the story and memories. The queue also has a
  bug on the eviction path (`story_queue.py`): once 10 memories are stored,
  adding a higher-priority one raises an error instead of evicting the
  lowest.
- **The tree does not branch in the UI.** Children are recorded, but there
  is no way to revisit an alternative branch other than deleting messages
  to step back.
- Roughly the second half of `main.py` is a commented-out earlier version of
  `send_message`; `query_ollama` (non-streaming) and `remove_by_index` are
  defined but unused.
- `sda.py` is an unrelated VirusTotal lookup snippet, not imported by the
  game — it contains a hard-coded API key and should be removed (and the
  key rotated) rather than reused. `llama_env/` is a committed Windows
  virtualenv that bloats the clone; neither is needed.
