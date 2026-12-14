# Acolyte SDK 0.4

A Vagante mod consists of a `manifest.toml` and one or more Win32 DLLs in `Acolyte/mods/<folder>/`.

[Building your first mod](#building-your-first-mod) / [Patching gameplay](#patching-gameplay) / [Adding content](#adding-content) / [Attaching data to a game object](#attaching-data-to-a-game-object) / [Draw a player HUD](#draw-a-player-hud) / [Add settings](#add-settings) / [Host settings](#host-settings) / [Saves and multiplayer](#saves-and-multiplayer)

## Building your first mod

In this example mod, FireCap, we'll cap fire damage at 3 HP per hit after Vagante applies the player's defenses.

### 1. Build Acolyte

Open the **x86 Native Tools Command Prompt for VS 2022**. You'll need Git, CMake, Ninja and Python 3.8 or newer. The examples use `C:\mods` for your source files. If you already have Acolyte, run `git pull` in its folder and continue with the two CMake commands.

```bat
mkdir C:\mods
cd /d C:\mods
git clone https://github.com/NotestQ/Acolyte.git
cd Acolyte
cmake --preset x86-release
cmake --build out/build/x86-release
```

In `out\release` you'll find `include\` and `lib\version.lib` for building your mods, and `bin\version.dll` for running them in Vagante.

### 2. Write FireCap

Create `C:\mods\FireCap` and add a `mod.cpp` to it. Windows calls `DllMain` with `DLL_PROCESS_ATTACH` when Acolyte loads your DLL.

```cpp
#include <Acolyte/patches.h>
#include <windows.h>

static void capFire(sdk::ApplyDamagePrefix& hit) {
    if (hit.type == DAMAGE_FIRE && hit.amount > 3) hit.amount = 3;
}

static void init() {
    sdk::Player::ApplyDamage.Prefix(capFire, sdk::Priority::Low);
}

BOOL WINAPI DllMain(HMODULE, DWORD reason, LPVOID) {
    if (reason == DLL_PROCESS_ATTACH) {
        init();
        // Or, if this is all you're doing in init, you can register the patch here directly
        // sdk::Player::ApplyDamage.Prefix(capFire, sdk::Priority::Low);
    }
    return TRUE;
}
```

`init` is a function we defined ourselves. This is usually where you'll register your patches, classes, settings, etc.

We use [ApplyDamage](https://github.com/NotestQ/Acolyte/wiki/Patches#playerapplydamage) since at this point Vagante has already calculated the damage but hasn't deducted it from the player's HP. E.g. if a hit would do 8 damage and the player's defenses reduce it to 2, we want the player to take 2. If it was reduced to 5, we want them to take 3.

### 3. Build FireCap

Save this as `CMakeLists.txt` beside `mod.cpp`.

```cmake
cmake_minimum_required(VERSION 3.20)
project(FireCap LANGUAGES CXX)

set(ACOLYTE_SDK "" CACHE PATH "Path to Acolyte/out/release")
add_library(FireCap SHARED mod.cpp)
target_compile_features(FireCap PRIVATE cxx_std_23)
target_include_directories(FireCap PRIVATE "${ACOLYTE_SDK}/include")
target_link_libraries(FireCap PRIVATE "${ACOLYTE_SDK}/lib/version.lib")

# Enable Acolyte attributes for patches, extra data and network calls
include("${ACOLYTE_SDK}/include/Acolyte/patching.cmake")
acolyte_enable_patches(FireCap)
```

`acolyte_enable_patches` generates the registration code for [attributes](https://github.com/NotestQ/Acolyte/wiki/Patches#patch-attributes) when you compile your mod. You can omit the last two lines if you aren't using attributes. We'll be using them in the following examples.

Build from the same x86 prompt. If you cloned Acolyte elsewhere, change `ACOLYTE_SDK` to point to its `out/release` folder.

```bat
cd /d C:\mods\FireCap
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DACOLYTE_SDK="C:/mods/Acolyte/out/release"
cmake --build build
```

Even if you're debugging your mod, compile it as 32-bit Release with `/MD` and C++23 or later. Debug changes the size of some types, e.g. `std::vector`, so what your mod thinks is the next variable in a struct might still be part of the vector.

If CMake's compiler check fails with `C1902`, add `-DCMAKE_TRY_COMPILE_CONFIGURATION=Release` to the configure command. This makes CMake check the compiler with the same Release settings.

### 4. Install FireCap

Copy Acolyte's `out\release\bin\version.dll` beside `vagante.exe`. Launch Vagante once to create the `Acolyte` folder, then close the game.

Create `Acolyte\mods\FireCap` in the game folder. Copy `C:\mods\FireCap\build\FireCap.dll` there and save this as `manifest.toml` beside the DLL.

```toml
name = "FireCap"
version = "1.0.0"
description = "Caps fire damage to players at three HP per hit."
```

Your game folder should look like this.

```text
vagante/
├── vagante.exe
├── version.dll
└── Acolyte/
    └── mods/
        └── FireCap/
            ├── FireCap.dll
            └── manifest.toml
```

Start Vagante and check that FireCap says **Loaded** on the **Mods** tab in settings. After you change `mod.cpp`, close the game, run `cmake --build build` in `C:\mods\FireCap` and replace the installed `FireCap.dll`.

### The manifest

`name` is the name other mods will use to refer to yours. E.g. if my mod depends on FireCap, this is what **my mod's** `manifest.toml` would look like.

```toml
name = "FireCapSettings"
version = "1.0.0"
description = "Adds a setting for FireCap."
dependencies = ["FireCap"]
# incompatible = ["AnotherMod"]
# preview = "art/preview.png"
```

`dependencies` and `incompatible` use the other mod's `name`. Acolyte loads FireCap first. If FireCap fails to load, FireCapSettings won't load either.

If your mod has more than one DLL, they're loaded in alphabetical order, e.g. `!FireCap.dll` loads before `AFireCap.dll`.

You can add a 512×512 `preview.png` beside your manifest. Only specify `preview` if you want to change the filename or where Acolyte looks for it.

## Patching gameplay

If you prefer using attributes, you can replace the entirety of FireCap's `mod.cpp` with the following.

```cpp
#include <Acolyte/patches.h>

[[acolyte::patch(Player::ApplyDamage, Prefix, Low)]]
static void capFire(DamageType type, int& amount) {
    // Low so mods with normal priority can change the damage before we cap it
    if (type == DAMAGE_FIRE && amount > 3) amount = 3;
}
```

`amount` here is the same as `hit.amount` in the previous example. If you only wanted to read it, `int amount` would've sufficed.

If you wanted to know how much HP the player actually lost, you'd use a `Postfix`. You can also group the two in a struct.

```cpp
#include <Acolyte/patches.h>
#include <Acolyte/logger.h>

static Logger myLogger("FireCap");

struct [[acolyte::patch(Player::ApplyDamage)]] FireDamage {
    [[acolyte::priority(Low)]]
    static void Prefix(DamageType type, int& amount) {
        if (type == DAMAGE_FIRE && amount > 3) amount = 3;
    }

    static void Postfix(DamageType type, float hpLost) {
        if (type == DAMAGE_FIRE)
            myLogger.Log("Lost " + std::to_string(hpLost) + " HP to fire");
    }
};
```

For the available parameters, priorities and how to prevent an action, check out [Patches](https://github.com/NotestQ/Acolyte/wiki/Patches).

## Adding content

For this example we're making a separate mod called **TrailKit**. Its **Trail Runner** class starts with a bow, boots and two charges of Heal. Choosing **Courier** adds twelve arrows. Spending a point in **Footwork** unlocks **Tumble**, which gives the player Vagante's dodge roll.

To build TrailKit, follow the [FireCap setup](#building-your-first-mod) using `TrailKit` for the CMake target and manifest name.

Create these files under `Acolyte/mods/TrailKit/`, the folder that contains TrailKit's `manifest.toml`.

| File | Artwork |
| --- | --- |
| `affinities/footwork/icon.png` | The little 14×14 icon next to the affinity tree. |
| `backgrounds/courier/icon.png` | The 24×24 background icon shown in character selection. |
| `classes/runner/icon.png` | Optional 64×64 class icon drawn behind the class name. |
| `classes/runner/text.png` | The 64×64 frame showing the class name. |
| `classes/runner/1/stand.png` | The standing sprite for palette 1 out of 4. |

Use the same sprite filenames in `classes/runner/1/`, `2/`, `3/`, and `4/`. If you need a starting point, the Knight sprites in `data.vra` under `classes/knight/1/` give you the filenames, dimensions, and frame layout.

<details>
<summary>Character sprite filenames for each palette</summary>

| Sprites | Filenames |
| --- | --- |
| Portrait | `portrait_small.png` |
| Standing and moving | `stand.png`, `lookup.png`, `duck.png`, `walk.png`, `walk_2.png`, `jump.png`, `fall.png`, `dash.png`, `roll.png`, `push.png` |
| Walls and ladders | `climb.png`, `crawl_ledge.png`, `hang.png`, `sliding_ladders.png`, `wall_jump.png`, `wall_slide.png` |
| Swimming | `deep_swimming.png`, `poor_swimming.png`, `swim_transition.png`, `swim_transition2.png` |
| Combat and casting | `aim.png`, `aim_arm.png`, `aim_walk.png`, `cast_charged.png`, `cast_released.png`, `casting.png`, `defend.png`, `pogo.png`, `stab.png`, `swing.png`, `swing_two_handed_arms.png`, `swing_two_handed_base.png`, `throw_arm.png`, `throw_charge.png`, `throw_launch.png` |
| Carrying something | `holding_deep_swimming.png`, `holding_duck.png`, `holding_entering.png`, `holding_exiting.png`, `holding_fall.png`, `holding_jump.png`, `holding_lookup.png`, `holding_poor_swimming.png`, `holding_stand.png`, `holding_swim_transition.png`, `holding_swim_transition2.png`, `holding_throw_launch.png`, `holding_walk.png`, `holding_walk_2.png` |
| Bonfire, doors, damage and death | `bonfire_sit.png`, `entering.png`, `exiting.png`, `hurt_ground.png`, `dead.png` |

</details>

Keep `DllMain` and `init()` from [FireCap](#2-write-firecap). Replace `capFire` with the functions below. In `init()`, replace the call to `Prefix` with a call to `registerTrailContent()`.

```cpp
#include <Acolyte/affinity.h>
#include <Acolyte/background.h>
#include <Acolyte/playerclass.h>

static void giveCourierArrows(Player&, StartingLoadout& loadout) {
    loadout.items.push_back({.type = ITEMTYPE_ARROW, .count = 12});
}

static void registerTrailContent() {
    // "runner" is the folder under classes/, "Trail Runner" is the name on the death screen and in saves
    auto runner = sdk::PlayerClass::Register("runner", "Trail Runner");
    if (!runner) return; // Check that classes/runner/ exists beside the DLL
    auto trail = *runner; // Register returns an optional containing the class pointer
    trail->SetStats({.DEX = 6, .SPD = 5});

    // Every new Trail Runner gets this loadout, independent of the background the player picks
    StartingItem bow = {.type = ITEMTYPE_BOW, .placement = ItemPlacement::StartingWeapon};
    StartingItem boots = {.type = ITEMTYPE_BOOTS, .placement = ItemPlacement::Equipped};
    StartingSkill heal = {.type = HEAL, .charges = 2}; // Sets both charges and baseMaxCharges
    StartingLoadout kit;
    kit.items = {bow, boots};
    kit.skills = {heal};
    trail->SetLoadout(kit);

    // "courier" is the folder under backgrounds/, "Courier" is the name in the menu
    auto courierEntry = sdk::Background::Register("courier", "Courier");
    if (courierEntry) {
        auto courier = *courierEntry;
        courier->description = "Start with twelve extra arrows.";

        // This is an anonymous function, one we're defining inside connect
        // By the time you open the menu registerTrailContent has already returned, hence [trail] to keep a copy of the pointer
        courier->OnCheckAvailability.connect([trail](int selectedClassIndex, bool& shown, bool&) {
            if (selectedClassIndex != trail->index) shown = false;
        });

        // giveCourierArrows is only called for players who picked Courier
        courier->OnStartingLoadout.connect(giveCourierArrows);
    }

    // "footwork" is the folder under affinities/, "Footwork" is the tree name, 1 is the number of levels
    auto footworkEntry = sdk::Affinity::Register("footwork", "Footwork", 1);
    if (footworkEntry) {
        auto footwork = *footworkEntry;
        auto& tumble = footwork->skills[0]; // skills[0] is the unlock for level 1
        tumble.name = "Tumble";
        tumble.description = "Unlock the dodge roll.";
        // Vagante shares the Footwork level. Each game sets canRoll when it learns or restores Tumble
        tumble.OnApply.connect([](Player& player) { player.attributes.canRoll = true; });

        // Footwork is Trail Runner's only class tree
        auto footworkType = static_cast<AffinityType>(footwork->index);
        sdk::Affinity::SetClassAffinities(trail->index, {footworkType});
    }

    // These three stat trees appear alongside Footwork. Pass {} to keep only Footwork
    sdk::Affinity::SetClassStatTrees(trail->index, {DEX_STAT, VIT_STAT, LUK_STAT});
}
```

### Signals

`connect` takes a function to be called whenever the signal is fired. E.g. `giveCourierArrows` will only be called if the player picked Courier and is starting a new character.

If you wanted to pass a named function to `OnCheckAvailability` as well, define it above `registerTrailContent`. You don't have to keep `trail` in a global variable.

```cpp
static void checkCourier(int classIndex, bool& shown, bool& unlocked) {
    auto runner = sdk::PlayerClass::GetByName("Trail Runner");
    if (!runner || classIndex != (*runner)->index) shown = false;
}

// In registerTrailContent, replace the anonymous function with
// courier->OnCheckAvailability.connect(checkCourier);
```

If you need to stop receiving a signal, keep the connection returned by `connect`.

```cpp
#include <Acolyte/resources.h>

static sigslot::connection initConnection;

static void onResourcesLoaded() {
    initConnection.disconnect(); // I only want to do this the first time the resources are loaded
    // Load your own textures here
}

// In init()
// initConnection = sdk::Resources::OnResourceInitialized.connect(onResourcesLoaded);
```

For the class, background and affinity functions, including [absolute curses](https://github.com/NotestQ/Acolyte/wiki/Playable-content#setabsolutecurse) and [starting equipment](https://github.com/NotestQ/Acolyte/wiki/Playable-content#startingloadout), check out [Playable content](https://github.com/NotestQ/Acolyte/wiki/Playable-content).

### Adding a frame to a sprite

`Register` already loads the artwork in the [TrailKit example](#adding-content). If you want to append a frame to a spritesheet yourself, use `sdk::Resources::AppendTextureImage`.

Suppose we have a second 24×24 icon for Courier in `backgrounds/courier/locked.png`. This is how you'd add it to the same spritesheet as the other backgrounds. Put these functions above `onResourcesLoaded` and call `loadLockedIcon()` from it.

```cpp
#include <Acolyte/background.h>
#include <Acolyte/resources.h>

static int lockedFrame = -1;

static void loadLockedIcon() {
    auto courier = sdk::Background::GetByName("Courier");
    if (!courier) return;

    std::string sheet = "gui/character_menu/background_icons.png";
    auto path = (*courier)->mod_path / "locked.png";
    if (!sdk::Resources::InitTextureData(sheet, 24)) return;

    // Another mod might've added a frame before us
    if (sdk::Resources::AppendTextureImage(sheet, path.string(), 24))
        lockedFrame = int(TextureDataMap.at(sheet).images.size()) - 1;
}

static void useLockedIcon(Sprite& sprite) {
    if (lockedFrame == -1) return;
    sdk::Resources::RefreshSpriteTexture(sprite, lockedFrame); // The sprite might still have the old texture
    sprite.frame = lockedFrame;
}
```

`useLockedIcon` takes a sprite using `background_icons.png`. Call it when drawing your own icon. Appending the frame alone won't change which icon the character menu uses.

## Attaching data to a game object

Suppose you wanted to give a player a stamina bar. For this example we'll have two hypothetical mods, **StaminaExample**, which handles the player's stamina, and **Stamina HUD**, which draws it.

Use the [same setup as FireCap](#building-your-first-mod) for both mods, including `acolyte_enable_patches`. Put the following in `Stamina.h` and include it in both.

```cpp
#pragma once

namespace stamina_example {
    struct [[acolyte::extra("StaminaExample.Stamina", Save)]] Stamina { // Save keeps the remaining stamina with the character
        int current = 100;
    };
}
```

Each player you call `Attach` on gets their own `Stamina`. If I call `Attach` again on a player with 16 stamina, I get the same 16 back. The next player still starts with 100.

### Give a new character stamina

Call `registerStamina()` from StaminaExample's `init()`. `OnStartingLoadout` runs once for each new character.

```cpp
#include "Stamina.h"
#include <Acolyte/extradata.h>
#include <Acolyte/loadout.h>

static void registerStamina() {
    sdk::Player::OnStartingLoadout.connect([](Player& player, StartingLoadout&) {
        sdk::ExtraData::Attach<stamina_example::Stamina>(&player);
    });
}
```

### Spend stamina on a hit

In StaminaExample we'll use the same patch as FireCap, this time to deduct 1 stamina whenever the player loses HP from a hit.

```cpp
#include "Stamina.h"
#include <Acolyte/net.h>
#include <Acolyte/patches.h>

[[acolyte::patch(Player::ApplyDamage, Postfix)]]
static void spendStaminaOnHit(Player& player, float hpLost) {
    if (hpLost <= 0) return;
    // If the player just reconnected, wait for their remaining stamina before spending any
    sdk::ExtraData::Attach<stamina_example::Stamina>(&player, [](auto stamina) {
        if (stamina->current <= 0) return;
        --stamina->current;
        sdk::Net::SyncToServer(stamina); // Call on either side, even on the server
    });
}
```

[Player::ApplyDamage](https://github.com/NotestQ/Acolyte/wiki/Patches#playerapplydamage) runs in the hurt player's game. If they had 16 stamina, `SyncToServer` sends 15 to the server, which in turn syncs it to the other players.

If you're unsure whether your function is called on the client or the server you can still use `SyncToServer`. If you're already on the server it'll sync to the clients directly.

If your function is called on **both**, you'd be deducting stamina twice. Check out [counting a player's death once](https://github.com/NotestQ/Acolyte/wiki/Multiplayer#counting-a-death-once).

## Draw a player HUD

We'll use `StaminaHud` as the name in the manifest and `Stamina HUD` as the name of our settings tab.

```toml
name = "StaminaHud"
version = "1.0.0"
dependencies = ["StaminaExample"]
```

Call `registerMeter()` from Stamina HUD's `init()`. Since StaminaExample already attached the stamina, we can use `Find` to get it.

```cpp
#include "Stamina.h"
#include <Acolyte/extradata.h>
#include <Acolyte/ui.h>

static bool showMeter = true;

static void registerMeter() {
    sdk::UI::OnDrawPlayerHud.connect([](sdk::UI::PlayerHud& hud) {
        if (!showMeter) return;
        auto data = sdk::ExtraData::Find<stamina_example::Stamina>(&hud.player);
        if (!data) return; // Try again on the next draw if the server hasn't sent the value yet
        sf::Vector2<float> size{hud.health.width, 10};
        auto bounds = hud.Place(hud.health, sdk::UI::Side::Below, size);
        if (!bounds) bounds = hud.Place(hud.health, sdk::UI::Side::Above, size);
        if (bounds) hud.DrawMeter(*bounds, data->current / 100.f, {80, 170, 110, 255});
    });
}
```

### Place

Reserves space relative to `hud.health`, `hud.portrait`, `hud.equipment` or a rectangle you provide. `hud.equipment` is empty on the game over screen.

If another mod already reserved space for a bar below my HP, `Place` tries below that bar. If there isn't enough space it'll return an empty optional, hence why we try above as well. You can also use `Side::Left` and `Side::Right`. The last parameter is the gap between the two, which defaults to 1 pixel.

### DrawMeter

Draws the bar using the player's HP frame, including any changes made by a resource pack. The value goes from 0 to 1, hence `current / 100.f`. The bar needs to be wider than 4 and taller than 6 pixels.

If you wanted to draw your own bar, you could replace the `if (bounds)` line in the example above with the following.

```cpp
if (!bounds) return;
auto bar = *bounds;
sf::Vector2<float> pos = {bar.left, bar.top};
sdk::UI::DrawRectangle(hud.target, pos, {bar.width, bar.height}, {20, 25, 20, 255}, hud.view);

float width = bar.width * data->current / 100.f;
if (width > 0)
    sdk::UI::DrawRectangle(hud.target, pos, {width, bar.height}, {80, 170, 110, 255}, hud.view);
```

If you'd rather use a texture, check out [DrawTexture](https://github.com/NotestQ/Acolyte/blob/main/include/Acolyte/ui.h).

## Add settings

To let players hide the meter, add this to the same file as `registerMeter`. The checkbox controls `showMeter` from the drawing example. Call both `registerMeter()` and `registerDisplaySettings()` from Stamina HUD's `init()`.

```cpp
#include <Acolyte/settings.h>
#include <Acolyte/ui.h>
#include <fstream>

static GuiCheckbox* showMeterBox;

static void registerDisplaySettings() {
    std::ifstream config("Acolyte/config/StaminaHud.txt");
    if (config) config >> showMeter;

    auto tab = sdk::Settings::Register("Stamina HUD");
    if (!tab) return;
    tab->OnCreate.connect([](GuiWindow* panel) { // First time this tab opens
        showMeterBox = sdk::UI::CreateCheckbox(32, 90, "Show stamina", showMeter);
        sdk::UI::AddElement(panel, showMeterBox); // The panel now owns the checkbox
    });
    tab->OnOpen.connect([] {
        showMeterBox->checked = showMeter; // Discard any unapplied changes from the last time we opened settings
    });
    tab->OnApply.connect([] { // Restart also applies the settings
        showMeter = showMeterBox->checked;
        std::ofstream("Acolyte/config/StaminaHud.txt") << showMeter;
    });
}
```

### Register

Creates a settings tab for your mod. If you already registered a tab with that name, `Register` returns the same tab.

### OnCreate

Fired when the player opens your tab for the first time. Add your elements to `panel` here. The available space goes from x 20 to 620 and y 74 to 292.

### OnOpen

Fired the first time the player visits your tab each time they open settings.

If I uncheck Show stamina, switch tabs and come back, I want it to stay unchecked. If I press Discard and reopen settings, I want it checked again. Hence why we set `checked` in `OnOpen`.

### OnApply

Fired for each tab the player visited when they press Apply or Restart. Save your settings here.

### GetByName

Gets a tab by its name. If you want another mod's tab, pass its manifest name as the first parameter.

```cpp
auto tab = sdk::Settings::GetByName("Stamina HUD"); // From Stamina HUD
// Or, from another mod, assuming its manifest name is "StaminaHud"
auto otherTab = sdk::Settings::GetByName("StaminaHud", "Stamina HUD");
```

### IsOpen

`sdk::Settings::IsOpen()` returns `true` while the mod settings menu is open.

## Host settings

Suppose you wanted the host to be able to change the amount of arrows Courier starts with. In [TrailKit](#adding-content), replace `giveCourierArrows` with the following. Keep `courier->OnStartingLoadout.connect(giveCourierArrows)` and call `registerArrowSetting()` before `registerTrailContent()` in `init()`.

Change `courier->description` to `"Start with extra arrows."`, otherwise it'll still say twelve when the host has it set to 24.

```cpp
#include <Acolyte/settings.h>
#include <Acolyte/ui.h>
#include <fstream>

static sdk::Settings::HostSetting* arrows;
static GuiCheckbox* doubleArrowsBox;
static bool doubleArrows = false;

static void giveCourierArrows(Player&, StartingLoadout& loadout) {
    int count = arrows && arrows->Get() == "24" ? 24 : 12;
    loadout.items.push_back({.type = ITEMTYPE_ARROW, .count = count});
}

static void registerArrowSetting() {
    std::ifstream config("Acolyte/config/TrailKit.txt");
    if (config) config >> doubleArrows;

    arrows = sdk::Settings::RegisterHostSetting("TrailKit.courierArrows", doubleArrows ? "24" : "12");
    if (!arrows) return;

    auto tab = sdk::Settings::Register("TrailKit");
    if (!tab) return;
    tab->OnCreate.connect([](GuiWindow* panel) {
        doubleArrowsBox = sdk::UI::CreateCheckbox(32, 90, "Give Couriers 24 extra arrows", doubleArrows);
        sdk::UI::AddElement(panel, doubleArrowsBox);
    });
    tab->OnOpen.connect([] {
        // If I'm in someone else's lobby Get would give me their setting
        doubleArrowsBox->checked = doubleArrows;
    });
    tab->OnApply.connect([] {
        doubleArrows = doubleArrowsBox->checked;
        arrows->Set(doubleArrows ? "24" : "12");
        std::ofstream("Acolyte/config/TrailKit.txt") << doubleArrows;
    });
}
```

### RegisterHostSetting

Registers a setting with the initial value provided. The name needs to be unique among your mod's settings and other mods' settings, hence `"TrailKit.courierArrows"`. An empty or duplicate name returns `nullptr`.

### Get

Gets the host's value when you're in a lobby and your own when you're playing alone. This is usually the value you'll want to use in your mod.

### Set

Sets your own value. If you're hosting, the change will propagate to the other players.

E.g. if the host has it set to 12 and I call `arrows->Set("24")`, `arrows->Get()` will still return `"12"`. When I leave the lobby it'll return `"24"`. In either case, the change only affects new characters since that's when we give them the arrows.

### OnChange

Fired whenever the value returned by `Get` changes, including when you join or leave a lobby. If you wanted to log the change, add this to `registerArrowSetting` after checking `arrows`.

```cpp
// Include <Acolyte/logger.h>
static Logger trailLogger("TrailKit");
arrows->OnChange.connect([](std::string value) {
    trailLogger.Log("Couriers will start with " + value + " arrows");
});
```

## Saves and multiplayer

### Loading a save

Saves identify custom classes, backgrounds and affinities by the mod's manifest name and the content's registered display name. Keep both names stable so players can reorder mods. If a definition is missing, the game names it and its mod.

For a pre-0.4 modded save, load it with the original mods in their original order and save once with 0.4 before reordering.

### Joining a lobby

Players need the same mod names, versions and load order. Bump your manifest version when you change something the other players need too.

**If a mod fails to load**, fix or disable it and restart the game. The Mods tab shows the failed DLL. Earlier DLLs in that folder can still be running. Even a single DLL can register some patches before a later registration fails.

### Resource packs

Put `.vra` files in `Acolyte/packs/` and choose **Rescan** on the resource packs tab. If two packs change the same file, the one higher in the list wins. Acolyte ignores files identical to `data.vra`, so a pack that only changes bows can sit above a pack that changes character sprites without replacing those sprites.

Players can use differently named packs if the resulting room, attack and other gameplay data match. Textures, palettes, fonts, shaders and sounds can stay local in vanilla-compatible lobbies.

### Updating an existing mod

Rebuild mods that access corrected fields such as `Player::inventory` against the 0.4 headers. Field offsets are compiled into the mod DLL.
