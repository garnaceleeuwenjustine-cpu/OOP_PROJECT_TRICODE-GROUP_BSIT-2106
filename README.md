<p align="center">
  <img src="assets/readme-title-loop.gif" alt="Echoes of Luma animated title banner with a shimmering logo and sparkles" width="100%">
</p>

<div align="center">
  <h1>✨ ECHOES OF LUMA ✨</h1>
  <h3>Catch. Learn. Grow. — A Beast Trainer Adventure</h3>
</div>

## Project Description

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

## Problem Being Addressed

Ethics lessons are often presented separately from the activities students enjoy. *Echoes of Luma* explores how ethical reflection can fit naturally into a game: players consider a scenario during a beast encounter, choose a response, and receive feedback and a related learning as they progress.

## Project Objectives

- Build a story-led Java desktop RPG with a world map, staged progression, and turn-based beast battles.
- Let players choose a starter partner, catch beasts, and manage a party, storage, shop, and items.
- Connect gameplay to values such as honesty, fairness, empathy, and responsibility through scenario-based questions.
- Apply object-oriented programming concepts in a complete, interactive application.

## Target Users

- Players who enjoy casual role-playing, exploration, and creature-collection games.
- Students and classroom audiences interested in discussing ethical choices through interactive scenarios.
- Learners reviewing Java and object-oriented programming through a desktop application.

## Project Features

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

## Technologies Used

- **Java 25 or newer** for the game and its application logic.
- **Java Swing, AWT, and Java2D** for the desktop interface, custom drawing, keyboard input, and animation.
- **Java Sound API** for original chiptune-style effects synthesized at runtime; no downloaded audio is required.
- **ImageIO** for loading the game's PNG and JPEG artwork.
- **JDK tools (`javac` and `java`)** through the included Windows `build.bat` and `run.bat` scripts. VS Code's Java extension is optional.

## OOP Principles Applied

### 🔒 Encapsulation

The <code>CreaturePC</code> screen keeps party members, storage boxes, item stock, and save-file details inside the class. Other game screens interact through public methods such as <code>buyItem</code>, <code>consumeItem</code>, and <code>grantItem</code>, so the inventory can validate changes and refresh its display in one place.

    private final Map<ItemId, Integer> stock = new EnumMap<>(ItemId.class);
    private final List<Creature> party =
        new ArrayList<>(Collections.nCopies(PARTY_SIZE, null));
    private final List<List<Creature>> boxes = new ArrayList<>();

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

### 🧩 Abstraction

The map and audio systems expose small operations so callers do not need to handle their internal drawing, route calculations, waveform synthesis, or audio playback.

    worldMapPanel.setTrainer(trainerPortrait, trainerName);
    worldMapPanel.setProgress(stageProgress);
    GameAudio.play(GameAudio.Cue.CLICK);

For example, <code>WorldMapPanel</code> converts a destination choice into road-based movement, while <code>GameAudio</code> maps a cue to the sound played by the game.

### 🔗 Composition

<code>BattleDemo</code> coordinates the story, starter selection, world map, battle arena, menu, and <code>CreaturePC</code> screens. The map panel owns its map canvas and road data; the inventory panel owns its party, storage, and item views.

## Project Structure

    EchoesOfLuma/
    ├── .vscode/
    │   └── launch.json
    ├── assets/
    │   ├── bags/
    │   ├── battle-backgrounds/
    │   ├── beasts/
    │   ├── maps/
    │   ├── trainers/
    │   └── title-screen.png
    ├── docs/
    │   ├── Project-Proposal.docx
    │   └── UML-Class-Diagram.md
    ├── screenshots/
    │   ├── justine.png     (team portrait)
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
    ├── tools/
    │   └── BeastSvgExporter.java
    ├── build.bat
    ├── run.bat
    └── README.md           (includes the UML diagram below)

The repository also keeps a few earlier standalone source and image files at the root. The launch scripts compile the files under <code>src/</code>.

### Main Roles

- <code>Main</code> and <code>BattleDemo</code> launch the game and coordinate the title screen, story, map, battles, and results.
- <code>StoryIntroPanel</code>, <code>StarterChoicePanel</code>, and <code>WorldMapPanel</code> present the opening story, partner selection, and location progression.
- <code>CreaturePC</code> manages the integrated party, storage, shop, dex, and inventory. <code>BagPanel</code> is a standalone bag-style screen.
- <code>GameAudio</code>, <code>BeastAnimator</code>, <code>BeastIllustrations</code>, and <code>PixelBitmapFont</code> support the game's sound, creature visuals, animation, and text style.

### UML Class Diagram

This grouped map follows the visual style you shared. The full UML class view includes key attributes, operations, inheritance, and composition in [docs/UML-Class-Diagram.md](docs/UML-Class-Diagram.md).

