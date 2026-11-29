<p align="center">
  <img src="assets/title-screen.png" alt="Echoes of Luma title artwork" width="100%">
</p>

<div align="center">
  <h1>✨ ECHOES OF LUMA ✨</h1>
  <h3>Catch. Learn. Grow. — A Beast Trainer Adventure</h3>
</div>

<p align="center">
  <strong>Echoes of Luma</strong> is an original Java Swing RPG about exploring a world of magical beasts, learning through ethical choices, and growing stronger with a trusted team.
</p>

<p align="center">
  <em>Choose a partner. Explore Luma. Find your way home.</em>
</p>

---

## 💭 Overview

The journey begins in Starting Forest, where the player lives with their grandmother, Lola. When the player sets out to find their missing parents, Lola encourages them to broaden their knowledge and gives them a choice of a Grass, Fire, or Water partner.

Players travel through regions, meet new beasts, answer ethics questions during battles, and build a team along the way. Each captured beast can unlock a new learning in the Beast Dex.

### Main Features

| Feature | Description |
| :--- | :--- |
| **Story Opening and Trainer Choice** | Begin with an original opening scene, select a trainer character, and follow the story from Starting Forest. |
| **Starter Partner Choice** | Choose a Grass, Fire, or Water beast. Each type has strengths and weaknesses against the others. |
| **World Map and Stage Progression** | Explore connected locations, unlock the next region by completing the previous one, and progress through numbered stages. Every fifth stage features a boss encounter. |
| **Ethics-Based Battles** | Think through an ethics scenario before choosing a battle action. The questions explore values such as honesty, fairness, empathy, and responsibility. |
| **Beast Catching and Growth** | Catch wild beasts with eight capsule types that have different catch bonuses. Earn XP after a victory or successful catch, then level up your team. |
| **Bag, Shop, Storage, and Beast Dex** | Buy and use capsules, healing items, status cures, and tools. Manage the party and storage boxes, and review discovered beasts and their learnings. |
| **Original Game Presentation** | Explore custom beast and trainer artwork, location-specific battle backgrounds, animated moves, and original retro-inspired sound effects. |

---

## 📦 OOP Concepts Applied

### 🔒 Encapsulation

The <code>CreaturePC</code> screen keeps party members, storage boxes, item stock, and save-file details inside the class. Other game screens interact through public methods such as <code>buyItem</code>, <code>consumeItem</code>, and <code>grantItem</code>, so the inventory can validate changes and refresh its display in one place.

    private final Map<ItemId, Integer> stock = new EnumMap<>(ItemId.class);
    private final List<Creature> party =
        new ArrayList<>(Collections.nCopies(PARTY_SIZE, null));
    private final List<List<Creature>> boxes = new ArrayList<>();

### 🧩 Abstraction

The map and audio systems expose small operations so callers do not need to handle their internal drawing, route calculations, waveform synthesis, or audio playback.

    worldMapPanel.setTrainer(trainerPortrait, trainerName);
    worldMapPanel.setProgress(stageProgress);
    GameAudio.play(GameAudio.Cue.CLICK);

For example, <code>WorldMapPanel</code> converts a destination choice into road-based movement, while <code>GameAudio</code> maps a cue to the sound played by the game.

### 🌿 Inheritance

The game screens are specialized Swing components. They inherit layout, event handling, and rendering behavior from <code>JPanel</code>, then add their own presentation and controls.

    public final class StoryIntroPanel extends JPanel { ... }
    public final class StarterChoicePanel extends JPanel { ... }
    public final class WorldMapPanel extends JPanel { ... }
    public final class CreaturePC extends JPanel { ... }

### 🎨 Polymorphism

Custom screens override Swing's <code>paintComponent</code> method. When Swing redraws a component, it invokes that component's own implementation to paint the map, story scene, title screen, or battle arena.

    @Override
    protected void paintComponent(Graphics graphics) {
        super.paintComponent(graphics);
        // Paint this screen's custom scene.
    }

<code>WorldMapPanel.MapCanvas</code> and <code>StoryIntroPanel.Scene</code> both use this same Swing hook with different drawing behavior.

### 🔗 Composition

<code>BattleDemo</code> coordinates the story, starter selection, world map, battle arena, menu, and <code>CreaturePC</code> screens. The map panel owns its map canvas and road data; the inventory panel owns its party, storage, and item views.

## 🗂️ Program Structure

    EchoesOfLuma/
    ├── assets/
    │   ├── bags/
    │   ├── battle-backgrounds/
    │   ├── beasts/
    │   ├── maps/
    │   ├── trainers/
    │   └── title-screen.png
    ├── screenshots/
    │   ├── justine.png
    │   ├── bryan.png
    │   ├── kayce.png
    │   └── richchen.png
    ├── src/
    │   ├── Main.java
    │   └── echoesofluma/
    │       ├── BattleDemo.java
    │       ├── StoryIntroPanel.java
    │       ├── StarterChoicePanel.java
    │       ├── WorldMapPanel.java
    │       ├── CreaturePC.java
    │       ├── BagPanel.java
    │       ├── BeastAnimator.java
    │       ├── BeastIllustrations.java
    │       ├── GameAudio.java
    │       └── PixelBitmapFont.java
    ├── .vscode/
    ├── build.bat
    ├── run.bat
    └── README.md

