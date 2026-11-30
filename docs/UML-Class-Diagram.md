# Echoes of Luma — UML Class Diagram

This diagram is based on the current Java source under `src/`. It has two views: a grouped system map for reading the game flow and a UML class view with key attributes, methods, inheritance, and relationships.

Class view notation: filled diamonds mean composition, hollow diamonds mean aggregation, dotted arrows mean dependencies, open triangles mean inheritance, and quoted values show multiplicity.
Visibility marks follow UML: `+` public, `-` private, `#` protected, and `~` package access. `MainMenu`, `Arena`, `Beast`, `Move`, `EthicsQuestion`, `SaveData`, and the battle enums are nested inside `BattleDemo`. `MapCanvas`, `Location`, `RoadNode`, and `Waypoint` are nested inside `WorldMapPanel`. `Creature`, `CreatureInfo`, `ItemId`, and `Slot` are nested inside `CreaturePC`.

## Grouped system map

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

## UML class view

```mermaid
classDiagram
  direction TB

  class Main {
    +main(String[] args) void$
  }
  class BattleDemo {
    -frame: JFrame
    -arena: Arena
    -mainMenu: MainMenu
    -inGameMenu: InGameMenu
    -trainerSelection: TrainerSelectionPanel
    -storyIntroPanel: StoryIntroPanel
    -starterChoicePanel: StarterChoicePanel
    -worldMapPanel: WorldMapPanel
    -bagPanel: CreaturePC
    -openingScene: OpeningScene
    -activeScreen: String
    +main(String[] args) void$
    -startNewGame() void
    -startStage(int region, int stage) void
    -chooseStarter(int rosterIndex) void
    -openWorldMap(String returnScreen) void
    -openBattleBagScreen() void
    -chooseMove(int slot) void
    -capture() void
    -throwCapsule(CapsuleType capsuleType) void
    -useBattleItem(ItemId item) boolean
  }
  class MainMenu {
    -drawTitleWorld(Graphics2D g) void
    -drawTitleLogo(Graphics2D g) void
  }
  class InGameMenu {
    -resumeJourney() void
  }
  class OpeningScene {
    -frame: int
    -sceneIndex: int
    -advanceOpening() void
    -skipToTitle() void
  }
  class TrainerSelectionPanel {
    -drawTrainerCard(TrainerProfile profile, int index, int x, int y) void
  }
  class BattlePartnerPanel {
    -available: List~Beast~
    -selected: Beast
    -selectPartner(Beast beast) void
  }
  class Arena {
    ~player: Beast
    ~enemy: Beast
    ~opponentTrainer: TrainerProfile
    ~phase: Phase
    ~selectedCapsule: CapsuleType
    ~currentQuestion: EthicsQuestion
    ~trainerBattle: boolean
    ~bossBattle: boolean
    ~stageRegion: int
    ~stageNumber: int
    -nextEthicsQuestion() EthicsQuestion
    -answerEthics(int answerIndex) void
    -captureChance(CapsuleType capsuleType) double
    -beginAttunement() void
  }
  class StoryIntroPanel {
    -trainerName: String
    -lineIndex: int
    -visibleCharacters: int
    +begin(BufferedImage trainerArt, String name) void
  }
  class StarterChoicePanel {
    -onChoose: IntConsumer
    +StarterChoicePanel(String[] names, String[] types, BufferedImage[] artwork, int[] indices, IntConsumer onChoose)
  }
  class WorldMapPanel {
    -locations: Map~String, Location~
    -roadNetwork: Map~String, RoadNode~
    -completedStages: int[]
    +setTrainer(BufferedImage portrait, String name) void
    +setProgress(int[] progress) void
  }
  class MapCanvas {
    -playerX: double
    -playerY: double
    -path: List~Waypoint~
    -waypointIndex: int
    ~setPlayerAt(Location location) void
  }
  class Location {
    ~name: String
    ~description: String
    ~x: double
    ~y: double
    ~roadNodeId: String
  }
  class RoadNode {
    ~id: String
    ~x: double
    ~y: double
    ~neighbors: List~String~
  }
  class Waypoint {
    ~x: double
    ~y: double
  }
  class SaveData {
    -file: Path
    ~caught: boolean[]
    ~lessonUnlocked: boolean[]
    ~experience: int[]
    ~completedStages: int[]
    ~bagLevel: int
    ~storyComplete: boolean
    ~load() void
    ~reset() void
    ~completeStage(int region, int stage) boolean
    ~catchBeast(Beast beast) void
    ~addExperience(Beast beast, int amount) void
  }
  class Beast {
    ~name: String
    ~firstType: String
    ~secondType: String
    ~hp: int
    ~maxHp: int
    ~level: int
    ~moves: List~Move~
    ~echoPattern: EchoSymbol[]
  }
  class Move {
    ~name: String
    ~type: String
    ~kind: Kind
    ~effect: String
  }
  class EthicsQuestion {
    ~topic: String
    ~scenario: String
    ~answers: String[]
    ~correctIndex: int
    ~explanation: String
  }
  class CapsuleType {
    <<enumeration>>
    FIELD
    GROVE
    TIDE
    EMBER
    GLOAM
    STONE
    SKY
    PRISM
    ~isUnlocked() boolean
    ~bonusAgainst(Beast beast) double
  }
  class EchoSymbol {
    <<enumeration>>
    WAVE
    SPARK
    LEAF
    STAR
    MOON
  }
  class Kind {
    <<enumeration>>
    DAMAGE
    BUFF
    DEBUFF
  }
  class Phase {
    <<enumeration>>
    SELECT
    THROWING_CAPSULE
    SUMMONING
    COMMAND
    MOVE_SELECT
    CAPSULE_SELECT
    ETHICS_QUESTION
    ETHICS_FEEDBACK
    ATTUNE_REVEAL
    ATTUNE_INPUT
    ACTION_NOTICE
    ANIMATING
    RECALL_PLAYER
    RECALL_ENEMY
    RESULT
  }
  class TrainerProfile {
    <<enumeration>>
    MALE
    FEMALE
    MALE_DARK
    MALE_AZURE
    MALE_SILVER
    FEMALE_INDIGO
    FEMALE_STARLIGHT
    FEMALE_VIOLET
    FEMALE_ROSE
  }
  class CreaturePC {
    -stock: Map~ItemId, Integer~
    -party: List~Creature~
    -boxes: List~List~Creature~~
    -currentBox: int
    -coins: int
    -completedForestStage: int
    -bagLevel: int
    -femaleCharacter: boolean
    +addCaughtBeast(String name, String types, int level, int xp) boolean
    +buyItem(ItemId item, int quantity) boolean
    +grantItem(ItemId item, int amount) boolean
    +consumeItem(ItemId item, int amount) boolean
    +setCompletedForestStage(int stage) void
    +setBag(boolean female, int level, int potionCount, boolean gift) void
    +setBattleItemHandler(Predicate~ItemId~ handler, Runnable afterUse) void
    +resetGameData() void
    +getCoins() int
    +getItemCount(ItemId item) int
    +setCoins(int amount) void
    +addCoins(int amount) void
    +getPartySnapshot() List~CreatureInfo~
    +getBoxSnapshot(int box) List~CreatureInfo~
  }
  class Creature {
    ~name: String
    ~types: String
    ~level: int
    ~xp: int
    ~hp: int
    ~maxHp: int
    ~condition: String
  }
  class CreatureInfo {
    <<record>>
    +name: String
    +types: String
    +level: int
    +xp: int
    +hp: int
    +maxHp: int
    +condition: String
  }
  class ItemId {
    <<enumeration>>
    FIELD_CAPSULE
    GROVE_CAPSULE
    TIDE_CAPSULE
    EMBER_CAPSULE
    GLOAM_CAPSULE
    STONE_CAPSULE
    SKY_CAPSULE
    PRISM_CAPSULE
    POTION
    SUPER_POTION
    FULL_RESTORE
    REVIVAL_LEAF
    ANTIDOTE
    BURN_SALVE
    WAKE_HERB
    STATIC_GROUNDING
    CLEAR_BELL
    GUARD_PATCH
    CLEANSE_TONIC
    SMOKE_BOMB
    +label() String
    +price() int
  }
  class Category {
    <<enumeration>>
    CAPSULE
    HEALING
    STATUS
    TOOL
  }
  class Slot {
    ~party: boolean
    ~box: int
    ~index: int
  }
  class BagPanel {
    -female: boolean
    -bagLevel: int
    +setBag(boolean female, int level, int potionCount, boolean gift) void
  }
  class GameAudio {
    +installUiSounds() void$
    +play(Cue cue) void$
    +toggle() void$
    +startOpeningTheme() void$
    +stopOpeningTheme() void$
    +attackCue(String type) Cue$
  }
  class Cue {
    <<enumeration>>
    FOCUS
    CLICK
    BACK
    ERROR
    OPEN
    START
    CAPSULE_THROW
    CAPSULE_OPEN
    CAPSULE_BREAK
    CATCH
    ATTACK_FIRE
    ATTACK_WATER
    ATTACK_GRASS
    ATTACK_ELECTRIC
    ATTACK_ICE
    ATTACK_FIGHTING
    ATTACK_POISON
    ATTACK_GROUND
    ATTACK_FLYING
    ATTACK_ARCANE
    ATTACK_BUG
    ATTACK_ROCK
    ATTACK_GHOST
    ATTACK_DRAGON
    ATTACK_DARK
    ATTACK_STEEL
    ATTACK_FAIRY
    ATTACK_NORMAL
    ATTACK_IMPACT
    TEXT_TICK
    HEAL
    BUFF
    ATTUNE
    CORRECT
    INCORRECT
    VICTORY
    DEFEAT
    LEVEL_UP
  }
  class BeastIllustrations {
    +load(String fileName) BufferedImage$
    +draw(Graphics2D g, BufferedImage image, int x, int y, int width, int height, float alpha, boolean flip) void$
  }
  class BeastAnimator {
    -spriteSheet: BufferedImage
    -frameCount: int
    -currentFrame: int
    -secondsPerFrame: double
    +update(double deltaSeconds) void
    +draw(Graphics2D g, int x, int y, int width, int height) void
    +getFrameIndex() int
  }
  class PixelBitmapFont {
    ~drawWrapped(Graphics2D g, String text, int x, int y, int maxWidth, int lines, int scale, Color color) void$
    ~drawCentered(Graphics2D g, String text, int centerX, int y, int maxWidth, int scale, Color color) void$
  }
  class BeastDemo {
    -currentArt: BufferedImage
    -currentName: String
    -x: double
    -direction: double
    -tick: int
    -updateGame() void
    +main(String[] args) void$
  }
  class PixelBitmapLabel {
    -text: String
    ~setText(String text) void
    #paintComponent(Graphics graphics) void
  }
  class JPanel

  Main ..> BattleDemo : starts
  BattleDemo "1" *-- "1" MainMenu : owns
  BattleDemo "1" *-- "1" InGameMenu : owns
  BattleDemo "1" *-- "1" OpeningScene : owns
  BattleDemo "1" *-- "1" TrainerSelectionPanel : owns
  BattleDemo "1" *-- "1" StoryIntroPanel : owns
  BattleDemo "1" *-- "0..1" StarterChoicePanel : creates after story
  BattleDemo "1" *-- "1" WorldMapPanel : owns
  BattleDemo "1" *-- "1" CreaturePC : owns integrated bag and shop
  BattleDemo "1" *-- "1" Arena : owns battle engine
  BattleDemo "1" *-- "1" SaveData : owns progress data
  BattleDemo ..> BattlePartnerPanel : opens after encounter
  BattleDemo ..> GameAudio : plays cues
  BattleDemo ..> BeastIllustrations : loads and draws art
  BattleDemo ..> PixelBitmapFont : draws dialogue
  StoryIntroPanel ..> BattleDemo : completes through callback
  WorldMapPanel ..> BattleDemo : starts stages through callback
  WorldMapPanel "1" *-- "1" MapCanvas : contains
  WorldMapPanel "1" *-- "5" Location : registers destinations
  WorldMapPanel "1" *-- "0..*" RoadNode : builds road graph
  MapCanvas "1" *-- "0..*" Waypoint : animates player path
  WorldMapPanel ..> BeastIllustrations : draws trainer art
  Arena --> Beast : battles
  Arena ..> Move : selects and resolves
  Arena ..> EthicsQuestion : presents
  Arena ..> CapsuleType : calculates capture odds
  Arena ..> EchoSymbol : runs attunement
  Arena ..> Kind : resolves move effects
  Arena ..> Phase : tracks battle state
  Arena ..> TrainerProfile : selects opponent
  Beast "1" *-- "5" Move : owns move set
  Beast ..> EchoSymbol : has attunement pattern
  SaveData ..> Beast : saves roster indices and XP
  CreaturePC "1" *-- "0..246" Creature : stores party and boxes
  CreaturePC ..> CreatureInfo : exports snapshots
  CreaturePC ..> ItemId : stock and shop catalog
  ItemId ..> Category : groups supplies
  CreaturePC ..> Slot : tracks selected storage slot
  BattleDemo ..> CreaturePC : syncs catches and battle items
  BattleDemo *-- PixelBitmapLabel : owns stage result label
  PixelBitmapLabel --|> JPanel
  BagPanel --|> JPanel
  StoryIntroPanel --|> JPanel
  StarterChoicePanel --|> JPanel
  WorldMapPanel --|> JPanel
  MapCanvas --|> JPanel
  CreaturePC --|> JPanel
  BeastDemo --|> JPanel
  MainMenu --|> JPanel
  InGameMenu --|> JPanel
  TrainerSelectionPanel --|> JPanel
  BattlePartnerPanel --|> JPanel
  Arena --|> JPanel
  BeastDemo ..> BeastIllustrations : previews creature art
  BeastAnimator ..> BufferedImage : slices a sprite sheet
```

`BagPanel` and `BeastDemo` are standalone utility screens; the integrated in-game inventory, shop, dex, and storage are provided by `CreaturePC`. `BeastAnimator` is a reusable sprite-sheet helper; current battle and map artwork is loaded through `BeastIllustrations`.