```mermaid
flowchart TD
  player(("Player"))

  subgraph group_start["Application and screens"]
    main["<b>Main</b><br/>[src/Main.java]<br/>+ main(args): void"]
    game["<b>BattleDemo</b><br/>[src/echoesofluma/BattleDemo.java]<br/>- activeScreen: String<br/>- arena: Arena<br/>+ main(args): void<br/>- startStage(region, stage): void<br/>- chooseMove(slot), capture(): void<br/>- useBattleItem(item): boolean"]
    opening["<b>OpeningScene</b><br/>[BattleDemo inner class]<br/>- frame, sceneIndex: int<br/>- advanceOpening(): void"]
    story["<b>StoryIntroPanel</b><br/>[StoryIntroPanel.java]<br/>- lineIndex, visibleCharacters: int<br/>+ begin(trainerArt, name): void"]
    starter["<b>StarterChoicePanel</b><br/>[StarterChoicePanel.java]<br/>- onChoose: IntConsumer<br/>+ constructor(names, types, artwork, indices, onChoose)"]
    menus["<b>MainMenu / InGameMenu</b><br/>[BattleDemo inner classes]<br/>New Game, Continue, Settings<br/>Bag, Dex, Storage, Shop, Learnings"]
    trainers["<b>TrainerSelectionPanel</b><br/>[BattleDemo inner class]<br/>Select a trainer profile"]
    partner["<b>BattlePartnerPanel</b><br/>[BattleDemo inner class]<br/>- available: List&lt;Beast&gt;<br/>- selected: Beast"]
  end

  subgraph group_map["World map and progression"]
    world["<b>WorldMapPanel</b><br/>[WorldMapPanel.java]<br/>- locations, roadNetwork<br/>- completedStages: int[5]<br/>+ setTrainer(portrait, name): void<br/>+ setProgress(progress): void"]
    canvas["<b>MapCanvas</b><br/>[WorldMapPanel inner class]<br/>- playerX, playerY: double<br/>- path: List&lt;Waypoint&gt;<br/>~ setPlayerAt(location): void"]
    location["<b>Location</b><br/>~ name, description: String<br/>~ x, y: double<br/>~ roadNodeId: String"]
    road["<b>RoadNode</b><br/>~ id: String<br/>~ x, y: double<br/>~ neighbors: List&lt;String&gt;"]
    waypoint["<b>Waypoint</b><br/>~ x, y: double"]
    save["<b>SaveData</b><br/>[BattleDemo inner class]<br/>~ caught, lessonUnlocked: boolean[]<br/>~ experience, completedStages: int[]<br/>~ lastBeast, bagLevel, storyComplete<br/>~ load(), reset(), completeStage(...)"]
  end

  subgraph group_battle["Battle and learning"]
    arena["<b>Arena</b><br/>[BattleDemo inner class]<br/>~ player, enemy: Beast<br/>~ phase: Phase<br/>~ selectedCapsule: CapsuleType<br/>~ currentQuestion: EthicsQuestion<br/>- nextEthicsQuestion(), answerEthics(...)"]
    beast["<b>Beast</b><br/>~ name, types: String<br/>~ hp, maxHp, level: int<br/>~ moves: List&lt;Move&gt;<br/>~ echoPattern: EchoSymbol[]"]
    move["<b>Move</b><br/>~ name, type, effect: String<br/>~ kind: Kind"]
    ethics["<b>EthicsQuestion</b><br/>~ topic, scenario: String<br/>~ answers: String[]<br/>~ correctIndex: int<br/>~ explanation: String"]
    capsule["<b>CapsuleType</b><br/>[enum]<br/>~ affinity, unlock stage<br/>~ isUnlocked(), bonusAgainst(beast): double"]
    echo["<b>EchoSymbol / Kind / Phase</b><br/>[enums]<br/>Attunement symbols, move effects,<br/>and battle state"]
  end

  subgraph group_inventory["Party, bag, storage, and shop"]
    pc["<b>CreaturePC</b><br/>[CreaturePC.java]<br/>- stock: Map&lt;ItemId, Integer&gt;<br/>- party, boxes: Creature lists<br/>- coins, bagLevel: int<br/>+ addCaughtBeast(...): boolean<br/>+ buyItem(...): boolean<br/>+ getPartySnapshot(): List&lt;CreatureInfo&gt;"]
    creature["<b>Creature</b><br/>~ name, types, condition: String<br/>~ level, xp, hp, maxHp: int"]
    item["<b>ItemId</b><br/>[enum]<br/>Capsules, potions, cures, tools<br/>~ price, unlockStage, heal: int"]
    info["<b>CreatureInfo</b><br/>[record]<br/>name, types, level, xp,<br/>hp, maxHp, condition"]
    bag["<b>BagPanel</b><br/>[BagPanel.java]<br/>Standalone bag-style screen<br/>+ setBag(female, level, potions, gift): void"]
  end

  subgraph group_support["Art, animation, audio, and text"]
    illustrations["<b>BeastIllustrations</b><br/>[BeastIllustrations.java]<br/>+ load(fileName): BufferedImage<br/>+ draw(...): void"]
    animator["<b>BeastAnimator</b><br/>[BeastAnimator.java]<br/>- currentFrame, frameCount: int<br/>+ update(deltaSeconds): void<br/>+ draw(...): void"]
    audio["<b>GameAudio</b><br/>[GameAudio.java]<br/>+ play(cue): void<br/>+ toggle(): void<br/>+ startOpeningTheme(): void"]
    font["<b>PixelBitmapFont</b><br/>[PixelBitmapFont.java]<br/>~ drawWrapped(...): void<br/>~ drawCentered(...): void"]
    preview["<b>BeastDemo</b><br/>[BeastDemo.java]<br/>Standalone artwork preview<br/>Uses BeastIllustrations"]
  end

  player -->|"starts"| main
  main -->|"launches"| game
  game -->|"owns and switches"| menus
  game -->|"plays"| opening
  game -->|"starts"| trainers
  game -->|"starts story"| story
  story -->|"continues to"| starter
  game -->|"opens"| world
  world -->|"stage callback"| game
  game -->|"runs encounter"| arena
  game -->|"records progress"| save
  world -->|"reads progression"| save
  game -->|"synchronizes party and items"| pc
  pc -->|"battle item callback"| game
  pc -->|"exports snapshots"| info
  pc -->|"stores"| creature
  pc -->|"uses item catalog"| item
  arena -->|"battles"| beast
  arena -->|"asks ethical questions"| ethics
  arena -->|"throws"| capsule
  arena -->|"records capture and XP"| save
  beast -->|"has five"| move
  beast -->|"loads art with"| illustrations
  world -->|"draws trainer with"| illustrations
  game -->|"plays cues with"| audio
  game -->|"draws dialogue with"| font
  preview -->|"loads and draws"| illustrations
  world -->|"contains canvas"| canvas
  canvas -->|"follows"| waypoint
  world -->|"contains destinations"| location
  world -->|"connects paths with"| road

  classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
  classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
  classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
  classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
  classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
  class player,main,game,opening,story,starter,menus,trainers,partner toneBlue
  class arena,beast,move,ethics,capsule,echo toneAmber
  class world,canvas,location,road,waypoint,save toneMint
  class pc,creature,item,info,bag toneRose
  class illustrations,animator,audio,font,preview toneIndigo
```

