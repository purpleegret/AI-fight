# ⚔️ AI Fight — World Evolution Simulator

**One world. Dozens of nations. A history that changes every time you play.**

[▶️ Play AI Fight](https://purpleegret.github.io/AI-Fight/) · [🐛 Report a bug](https://github.com/purpleegret/AI-Fight/issues) · [⭐ Star this repository](https://github.com/purpleegret/AI-Fight)

AI Fight is a browser-based grand-strategy world sandbox. Nations expand, form alliances, develop technology, fight wars, split into states, and reshape the map. You can let the simulation run as an observer, or use the world-building and diplomacy tools to influence what happens.

This guide documents the controls and systems visible in the current game build. Some options are context-sensitive: for example, nation actions appear after selecting a nation.

---

## Contents

- [Quick start](#-quick-start)
- [Simulation controls](#-simulation-controls)
- [Map modes and map controls](#-map-modes-and-map-controls)
- [World scenarios](#-world-scenarios)
- [Selecting and managing a nation](#-selecting-and-managing-a-nation)
- [Stats, flags, chronicle, and settings](#-stats-flags-chronicle-and-settings)
- [History & Goals panel](#-history--goals-panel)
- [Historical era bookmarks](#-historical-era-bookmarks)
- [Tips for creators and observers](#-tips-for-creators-and-observers)
- [Running locally](#-running-locally)

## 🚀 Quick start

1. Open the [live game](https://purpleegret.github.io/AI-Fight/).
2. Choose **Maps** in the top bar to open **World Scenarios**.
3. Pick a scenario. **Global Atlas** is the standard starting point.
4. Use **Play / Pause** and the speed controls to manage the simulation.
5. Select a nation on the map to open its inspector and explore its information and available actions.
6. Open **History & Goals** near the bottom-left to load historical eras, check objectives, and manage a default preset.

There is no single required victory path. AI Fight is designed for watching alternate histories unfold, experimenting with scenarios, and creating stories from the simulation.

## ⏱️ Simulation controls

The top-left control group manages the simulation clock.

| Control | Function |
| --- | --- |
| **Play / Pause** | Starts or pauses the simulation. The keyboard shortcut shown by the game is **Space**. |
| **Step** | Advances the simulation by one step while you inspect events. |
| **1×** | Normal simulation speed. |
| **2×** | Double speed. |
| **4×** | Four times speed. |
| **8×** | Eight times speed. |
| **Date** | Displays the current simulation month and year. Click it to open the custom-year picker and global search. |

Use pause when selecting actions or reading a busy event log. Higher speeds are useful when you want to move through calmer periods quickly.

## 🗺️ Map modes and map controls

### Map modes

The map-mode selector changes what the map emphasizes; it does not start a new scenario.

| Mode | What it displays |
| --- | --- |
| **Political Map** | Nation ownership and borders. |
| **Alliances Map** | Alliance relationships between nations. |
| **Diplomacy Map** | Diplomatic relationships. |
| **Terrain Map** | Physical terrain. |
| **Population Map** | Population distribution. |

### Relationship lines

- **Lines** toggles the alliance and war arc lines drawn over the map. Turn it on when you want to see who is connected or fighting without opening each nation.
- **Peace All** ends all currently active wars. It is a global intervention, not just a peace offer between the selected nation and one opponent.

### Map interaction

- Select a nation on the map to open its nation inspector.
- Use the map and nation tools to focus on a country, inspect its territory, and access nation-specific actions.
- In creator-oriented scenarios, the map tools can be used to shape terrain and establish custom nations. The exact available editing controls depend on the active scenario and current selection.

## 🌐 World scenarios

Open **Maps** in the top bar. The **World Scenarios** window starts a fresh simulation using the selected preset.

| Scenario | Starting setup |
| --- | --- |
| **Global Atlas** | The standard world: 30 distinct AI nations, historic alliances, naval expeditions, air power, and organic frontline warfare. Best all-round scenario for watching a world develop. |
| **All of Them** | A free-for-all. Every civilization starts independently without alliances, creating an aggressive contest for territory and eventual global dominance. |
| **Island Nations** | Thirty sculpted archipelagos separated by deep ocean lanes. Naval fleets, invasions, and airlifts are central to expansion. |
| **World Map** | A real-world Earth layout with all seven continents and 266 regions, including Canadian provinces, US states, Mexican states, and regions across the rest of the world. |
| **Peaceful World** | A no-war sandbox focused on cultural exchange, prosperity, diplomacy, trade ships, and federations. |
| **One Empire** | One unified superpower expands across a continent, develops federal states, and can face breakaway independence movements. |
| **Two Powers** | Atlantic Republic and Eurasian Directorate compete across a shared continent and can create smaller allied proxy states. |
| **United Front** | A boss-event scenario. Nations receive a 60-second truce to prepare before a large invading force arrives from the outer rim. |
| **Blank Ocean** | A world-building canvas: begin over open ocean, sculpt continents and terrain, then found custom nations. |

**Important:** choosing a scenario starts a fresh simulation. If you want to restart the current scenario, use the circular-arrow **Reload Preset** control in the top bar.

### Default preset

The **History & Goals → Presets** tab lets you choose and save a default preset. Use **Save Default** to store the checked choice, or **Load Checked** to start it. The panel notes a special behavior: when **World Map** is saved as the default, other presets use World Map as their base.

## 🏳️ Selecting and managing a nation

Click a nation to open its inspector on the right side of the screen. The inspector is the main place to examine and manage an individual civilization. Its controls are context-sensitive and may vary depending on whether the nation is alive, selected, autonomous, allied, or controlled by another nation.

The current inspector supports actions and editable information including:

- **Identity and presentation:** rename a nation, change its short code, edit currency name and symbol, recolor it, and redesign or draw its flag.
- **Government and leadership:** change government, doctrine, ruler/governor details, and nation lore.
- **Population and economy:** adjust treasury/funds and population.
- **Development:** upgrade technology and adjust military strength.
- **Territory and administration:** manage states, counties, and cities; add or rename counties; rename states and cities; and adjust state/county structure.
- **Diplomacy:** form or break alliances, call allies, open peace-deal tools, manage puppet relationships, and request independence.
- **Internal politics:** toggle autonomy, trigger revolts, and release states.
- **Map editing:** start border-painting tools where available.
- **Follow and focus:** follow a nation or focus the view on it.

Some actions are powerful world-editing tools rather than ordinary diplomatic commands. Read the action label and any confirmation prompt before applying changes. A nation may not be eligible for every action in every situation.

## 📊 Stats, flags, chronicle, and settings

The right-hand group of top-bar buttons provides the main overview and utility windows.

| Control | Function |
| --- | --- |
| **Stats** (trophy) | Opens the rankings and overview panel for rankings, alliances, wars, and states. |
| **Reload Preset** (circular arrow) | Restarts the current preset. |
| **Maps** (globe) | Opens the World Scenarios selector. |
| **Flags** | Opens the Flag Gallery & Studio. Search/filter civilizations, select a nation, draw a custom flag, or randomize its flag. Flag history is shown when multiple designs exist. |
| **World History Log** (book) | Opens the history and statistics window. Review the event timeline, filter event types, search event titles/details, inspect war and nation statistics, and export event data as JSON where available. |
| **♪** | Toggles the preset music. |
| **Audio** (speaker) | Mutes or unmutes game audio. |
| **Settings** (gear) | Opens Rules & Saves for simulation settings and save/load tools. |
| **Hide HUD** (eye-off) | Hides the interface for a cleaner cinematic view. Use **Show HUD** to restore it. |

On wider screens, the top bar also displays the current number of living nations and active wars.

## 📚 History & Goals panel

Open **History & Goals** near the lower-left of the game. It contains four tabs.

### Goals

These are tracked objectives, not mandatory campaign missions:

| Goal | Requirement |
| --- | --- |
| **Cold War Architect** | Use at least three sanctions or two rebel operations. |
| **World Peacekeeper** | Sign a named Peace Treaty. |
| **Phoenix Rising** | Revive a fallen Historical Core. |
| **Global Coalition** | Trigger or witness a World War I or later world war. |
| **Era Hopper** | Load an era bookmark from 1815–1962. |

The panel displays progress counters and marks completed objectives.

### Eras

Loads one of the historical bookmarks listed below. These bookmarks change the simulation's historical starting context and diplomatic setup.

### Cold War

This tab provides the Cold War intervention tools. The game’s goal panel specifically points to sanctions, Lend-Lease aid, funding rebels, and reviving old cores. Select a nation first where the action requires a nation target. Available actions and outcomes depend on the selected nation and the current world state.

### Presets

Choose a default scenario and save it, or load the currently checked scenario. This is separate from the main **Maps** scenario picker: the main picker selects a scenario directly, while this tab manages the saved default.

## 🕰️ Historical era bookmarks

The **Eras** tab includes five bookmarks:

| Year | Bookmark | Historical setup |
| --- | --- | --- |
| **1815** | Post-Napoleon | Monarchies and the Concert of Europe. |
| **1914** | Eve of WWI | Entente versus Central Powers. |
| **1939** | World War II | Allies versus Axis, with Lend-Lease. |
| **1962** | Cold War | NATO versus the Soviet bloc, with sanctions. |
| **2026** | Modern Era | Returns to the modern geopolitical world. |

Loading an era is an intervention: it changes the historical setup rather than merely moving the date display. The 1815–1962 bookmarks count toward the **Era Hopper** goal.

## 🎥 Tips for creators and observers

- **For a clean recording:** use Hide HUD for cinematic footage, then restore the interface when you need controls.
- **For a story arc:** start with a scenario, let the simulation run, and use the Chronicle to find major turning points.
- **For geopolitical visuals:** switch between Political, Alliances, Diplomacy, Terrain, and Population map modes.
- **For a focused conflict:** select the nations involved and turn on Lines to show alliance and war connections.
- **For alternate-history videos:** compare the same scenario across separate runs, or load one of the historical bookmarks.
- **For a custom world:** try Blank Ocean or the World Map scenario and explore the available map-building tools.

## 💻 Running locally

No installation is required to play the hosted version:

[**Launch AI Fight in your browser**](https://purpleegret.github.io/AI-Fight/)

To run the project locally, download or clone this repository and open `index.html` in a modern browser.

## 🧭 Project status

AI Fight is an evolving solo project. Features, balance, browser compatibility, and documentation may change as development continues.

## 💬 Feedback and ideas

Found a bug or have an idea? [Open a GitHub issue](https://github.com/purpleegret/AI-Fight/issues) and include:

- What you were doing
- What you expected to happen
- What actually happened
- Your browser and device (for bug reports)

Please do not include private information in public issues.

## 🤝 Contributing

Suggestions and thoughtful contributions are welcome. For substantial changes, open an issue first so the idea can be discussed before a pull request.

## ⭐ Support AI Fight

If you enjoy exploring the simulation, **star this repository** and share the playable link with someone who likes strategy games and world simulations. Stars help people discover the project; honest feedback helps make it better.

---

<p align="center">
  <strong>AI Fight — let the world evolve. ⚔️</strong>
</p>