### Main Roles

- <code>Main</code> and <code>BattleDemo</code> launch the game and coordinate the title screen, story, map, battles, and results.
- <code>StoryIntroPanel</code>, <code>StarterChoicePanel</code>, and <code>WorldMapPanel</code> present the opening story, partner selection, and location progression.
- <code>CreaturePC</code> and <code>BagPanel</code> manage the party, stored beasts, items, shop, and inventory interface.
- <code>GameAudio</code>, <code>BeastAnimator</code>, <code>BeastIllustrations</code>, and <code>PixelBitmapFont</code> support the game's sound, creature visuals, animation, and text style.

---

## 🖥️ How to Run the Game

### Prerequisites

- **JDK 25 or newer**, with <code>java</code> and <code>javac</code> available.
- **Visual Studio Code** with the Java extension, if you want to launch with F5.

### Steps

1. Clone the repository:

       git clone https://github.com/garnaceleeuwenjustine-cpu/OOP_PROJECT_TRICODE-GROUP_BSIT-2106.git

2. Open the project folder:

       cd OOP_PROJECT_TRICODE-GROUP_BSIT-2106

3. Run the game from PowerShell:

       .\run.bat

   You can also open the repository folder in VS Code and press **F5** with **Run Echoes of Luma** selected.

---

## 🎮 Controls

- **Enter, Space, or Z:** Advance story and battle dialogue.
- **M or Escape:** Open or close the in-game menu.
- **1–3:** Select an answer to an ethics question.
- **1–8:** Choose a capsule during a wild encounter.
- **Mouse or keyboard:** Navigate menus and make selections.
- **Bag:** Open from the in-game menu or choose it during battle to use an item.

---

## 🗺️ Artwork & Backgrounds

### World Map

<p align="center">
  <img src="assets/maps/luma-world-map.png" alt="Luma world map" width="900">
</p>

### Battle Backgrounds

| Starting Forest | Whispering Forest | Ember Mountain |
| :---: | :---: | :---: |
| <img src="assets/battle-backgrounds/starting-forest.png" alt="Starting Forest" width="320"> | <img src="assets/battle-backgrounds/whispering-forest.png" alt="Whispering Forest" width="320"> | <img src="assets/battle-backgrounds/ember-mountain.png" alt="Ember Mountain" width="320"> |

| Ethics Academy | Luma Harbor |
| :---: | :---: |
| <img src="assets/battle-backgrounds/ethics-academy.png" alt="Ethics Academy" width="320"> | <img src="assets/battle-backgrounds/luma-harbor.png" alt="Luma Harbor" width="320"> |
## 👥 Team

<table align="center">
  <tr>
    <td align="center" width="220">
      <a href="https://github.com/garnaceleeuwenjustine-cpu"><img src="screenshots/justine.png" width="130" alt="Justine"><br><strong>Justine</strong></a><br>
      <a href="https://github.com/garnaceleeuwenjustine-cpu">GitHub Profile</a><br>
      Project Leader &amp; Integration
    </td>
    <td align="center" width="220">
      <a href="https://github.com/jamesbryandeguzman5-spec"><img src="screenshots/bryan.png" width="130" alt="Bryan"><br><strong>Bryan</strong></a><br>
      <a href="https://github.com/jamesbryandeguzman5-spec">GitHub Profile</a><br>
      World Map &amp; Navigation
    </td>
    <td align="center" width="220">
      <a href="https://github.com/kayce-coliat"><img src="screenshots/kayce.png" width="130" alt="Kayce"><br><strong>Kayce</strong></a><br>
      <a href="https://github.com/kayce-coliat">GitHub Profile</a><br>
      Story &amp; Starter Choice
    </td>
    <td align="center" width="220">
      <a href="https://github.com/richchenmarasigan"><img src="screenshots/richchen.png" width="130" alt="Richchen"><br><strong>Richchen</strong></a><br>
      <a href="https://github.com/richchenmarasigan">GitHub Profile</a><br>
      Bag, Shop &amp; Storage
    </td>
  </tr>
</table>
## 🙏 Acknowledgements

Created as an educational project for an Object-Oriented Programming course. We thank our instructor, classmates, families, and everyone who supported the team and shared feedback during development.

---

<h2 align="center">💚 Thank you for exploring Luma! 💙</h2>

<p align="center">
  <strong>Echoes of Luma</strong> is an original student game project. All beast names, artwork, and game elements are created for this project.
</p>