---

## How to Run the Program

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

## Sample Screenshots / Output / Highlights

The repository includes looping title and map animations built from the game's original artwork, along with battle backgrounds. These are visual highlights, not captured screenshots of the running interface; gameplay screenshots have not yet been added.

### Animated Title Banner

<p align="center">
  <img src="assets/readme-title-loop.gif" alt="The Echoes of Luma title scene with twinkling light and a moving logo shimmer" width="800">
</p>

### World Map Route Animation

<p align="center">
  <img src="assets/readme-map-route.gif" alt="A glowing marker traveling along Luma's connected road routes" width="480">
</p>

### Battle Backgrounds

| Starting Forest | Whispering Forest | Ember Mountain |
| :---: | :---: | :---: |
| <img src="assets/battle-backgrounds/starting-forest.png" alt="Starting Forest" width="320"> | <img src="assets/battle-backgrounds/whispering-forest.png" alt="Whispering Forest" width="320"> | <img src="assets/battle-backgrounds/ember-mountain.png" alt="Ember Mountain" width="320"> |

| Ethics Academy | Luma Harbor |
| :---: | :---: |
| <img src="assets/battle-backgrounds/ethics-academy.png" alt="Ethics Academy" width="320"> | <img src="assets/battle-backgrounds/luma-harbor.png" alt="Luma Harbor" width="320"> |

## Known Limitations

- This version is an offline, single-player desktop game. It does not include online play, multiplayer, or cloud save synchronization.
- The included launch scripts are Windows batch files and require JDK 25 or newer.
- The available regions, beasts, moves, and ethics scenarios are limited to the content included with this version.
- The animated artwork shown above is a project highlight; captured screenshots of the running gameplay have not yet been added.

## Future Improvements

- Add more regions, beasts, moves, boss encounters, and ethics scenarios.
- Add automated checks for stage progression, battle outcomes, catching, and inventory behavior.
- Add cross-platform launch scripts and improve support for different window sizes and accessibility preferences.
- Include screenshots and short recordings of the finished game in action.

## Thank You Message

<p align="center">
  <img src="assets/readme-thank-you.gif" alt="Thank you, Ma'am Fatima! The original sticker floats beside pixel beasts that walk, sit, and lie down." width="100%">
</p>

## Team Members and Roles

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

## Project Contributors

This is a collaborative project by the four team members listed above. GitHub records merged commits on the [repository contributors page](https://github.com/garnaceleeuwenjustine-cpu/OOP_PROJECT_TRICODE-GROUP_BSIT-2106/graphs/contributors); the team table above links each member's profile and role.

## Acknowledgment

Created as an educational project for an Object-Oriented Programming course. We thank our instructor, classmates, families, and everyone who supported the team and shared feedback during development.

---

<h2 align="center">💚 Thank you for exploring Luma! 💙</h2>

<p align="center">
  <strong>Echoes of Luma</strong> is an original student game project. All beast names, artwork, and game elements are created for this project.
</p>
