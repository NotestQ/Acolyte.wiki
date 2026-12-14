# Playable content

These are separate examples for [TrailKit](https://github.com/NotestQ/Acolyte/wiki/SDK#adding-content). `trail` is our class, `courier` our background and `footwork` our affinity.

If you're following along with the SDK guide, replace the corresponding example in TrailKit. E.g. if you leave `giveCourierArrows` connected and also connect the [OnStartingLoadout](#onstartingloadout) example below, Courier will give you 24 arrows.

[PlayerClass](#playerclass) / [Background](#background) / [Affinity](#affinity) / [StartingLoadout](#startingloadout) / [StartingItem](#startingitem) / [StartingSkill](#startingskill) / [Item](#item) / [Player](#player) / [Registry lookups](#registry-lookups)

## Registration

Call `Register` from your mod's `init`. If you only want to add a background or an affinity to a vanilla class you can skip registering a class altogether.

```cpp
#include <Acolyte/playerclass.h>
#include <Acolyte/background.h>
#include <Acolyte/affinity.h>
#include <Acolyte/loadout.h>
```

All three `Register` functions return a `std::optional` containing a pointer to what you just registered. If Acolyte can't find your DLL or the folder you specified, the optional will be empty. You can also run out of background and affinity IDs.

If two mods register a class with the same name, both will get the same class. E.g. if I call `SetStats` on it I'd be changing the other mod's class as well. This also applies to backgrounds and affinities. A class and a background can have the same name.

Keep the display name and your mod's manifest name the same between updates. Acolyte uses both to find the player's [saved class, background and affinities](https://github.com/NotestQ/Acolyte/wiki/SDK#loading-a-save).

## PlayerClass

### Register

Registers a class and loads its assets by default. `className` is the folder's name under `classes/` and `displayName` is the name you'll see on the death screen.

```cpp
auto runner = sdk::PlayerClass::Register("runner", "Trail Runner"); // classes/runner/
// Or, if the folder is also named "Trail Runner"
// auto runner = sdk::PlayerClass::Register("Trail Runner");
if (!runner) return;
auto trail = *runner;
```

Character selection uses `text.png` for the class' name. Changing `displayName` won't change the lettering in the menu.

### RegisterFromPath

Same as `Register`, except you provide the path to the folder containing `text.png` and the [palette folders](https://github.com/NotestQ/Acolyte/wiki/SDK#adding-content). If you keep your classes in `content/classes/`, replace the first line above with the following.

```cpp
auto runner = sdk::PlayerClass::RegisterFromPath("Acolyte/mods/TrailKit/content/classes/runner", "Trail Runner");
```

### SetStats

Sets any of `STR`, `DEX`, `VIT`, `SPD`, `STA`, `INT` and `LUK`. Stats you omit keep their previous values.

```cpp
trail->SetStats({.DEX = 6, .SPD = 5});
trail->SetStats({.DEX = 7}); // SPD is still 5
```

### SetLoadout

Sets the class' starting items, skills and unarmed weapon. Every new player of that class gets their own items.

```cpp
StartingLoadout kit;
kit.items = {
    {.type = ITEMTYPE_BOW, .placement = ItemPlacement::StartingWeapon},
    {.type = ITEMTYPE_BOOTS, .placement = ItemPlacement::Equipped}
};
kit.skills = {{.type = HEAL, .charges = 2}};
trail->SetLoadout(kit);
// Or, since SetStats returns the class pointer, you can chain the two
// trail->SetStats({.DEX = 6, .SPD = 5})->SetLoadout(kit);
```

Each call replaces the previous loadout. If I call `SetLoadout` a second time with just `skills`, I'll lose the bow and boots. Set both `kit.items` and `kit.skills` before calling it.

`SetLoadout` returns the class pointer. If you pass an item you've already created, it returns `nullptr` and keeps the previous loadout. You wouldn't want two players using the exact same bow. If you want to create an item yourself for each player, check out [StartingItem::From](#from).

### LoadAssets

Queues the class' text, icon and palettes to be loaded. You only need to call this yourself if you passed `false` for `loadAssets`.

```cpp
auto runner = sdk::PlayerClass::Register("runner", "Trail Runner", false);
if (!runner) return;
// If you're generating the palettes yourself, do so before calling LoadAssets
(*runner)->LoadAssets();
```

### LoadText, LoadIcon, LoadPalettes

`LoadText` loads `text.png` and `LoadIcon` loads the optional `icon.png` behind it. Both are 64×64. `LoadPalettes` loads the sprites under `1/` through `4/`.

If you want to load them individually, replace the call to `LoadAssets()` above with the following. All three functions return the class pointer.

```cpp
// Include <Acolyte/resources.h>
sdk::Resources::OnResourceInitialized.connect([trail = *runner]() {
    trail->LoadText()->LoadIcon()->LoadPalettes();
});
```

### GetPlayableClassCount

Gets the amount of playable classes. E.g. if the only class I've registered is Trail Runner, this returns 6. Random and Skeleton aren't included.

```cpp
int amount = sdk::PlayerClass::GetPlayableClassCount();
```

## Background

### Register

Registers a background. `backgroundName` is the folder's name under `backgrounds/` and `displayName` is the name in the character selection menu.

```cpp
auto courierEntry = sdk::Background::Register("courier", "Courier"); // backgrounds/courier/icon.png
// Or, if the folder is named "Courier"
// auto courierEntry = sdk::Background::Register("Courier");
if (!courierEntry) return;
auto courier = *courierEntry;
```

### RegisterFromPath

Takes the path to the folder containing the 24×24 `icon.png`.

```cpp
auto courierEntry = sdk::Background::RegisterFromPath("Acolyte/mods/TrailKit/content/backgrounds/courier", "Courier");
```

### LoadAssets, LoadIcon

`LoadAssets` queues the background's icon to be loaded. `LoadIcon` loads it immediately, so only call it once resources have been loaded. Both return the background pointer.

```cpp
auto courierEntry = sdk::Background::Register("courier", "Courier", false);
if (courierEntry) (*courierEntry)->LoadAssets();
```

### description, positive, negative

The background's description, benefits and drawbacks in the character selection menu. These are just strings, you'll still have to give the player the arrows yourself.

```cpp
courier->description = "You deliver arrows for a living.";
courier->positive = {"Start with 12 extra arrows."};
courier->negative = {"Start with 1 less Strength."}; // See OnApply below
```

### unlocked

Whether the background is unlocked by default. Defaults to `true`.

```cpp
courier->unlocked = false; // Still shows up in the menu, albeit locked
```

### OnCheckAvailability

Fired when Vagante gets the available backgrounds for a class. `shown` starts as `true` and `unlocked` starts as whatever you set `courier->unlocked` to.

If I only wanted Courier to show up for Trail Runner, I'd leave `courier->unlocked` at `true` and do the following.

```cpp
courier->OnCheckAvailability.connect([trail](int classIndex, bool& shown, bool& unlocked) {
    if (classIndex != trail->index) shown = false;
});
```

Or, if I wanted Courier to show up for all classes but only be selectable by Rogues, I'd do this instead.

```cpp
courier->OnCheckAvailability.connect([](int classIndex, bool& shown, bool& unlocked) {
    unlocked = classIndex == CLASS_ROGUE;
});
```

### OnGetAvailable

Fired after `OnCheckAvailability` for all the backgrounds. `backgrounds` contains the background type and whether or not it's unlocked, including vanilla backgrounds.

When `all` is true, `OnCheckAvailability` is skipped. The server asks for all backgrounds since whether or not I've unlocked Courier shouldn't interfere with another player picking it.

```cpp
sdk::Background::OnGetAvailable.connect([](int classIndex, sdk::Background::BackgroundList& backgrounds, bool all) {
    if (all || classIndex != CLASS_ROGUE) return;
    for (auto& [type, unlocked] : backgrounds) {
        if (type == BG_WANTED) unlocked = true; // Let Rogues pick Wanted
    }
});
```

### Refresh

Gets the available backgrounds again for a `PlayerMenu*`. If an unlock condition changed while the character menu was open, you can refresh it from `sdk::UI::OnStep`.

```cpp
#include <Acolyte/ui.h>
#include <Vagante/client.h>

static bool refreshBackgrounds = false; // Set to true when your unlock condition changes

static void updateBackgrounds(Client* client, Input*) {
    if (!client || !refreshBackgrounds) return;
    refreshBackgrounds = false;

    for (auto& menu : client->gameEngine.playerMenus) {
        if (menu && menu->playerCustomizeMenu) sdk::Background::Refresh(menu.get());
    }
}

// In init()
// sdk::UI::OnStep.connect(updateBackgrounds);
```

### OnStartingLoadout

Fired once when a player starts a new character with this background. The loadout already contains the class' items and Vagante's starting items.

```cpp
courier->OnStartingLoadout.connect([](Player&, StartingLoadout& loadout) {
    loadout.items.push_back({.type = ITEMTYPE_ARROW, .count = 12});
});
```

### OnApply

Fired when the background is applied, before Vagante calculates the player's stats. This is where we'd subtract the 1 Strength mentioned in `negative`.

```cpp
courier->OnApply.connect([](Player& player) {
    if (player.statBonuses.size() > STR_STAT) player.statBonuses[STR_STAT] -= 1;
});
```

When loading a save, Vagante calls `OnApply` and then restores the saved stat bonuses. The player won't lose another point of Strength every time they load. `OnStartingLoadout` is skipped altogether.

## Affinity

### Register

Registers an affinity. `affinityName` is the name of the folder under `affinities/`, `displayName` is the name in the affinity menu and `levels` is the amount of skills in the tree. Defaults to 4 levels and needs at least one.

In the [SDK example](https://github.com/NotestQ/Acolyte/wiki/SDK#adding-content) Footwork only has one level. Change the 1 in the original `Register` call to 2. Calling `Register` again would give you the same tree with just one level.

```cpp
auto footworkEntry = sdk::Affinity::Register("footwork", "Footwork", 2); // affinities/footwork/icon.png
// Or, if your folder is named "Footwork"
// auto footworkEntry = sdk::Affinity::Register("Footwork", 2);
if (!footworkEntry) return;
auto footwork = *footworkEntry;
if (footwork->skills.size() < 2) return; // Another mod might've registered Footwork before us
```

### RegisterFromPath

Takes the path to the folder containing the tree's 14×14 `icon.png`. You only need one icon per tree.

```cpp
auto footworkEntry = sdk::Affinity::RegisterFromPath("Acolyte/mods/TrailKit/content/affinities/footwork", "Footwork", 2);
```

### LoadAssets, LoadIcon

Same as [Background](#loadassets-loadicon). If you passed `false` for `loadAssets`, you can queue the icon yourself.

```cpp
auto footworkEntry = sdk::Affinity::Register("footwork", "Footwork", 2, false);
if (footworkEntry) (*footworkEntry)->LoadAssets();
```

### skills

Contains one `AffinitySkill` per level. `Register` already resized the vector, so `skills[0]` is the first skill and `skills[1]` the second.

### OnApply

Fired when the player learns the skill. Each skill has its own `OnApply`.

```cpp
auto& tumble = footwork->skills[0];
tumble.name = "Tumble";
tumble.description = "Unlock the dodge roll.";
tumble.OnApply.connect([](Player& player) {
    player.attributes.canRoll = true;
});

auto& wallJump = footwork->skills[1];
wallJump.name = "Wall Jump";
wallJump.description = "Jump off walls.";
wallJump.OnApply.connect([](Player& player) {
    player.attributes.rogueWallJump = true;
});
```

If I have 2 points in Footwork and reconnect, both functions will be called again. Vagante saves and syncs the level I have in Footwork. It's our mod that sets `canRoll` and `rogueWallJump` again. If I gave the player an item here, they'd get another one every time.

If you're giving the player an ability outside of an affinity, check out [saving extra data](https://github.com/NotestQ/Acolyte/wiki/Multiplayer#saving-and-copying-extra-data).

### availableToRandom

Whether or not Random can roll this affinity. Defaults to `true`.

```cpp
footwork->availableToRandom = false; // Trail Runner can still have Footwork
```

### SetClassAffinities

Replaces the class' affinity trees for new characters. You can mix vanilla and custom trees and give them to any class from Knight through Skeleton or a class you've registered.

The order you pass them in is the order they'll appear in. Duplicates and `STATS` are ignored. Pass `{}` to remove all class trees. Random keeps the trees it rolled.

```cpp
auto tree = static_cast<AffinityType>(footwork->index);
sdk::Affinity::SetClassAffinities(trail->index, {tree, ARCHERY});
// Or, if you wanted to replace Rogue's class trees as well
// sdk::Affinity::SetClassAffinities(CLASS_ROGUE, {tree, DAGGER, ARCHERY});
```

Returns `false` for an unknown class, an unknown affinity, or more than 250 distinct class trees. A failed call keeps the previous selection.

### SetClassStatTrees

Sets which stats the player can level. You can use `STR_STAT`, `DEX_STAT`, `VIT_STAT`, `INT_STAT` and `LUK_STAT`. Vagante keeps them in that order and ignores duplicates.

```cpp
sdk::Affinity::SetClassStatTrees(trail->index, {DEX_STAT, VIT_STAT, LUK_STAT});

// Or pass {} to keep just the class trees
// sdk::Affinity::SetClassStatTrees(trail->index, {});
```

E.g. I could remove `DEX_STAT` and still give Trail Runner 6 Dexterity with `SetStats`. If I remove both the class and stat trees, the Affinities tab is skipped altogether.

Omit this call to keep the usual stat trees. Returns `false` for an unknown class or unsupported stat and keeps the previous selection. Saves and reconnects restore the trees the player had.

### Find

Gets the first affinity of the given type on a player, or `nullptr` if they don't have that tree. Having the tree doesn't mean they've spent a point in it.

```cpp
static bool learnedTumble(Player& player) {
    auto footwork = sdk::Affinity::GetByName("Footwork");
    if (!footwork) return false; // Footwork wasn't registered

    auto tree = sdk::Affinity::Find(&player, (*footwork)->index);
    return tree && tree->level >= 1;
}
```

`Find(&player, STATS)` would give you the first stat tree. If you wanted Dexterity specifically you'd have to check `stat` as well.

```cpp
static Affinity* getDexterityTree(Player& player) {
    for (auto tree : player.affinities) {
        if (tree && tree->affinityType == STATS && tree->stat == DEX_STAT) return tree;
    }
    return nullptr;
}
```

## StartingLoadout

Include `<Acolyte/loadout.h>`. For a new character, Acolyte builds a single loadout in this order.

1. Start with the class's [SetLoadout](#setloadout) entries and collect Vagante's starting items and skills.
2. Run the selected background's [OnStartingLoadout](#onstartingloadout). Courier adds twelve arrows here.
3. Run [sdk::Player::OnStartingLoadout](#onstartingloadout-1) for any changes that apply across backgrounds.
4. Give the player the items and teach them the skills in the finished lists.

Loading a save restores the existing inventory and skills. To give something during a run, use [Give](#give) or [Teach](#teach).

### items, skills

`items` is a vector of `StartingItem` and `skills` a vector of `StartingSkill`. You can also change or remove an entry Vagante already added. E.g. if I wanted all Mages to start with Fireball in place of Frost Nova, I'd do the following.

```cpp
sdk::Player::OnStartingLoadout.connect([](Player& player, StartingLoadout& loadout) {
    if (player.playerClass != CLASS_MAGE) return;

    for (auto& skill : loadout.skills) {
        if (skill.type == FROST_NOVA) skill.type = FIREBALL;
    }
});
```

### unarmedWeapon

Sets the attack script and weapon properties to use when the player is unarmed.

This is how I'd give a custom Skeleton class the same unarmed attack and Throw Bone as a vanilla skeleton. `skeleton` here is the class pointer you get from [Register](#register).

```cpp
StartingLoadout loadout;
loadout.unarmedWeapon = UnarmedWeapon{.attackScript = "player-swing", .properties = "bone-melee"};
loadout.skills.push_back({.type = THROW_BONE, .selected = true});
skeleton->SetLoadout(loadout);
```

## StartingItem

### type, count

`type` is the `ItemType`. `count` defaults to 1. Only change it for stackable items.

### placement

Where the item will go when the player receives it. Defaults to `ItemPlacement::Inventory`.

```cpp
StartingItem arrows = {.type = ITEMTYPE_ARROW, .count = 12};
StartingItem potion = {.type = ITEMTYPE_POTION_HEAL, .placement = ItemPlacement::QuickSlot};
StartingItem boots = {.type = ITEMTYPE_BOOTS, .placement = ItemPlacement::Equipped};
StartingItem bow = {.type = ITEMTYPE_BOW, .placement = ItemPlacement::StartingWeapon};

StartingLoadout kit;
kit.items = {bow, arrows, boots, potion};
trail->SetLoadout(kit);
```

### attributes

Each `StartingAttribute` takes an `AttributeType` and a `float`. To give the boots above an extra point of Dexterity, add this before copying `boots` into `kit.items`.

```cpp
boots.attributes.push_back({ATTRIBUTE_DEX, 1.f});
```

### cursed, permanentCursed, artifact, absoluteCursed

All four default to `false`. `permanentCursed` also sets `cursed`. As with `attributes`, set these before adding `boots` to `kit.items`.

```cpp
boots.artifact = true;
boots.cursed = true;
// Or, if you don't want the player to be able to get rid of them at all
// boots.absoluteCursed = true;
```

An absolutely cursed item can't be dropped or uncursed with a scroll. If I die in multiplayer wearing those boots they'll be unequipped as usual. I still can't drop them as a skeleton, and when I'm revived they'll be equipped again.

### From

`loadout.items` holds `StartingItem` entries. If you already created a wand, `StartingItem::From(wand)` lets you put that exact wand in the list. A new entry with just `.type = ITEMTYPE_WAND` would make a second wand with its own charges.

```cpp
sdk::Player::OnStartingLoadout.connect([](Player& player, StartingLoadout& loadout) {
    auto wand = sdk::Item::Create(player.level, player.x, player.y, ITEMTYPE_WAND);
    if (!wand) return;

    wand->wandCharges = wand->maxWandCharges;
    loadout.items.push_back(StartingItem::From(wand)); // The player starts with the wand you just charged
});
```

The wand goes in the inventory by default. Use `StartingItem::From(wand, ItemPlacement::Equipped)` to equip it.

If you want to give the wand immediately, [Give](#give) accepts `wand` directly. Use one or the other so you only give it once.

## StartingSkill

### type

The `SkillType` you want the player to start with, e.g. `HEAL`.

### charges

Sets both `charges` and `baseMaxCharges`. Omit it to use Vagante's default. `-1` gives the player unlimited charges.

### selected

Whether to select this skill for the player. Defaults to `false`.

```cpp
StartingSkill heal = {.type = HEAL, .charges = 2, .selected = true};
StartingSkill iceBolt = {.type = ICE_BOLT}; // Default charges
StartingSkill fireball = {.type = FIREBALL, .charges = -1};

StartingLoadout kit;
kit.skills = {heal, iceBolt, fireball}; // Heal will be selected
trail->SetLoadout(kit);
```

## Item

The following patch examples use [acolyte_enable_patches](https://github.com/NotestQ/Acolyte/wiki/Patches#enable-attributes-in-cmake).

### Create

Creates an item at the given coordinates and returns a `std::shared_ptr<Item>`. Returns an empty pointer if `level` is null, `type` is invalid or `count` is less than 1.

`Create` by itself doesn't give the item to anyone or place it on the ground. If you want a monster to drop a healing potion in place of a poison potion, you can replace the item in [Monster::DropLoot](https://github.com/NotestQ/Acolyte/wiki/Patches#monsterdroploot).

```cpp
#include <Acolyte/patches.h>
#include <Acolyte/loadout.h>

[[acolyte::patch(Monster::DropLoot, Prefix)]]
static void replacePoison(Monster& monster, std::shared_ptr<Item>& item) {
    if (!item || item->itemType != ITEMTYPE_POTION_POISON) return;

    auto potion = sdk::Item::Create(monster.level, item->x, item->y, ITEMTYPE_POTION_HEAL, item->count);
    if (potion) item = potion; // Vagante will drop it for us
}
```

### AddAttribute

Adds an attribute to an item you've already created. Check out the boots in [Give](#give) below.

### Give

Gives a player an item. You can pass either a `StartingItem` or an item you've already created. You don't need `StartingItem::From` for the latter.

If you wanted to give players a pair of boots every time they're revived, you could do the following.

```cpp
#include <Acolyte/loadout.h>
#include <Acolyte/patches.h>

[[acolyte::patch(Player::Revive, Postfix)]]
static void giveRevivalBoots(Player& player) {
    if (player.isSkeleton || player.hp <= 0) return;

    auto boots = sdk::Item::Create(player.level, player.x, player.y, ITEMTYPE_BOOTS);
    if (!boots) return;
    sdk::Item::AddAttribute(*boots, ATTRIBUTE_DEX, 1.f); // +1 Dexterity
    sdk::Item::Give(player, boots, ItemPlacement::Equipped);
}
```

Or, if all you wanted were the boots and the extra Dexterity, you could replace everything after the first `return` with the following.

```cpp
StartingItem boots = {.type = ITEMTYPE_BOOTS, .placement = ItemPlacement::Equipped};
boots.attributes.push_back({ATTRIBUTE_DEX, 1.f});
sdk::Item::Give(player, boots);
```

If the player picks up the boots but another mod prevents them from equipping them, `Give` will return `false`. They'll still have the boots in their inventory.

`Player::Revive` is called on the server. If you're giving a player an item from a button on their screen, check out [ToServer](https://github.com/NotestQ/Acolyte/wiki/Multiplayer#toserver).

### SetAbsoluteCurse

Absolutely curses an existing item. If you're creating a `StartingItem`, you can also set [absoluteCursed](#cursed-permanentcursed-artifact-absolutecursed) directly.

### HasAbsoluteCurse

Returns whether the item has an absolute curse. Checking `item.permanentCursed` alone would also include Vagante's permanent curses.

```cpp
#include <Acolyte/item.h>

static bool curseBoots(Item& boots) {
    sdk::Item::SetAbsoluteCurse(boots);
    return sdk::Item::HasAbsoluteCurse(boots); // Another mod could've prevented the curse
}
```

## Player

### OnStartingLoadout

Fired for every new character after the background's [OnStartingLoadout](#onstartingloadout). E.g. if I wanted every character to start with at least 12 arrows, including characters who didn't pick Courier, I'd do the following.

```cpp
sdk::Player::OnStartingLoadout.connect([](Player&, StartingLoadout& loadout) {
    int missing = 12;
    for (auto& item : loadout.items) {
        if (item.type == ITEMTYPE_ARROW) missing -= item.count;
    }

    // Courier already gave the player 12 arrows, don't give them another 12
    if (missing > 0) loadout.items.push_back({.type = ITEMTYPE_ARROW, .count = missing});
});
```

### Teach

`sdk::Player::Teach(player, skill)` teaches a skill during a run. If the player already knows it, `Teach` updates that skill. It returns the player's `Skill*`, or `nullptr` for an invalid entry.

If you want the player to start with Heal, add it to `loadout.skills`. If you want them to learn Heal when they're revived, use `Teach`.

```cpp
#include <Acolyte/loadout.h>
#include <Acolyte/patches.h>

[[acolyte::patch(Player::Revive, Postfix)]]
static void teachHeal(Player& player) {
    if (player.isSkeleton || player.hp <= 0) return;
    // If I already know Heal this sets my remaining charges back to 2 as well
    sdk::Player::Teach(player, {.type = HEAL, .charges = 2, .selected = true});
}
```

Vagante restores Heal and its remaining charges if the player reconnects. We haven't checked whether a guest who already has the skill menu open sees Heal appear immediately.

## Registry lookups

These functions are available in `sdk::PlayerClass`, `sdk::Background`, and `sdk::Affinity`.

### GetByName

Gets a registered class, background or affinity by its display name. Returns an empty optional if it hasn't been registered.

```cpp
auto runner = sdk::PlayerClass::GetByName("Trail Runner");
if (runner) (*runner)->SetStats({.DEX = 7});
```

### GetByIndex

Gets a registered entry by the ID Vagante uses. Returns an empty optional for a vanilla or unregistered ID.

```cpp
static bool isTrailRunner(Player& player) {
    auto playerClass = sdk::PlayerClass::GetByIndex(player.playerClass);
    return playerClass && (*playerClass)->name == "Trail Runner";
}
```

### GetByModdedIndex

Gets an entry by its position among the registered entries. If Trail Runner is the first custom class to be registered, its `moddedindex` will be 0. Calling `GetByIndex(0)` would be looking for a custom class with Knight's ID.

```cpp
auto firstClass = sdk::PlayerClass::GetByModdedIndex(0);
auto firstBackground = sdk::Background::GetByModdedIndex(0);
auto firstAffinity = sdk::Affinity::GetByModdedIndex(0);
```

Returns an empty optional if the index is out of bounds.

### GetRegisteredNames

Gets the names in registration order. The first name, if there is one, belongs to the entry returned by `GetByModdedIndex(0)`.

```cpp
auto names = sdk::PlayerClass::GetRegisteredNames();
for (auto& name : names) {
    auto playerClass = sdk::PlayerClass::GetByName(name);
    if (playerClass) (*playerClass)->SetStats({.LUK = 5});
}
```

### IsModdedClass, IsModdedBackground, IsModdedAffinity

Checks if the ID is in the range used for modded classes, backgrounds or affinities. E.g. `sdk::PlayerClass::IsModdedClass(player.playerClass)`. If you need to know whether a class was actually registered with that ID, use `GetByIndex`.
