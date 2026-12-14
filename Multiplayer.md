# Multiplayer

[Where a patch runs](#where-a-patch-runs) / [IsHost](#ishost) / [Extra data](#sharing-extra-data) / [SyncToServer](#synctoserver) / [Keeping RNG consistent](#keeping-rng-consistent) / [Players](#players) / [ToServer](#toserver) / [ToClient](#toclient) / [ToAllClients](#toallclients)

## Where a patch runs

If a player sits at a bonfire, the server already tells everyone who sat down. Suppose I wanted to count how many times each player sat at a bonfire.

If I only used that amount to change how much they heal, I could keep the [counter on the server](https://github.com/NotestQ/Acolyte/wiki/Patches#bonfirerest). If I wanted to show it on their HUD as well, I'd have to [sync it](#synctoserver).

The last column in [Patch targets](https://github.com/NotestQ/Acolyte/wiki/Patches#patch-targets) tells you where each patch is called.

| What your mod changes | Where to change it | What the other players receive |
| --- | --- | --- |
| A player's movement | Handle the custom input on that player's computer. In `UI::OnStep`, `client->myPlayer` is their character once they've spawned. Include `<Vagante/client.h>` to access it. | Vagante sends the player's position and speed through the server. Other players can see the movement without receiving the custom button press. |
| Damage to a player | The hurt player's `Player::ApplyDamage` prefix can edit `amount`. Its postfix gets the actual `hpLost`. | The server receives the hit report and current HP separately. If another mod needs the HP lost to this hit on the server, send it from the postfix. |
| Healing or status effects | Change the heal amount or the effect in the server callback. | The affected player applies the heal or effect update without running the patch again. |
| Skill cooldown or cast recovery | Change `frames` on the server to control when a player can use the skill or cast again. | The server enforces the delay. We haven't verified what duration a guest's timer displays. |
| A monster's loot | Choose the item in `Monster::DropLoot` on the server. | Players see the item the server placed in the level. |
| A HUD element | Draw it in `UI::OnDrawPlayerHud` on each computer displaying the bar. `hud.player` is the player whose bar you're drawing. | Drawing stays on that screen. Share the value the bar displays if another player needs to see it. |

### IsHost

`sdk::Net::IsHost()` returns `true` if you're hosting or playing single-player.

```cpp
#include <Acolyte/net.h>

static std::string getMenuText() {
    if (sdk::Net::IsHost()) return "Change lobby settings";
    return "View lobby settings";
}
```

### Counting a death once

If I'm hosting, I'm both a client and the server. `IsHost()` will return `true` for both.

E.g. if I die, [Unit::Death](https://github.com/NotestQ/Acolyte/wiki/Patches#unitdeath) can be called for my player on my client and on the server. If I used `IsHost()` here I'd count my death twice. Since I want to count everyone's deaths once, I check which level the unit belongs to.

```cpp
#include <Acolyte/patches.h>
#include <Vagante/stage.h>

static unsigned playerDeaths = 0;

[[acolyte::patch(Unit::Death, Postfix)]]
static void countPlayerDeath(Unit& unit) {
    if (unit.type != TYPE_PLAYER || !unit.level || unit.level->clientSide) return;
    ++playerDeaths;
}
```

## Sharing extra data

For the following examples we'll use [Stamina.h](https://github.com/NotestQ/Acolyte/wiki/SDK#attaching-data-to-a-game-object) from StaminaExample. Include it alongside `<Acolyte/net.h>` and enable [attributes](https://github.com/NotestQ/Acolyte/wiki/Patches#enable-attributes-in-cmake).

### Attach

Attaches an instance of your struct to an `Entity`, e.g. a `Player`, `Monster` or `Item`, or to a player's `Inventory`. If you've already attached one of that type, you get the same one back.

On a client, `Attach` can return an empty handle while you [wait for the server](#waiting-for-an-attachment). In single-player or on the server you get the value immediately.

```cpp
#include "Stamina.h"
#include <Acolyte/net.h>

#include <Acolyte/loadout.h>

using stamina_example::Stamina;

static void giveStamina(Player& player, StartingLoadout&) {
    sdk::ExtraData::Attach<Stamina>(&player);
}

// In init(), in place of registerStamina() from the SDK example
// sdk::Player::OnStartingLoadout.connect(giveStamina);
```

Since `Stamina` was registered with `[[acolyte::extra]]`, the server will also send it to the clients that have that player. You don't have to call `Attach` on every client.

### Find

Gets the data attached to the object, if any. E.g. if another mod wanted to know whether the player has enough stamina to roll, it'd only need the same `Stamina.h`.

```cpp
static bool hasRollStamina(Player& player) {
    auto stamina = sdk::ExtraData::Find<Stamina>(&player);
    return stamina && stamina->current >= 20;
}
```

`Find` will be empty if no one's attached stamina to that player or the server hasn't sent it yet. Calling `Find` again next frame is fine for a HUD. If you need to do something once, check out [waiting for an attachment](#waiting-for-an-attachment).

### GetOwner

Gets the object you attached the data to. Returns an empty `std::shared_ptr` if the object has been destroyed.

```cpp
static bool belongsTo(sdk::ExtraData::Attachment<Stamina, Player> stamina, Player& player) {
    auto owner = stamina.GetOwner();
    return owner && owner.get() == &player;
}
```

### SyncToServer

Syncs the current value to the server, which in turn syncs it to the clients. If you're already on the server it'll sync to the clients directly. You don't need an `IsHost()` check.

```cpp
static void refillStamina(Player& player) {
    sdk::ExtraData::Attach<Stamina>(&player, [](auto stamina) {
        stamina->current = 100;
        sdk::Net::SyncToServer(stamina);
    });
}
```

Call it after changing the variables you want to sync. If you change three variables in the same struct, you only need to call it once. `SyncToServer` returns `false` if the update couldn't be submitted, e.g. if you passed a [local attachment](#local) or kept a handle from a previous connection. Get the attachment again after reconnecting.

### Keeping RNG consistent

Suppose I wanted to give each player between 1 and 6 fire resistance the first time they sit at a bonfire. If I rolled for Alice on my end and you rolled for her on yours, I could get 4 and you could get 2. Even if we used the same seed, I might've already rolled for Bob.

[Bonfire::Rest](https://github.com/NotestQ/Acolyte/wiki/Patches#bonfirerest) only runs on the server, so we'll roll there and sync the result. You can use this example on its own with the [same setup as FireCap](https://github.com/NotestQ/Acolyte/wiki/SDK#building-your-first-mod).

```cpp
#include <Acolyte/net.h>
#include <Acolyte/patches.h>
#include <random>

struct [[acolyte::extra("CampfireLuck.Resistance", Save)]] Resistance {
    int fire = 0; // We can't roll a 0, so we know we haven't rolled yet
};

[[acolyte::patch(Bonfire::Rest, Postfix)]]
static void rollFireResistance(Player& player, bool started) {
    if (!started) return; // Another mod might've prevented the player from sitting down

    auto resistance = sdk::ExtraData::Attach<Resistance>(&player);
    if (resistance->fire != 0) return; // Already rolled for this player

    static std::mt19937 random(std::random_device{}());
    std::uniform_int_distribution<int> roll(1, 6);
    resistance->fire = roll(random);
    sdk::Net::SyncToServer(resistance); // We're on the server, so this sends the result to the clients
}

static int getFireResistance(Player& player) {
    auto resistance = sdk::ExtraData::Find<Resistance>(&player);
    if (!resistance) return 0; // Haven't sat down yet or haven't received the roll
    return resistance->fire;
}

[[acolyte::patch(Player::ApplyDamage, Prefix)]]
static void resistFire(Player& player, DamageType type, int& amount) {
    if (type != DAMAGE_FIRE) return;
    amount -= getFireResistance(player);
    if (amount < 0) amount = 0;
}
```

If the server rolled 4 for Alice, everyone gets 4 for Alice. [Player::ApplyDamage](https://github.com/NotestQ/Acolyte/wiki/Patches#playerapplydamage) runs on her computer. E.g. a hit that would've dealt 7 fire damage deals 3 once she receives the roll. Until then she takes the full 7. If I wanted to show her resistance on my end I'd use `getFireResistance(hud.player)` when [drawing her HUD](https://github.com/NotestQ/Acolyte/wiki/SDK#draw-a-player-hud).

If Alice reconnects she'll still have 4. [Save](#save) keeps it when loading a saved run as well. Starting a new run with the same seed can give her a different amount since we're using our own random number generator. If you wanted to reroll every time she sits down, remove the check for `resistance->fire != 0`.

### Spending stamina on a custom roll

Suppose you've made your own roll and want it to cost 20 stamina and give the player 6 invulnerability frames. `startRollMovement` in this example is your mod's function. It returns `true` if the player actually started rolling.

```cpp
#include "Stamina.h"
#include <Acolyte/net.h>
#include <Vagante/client.h>

bool startRollMovement(Player& player);

static bool tryCustomRoll(Client* client) { // Call when the player presses your roll button
    if (!client || !client->myPlayer) return false;
    auto& player = *client->myPlayer;
    auto stamina = sdk::ExtraData::Find<stamina_example::Stamina>(&player);
    if (!stamina || stamina->current < 20) return false;

    if (!startRollMovement(player)) return false; // Don't spend stamina if I couldn't roll
    if (player.invulFrames < 6) player.invulFrames = 6; // I might already have more than 6

    stamina->current -= 20;
    sdk::Net::SyncToServer(stamina);
    return true;
}
```

If I had 35 stamina, the server receives **15**. Vagante already sends my movement and my client checks `invulFrames` when I'm hurt. The only extra thing we had to send here was my remaining stamina.

If two players can spend charges on the same wand, this poses a problem. If we both read 3, subtract 1 and send 2, the wand will have 2 charges left when it should have 1. In that case I'd have the server subtract the charge for each use. Check out [ToServer](#toserver).

### Waiting for an attachment

If I just reconnected and had 15 stamina when I left, I wouldn't want to start with 100 again, nor would I want to miss a hit while waiting for the server to tell me I had 15.

Pass a function as the last parameter of `Attach`. If the data is already available it'll be called immediately. Otherwise it'll be called once the data arrives.

```cpp
#include "Stamina.h"
#include <Acolyte/net.h>
#include <Acolyte/patches.h>

using stamina_example::Stamina;

// Replace spendStaminaOnHit in StaminaExample with this, otherwise you'll spend 2 stamina
static void spendOne(sdk::ExtraData::Attachment<Stamina, Player> stamina) {
    if (stamina->current <= 0) return;
    stamina->current--;
    sdk::Net::SyncToServer(stamina);
}

[[acolyte::patch(Player::ApplyDamage, Postfix)]]
static void onHit(Player& player, float hpLost) {
    if (hpLost <= 0) return;
    sdk::ExtraData::Attach<Stamina>(&player, spendOne); // 15 becomes 14
}
```

If the player is destroyed or you leave the game before the value arrives, the function won't be called. You can also pass an anonymous function as in [Spend stamina on a hit](https://github.com/NotestQ/Acolyte/wiki/SDK#spend-stamina-on-a-hit).

### Keeping a value for each player

Suppose I wanted to keep track of how many times **each** player hit the same monster. I can pass a player as the second parameter of `Attach` and `Find`.

[Unit::ApplyDamage](https://github.com/NotestQ/Acolyte/wiki/Patches#unitapplydamage) is called on the server for monsters. `instigator` is who hit the monster, e.g. the player that shot the arrow.

```cpp
#include <Acolyte/net.h>
#include <Acolyte/patches.h>

struct [[acolyte::extra("DamageMeter.Hits")]] Hits { int count = 0; };

[[acolyte::patch(Unit::ApplyDamage, Postfix)]]
static void trackHit(Unit& unit, Entity* instigator, float hpLost) {
    if (!unit.isMonster || hpLost <= 0 || !instigator || instigator->type != TYPE_PLAYER) return;
    auto attacker = static_cast<Player*>(instigator);
    auto hits = sdk::ExtraData::Attach<Hits>(&unit, attacker);
    if (!hits) return;
    ++hits->count;
    sdk::Net::SyncToServer(hits);
}
```

If Alice hit a bat twice and Bob hit it once, this is how you'd get either amount.

```cpp
static int getHits(Unit& monster, Player& player) {
    auto hits = sdk::ExtraData::Find<Hits>(&monster, &player);
    if (!hits) return 0;
    return hits->count;
}

// getHits(bat, alice) returns 2
// getHits(bat, bob) returns 1
```

`hits.GetOwner()` returns the bat in both cases. `Find<Hits>(&monster)` would be looking for a separate counter on the bat. It wouldn't give you the sum of the two.

### Local

If you don't want a value to be synced, pass `sdk::ExtraData::Local`. You can do this even if you used `[[acolyte::extra]]` on the struct.

```cpp
static void countLocalHit(Unit& monster, Player& attacker) {
    auto total = sdk::ExtraData::Attach<Hits>(&monster, sdk::ExtraData::Local);
    total->count++;

    // If I also wanted a separate counter per player on my computer
    auto hits = sdk::ExtraData::Attach<Hits>(&monster, &attacker, sdk::ExtraData::Local);
    hits->count++;
}

static int getLocalTotal(Unit& monster) {
    auto hits = sdk::ExtraData::Find<Hits>(&monster, sdk::ExtraData::Local);
    return hits ? hits->count : 0;
}
```

If you called `countLocalHit` from `trackHit`, only the server would have these counters.

If you never intend to sync or save a struct you can omit the attribute altogether.

```cpp
struct InventorySelection {
    int lastSelectedSlot = 0;
};

static void rememberSlot(Inventory& inventory, int slot) {
    auto menu = sdk::ExtraData::Attach<InventorySelection>(&inventory);
    menu->lastSelectedSlot = slot;
}
```

## Saving and copying extra data

### Save

`[[acolyte::extra]]` already keeps the value for players reconnecting to the current game. Add `Save` if you want it to persist after saving and loading the run as well.

If I wanted an item to keep a list of all the names I've given it, I'd do the following.

```cpp
#include <Acolyte/net.h>
#include <string>
#include <vector>

struct [[acolyte::extra("MyMod.ItemNames", Save)]] ItemNames {
    std::vector<std::string> names;
};

static void rememberName(Item& item, std::string name) {
    sdk::ExtraData::Attach<ItemNames>(&item, [name](auto data) {
        data->names.push_back(name);
        sdk::Net::SyncToServer(data);
    });
}
```

This saves the names on the item. You'd still have to draw the name yourself. `Save` works for players, their inventories and items saved in their equipment, inventory slots and containers. Local data can only be saved by the computer that has it.

If another mod needs to read `MyMod.ItemNames`, give it the same header. Don't register a different struct under the same name.

Keep the registered name and variable names the same between versions. If I added an `int` called `timesSold` to `ItemNames` and gave it a default value of 0, items from older saves would start at 0. Variables you removed are ignored.

Declare one variable at a time. You can use numbers, booleans, enums, `std::string`, other structs registered with `[[acolyte::extra]]`, `std::array`, `std::vector`, `std::map` and `std::optional`.

## Custom storage

The attribute handles saving and syncing the examples above. If you want to decide how the data is written, read or copied, use the functions below.

### RegisterShared

Same idea as `[[acolyte::extra]]`, except you supply `write` and `read` yourself. The second parameter is whether or not to save it.

Suppose I wanted to save and sync the name of an item but skip the list of suggestions I used to pick it.

```cpp
#include <Acolyte/net.h>

struct ItemName {
    std::string name;
    std::vector<std::string> suggestions; // Only used while choosing a name
};

static std::string writeName(ItemName& data) {
    return data.name; // This is what gets sent or written to the save
}

static void readName(ItemName& data, std::string_view savedName) {
    data.name = savedName; // Receives whatever writeName returned
}

static void copyName(ItemName& original, ItemName& copy) {
    copy.name = original.name;
}

static void changeName(Item& item, std::string name) {
    sdk::ExtraData::Attach<ItemName>(&item, [name](auto data) {
        data->name = name;
        data->suggestions.clear();
        sdk::Net::SyncToServer(data); // writeName only returns the name
    });
}

static void registerNames() { // Call from init
    sdk::ExtraData::RegisterShared<ItemName>("MyMod.ItemName", true, {
        .copy = copyName,
        .write = writeName,
        .read = readName
    });
}
```

Use `Attach`, `Find` and `SyncToServer` as usual.

### Register

If only the server changes the name, you can have Acolyte check for changes on the server and sync them to the clients. Replace `registerNames` and `changeName` above with the following.

```cpp
static void registerNames() {
    sdk::ExtraData::Register<ItemName>("MyMod.ItemName", {
        .save = true,
        .replicate = true,
        .copy = copyName,
        .write = writeName,
        .read = readName
    });
}

static void setName(Item& item, std::string name) { // Called on the server
    auto data = sdk::ExtraData::Attach<ItemName>(&item);
    data->name = name; // No SyncToServer here, replicate handles it
}
```

`save` and `replicate` default to `false`. Both require `write` and `read`.

### Copy

`Save` alone won't copy data from one item to another. When Vagante copies an item, Acolyte calls the `copy` function you registered. If you didn't provide one, the new item won't inherit that data.

If you're making a new item yourself you can also call `Copy` directly. This only copies the specified type.

```cpp
static bool keepName(Item& original, Item& replacement) {
    return sdk::ExtraData::Copy<ItemName>(&original, &replacement);
}
```

## Calling a function on another computer

If you wanted to call a function on another player's computer you'd use a remote procedure call (RPC). Add `[[acolyte::rpc]]` to a function returning `void` and [enable attributes in CMake](https://github.com/NotestQ/Acolyte/wiki/Patches#enable-attributes-in-cmake). Everyone needs the same mod and version.

Give each RPC in a file a distinct name. E.g. `wand::update` and `staff::update` in `mod.cpp` both register as `mod.cpp/update`. Use `updateWand` and `updateStaff` or put them in separate files. If you're defining it in a header, use `inline`.

### Players

Gets a `std::vector<sdk::Net::Peer>` with the players in the game.

`slot` is the player's slot, `name` their name and `steamId` their Steam ID if available. `id` is the ID Acolyte uses to send them an RPC. As soon as `id` isn't 0 you can send them a call, even if `player` is still null because they haven't spawned yet.

```cpp
#include <Acolyte/logger.h>
#include <Acolyte/net.h>

static Logger wandLog("HealingWand");

static void listPlayers() {
    for (auto& peer : sdk::Net::Players()) {
        wandLog.Log(std::to_string(peer.slot) + " - " + peer.name);
        if (!peer.player) continue;
        auto wand = peer.player->inventory.currRangeItem;
        if (wand && wand->itemType == ITEMTYPE_WAND) wandLog.Log(peer.name + " has a wand in their ranged slot");
    }
}
```

### RpcInfo

Acolyte provides this parameter when your function is called. `info.sender` is the `Peer` of the player that sent the call. You don't need to pass it yourself.

### ToServer

Calls a function on the server. Even if you're the host you can still use `ToServer`.

For this example mod, HealingWand, we'll give each wand three healing charges, separate from its usual charges. Call `useWand` when the player presses your button. The server will check if the player still has that wand equipped and whether it has any charges left.

```cpp
#include <Acolyte/net.h>
#include <Acolyte/unit.h>
#include <Vagante/client.h>

struct [[acolyte::extra("HealingWand.Charges", Save)]] Wand {
    int charges = 3;
};

[[acolyte::rpc]]
static void fireWand(Item& wand, const sdk::Net::RpcInfo& info) {
    auto player = info.sender.player;
    // I could've dropped or switched wands by the time the server receives this
    if (!player || wand.itemType != ITEMTYPE_WAND) return;
    auto& inventory = player->inventory;
    if (inventory.currRangeItem.get() != &wand && inventory.currMeleeItem.get() != &wand) return;

    auto state = sdk::ExtraData::Attach<Wand>(&wand); // Attach it to the wand so the charges stay with it when dropped
    if (!state || state->charges <= 0) return;
    state->charges--; // This will spend a charge even if I'm at full HP
    sdk::Net::SyncToServer(state);
    sdk::Unit::Heal(*player, 5, &wand);
}

static void useWand(Client* client) {
    if (!client || !client->myPlayer) return;
    auto& inventory = client->myPlayer->inventory;
    auto wand = inventory.currRangeItem;
    if (!wand || wand->itemType != ITEMTYPE_WAND) wand = inventory.currMeleeItem;

    if (wand && wand->itemType == ITEMTYPE_WAND)
        sdk::Net::ToServer(fireWand, *wand); // Acolyte supplies the other parameter, info
}
```

E.g. if I use my wand once, drop it and you pick it up, you'll have 2 charges left. Had I attached `Wand` to the player, I could've picked up a brand new wand and still only had 2 charges.

You can pass a reference or pointer to an `Entity`, `Unit`, `Player`, `Monster` or `Item` that exists in both games. Acolyte gets the corresponding object on the other end. Passing a null game object pointer returns `false`. For other parameters you can use the [same types as extra data](#save).

### ToClient

Calls a function on the specified player's computer. To tell just the player who used the wand how many charges are left, put this above `fireWand`. `wandLog` is the logger from [Players](#players).

```cpp
[[acolyte::rpc]]
static void reportCharges(int charges) {
    wandLog.Log("Wand charges left: " + std::to_string(charges));
}

// In fireWand, after healing the player
// sdk::Net::ToClient(info.sender, reportCharges, state->charges);
```

Or, if you only have their slot, you can get the player from `Players`.

```cpp
static bool tellPlayer(unsigned slot, int charges) {
    for (auto& peer : sdk::Net::Players()) {
        if (peer.slot == slot && peer.id)
            return sdk::Net::ToClient(peer, reportCharges, charges);
    }
    return false;
}
```

### ToAllClients

Calls the function on everyone's computer, including the host's. Guests can use `ToClient` and `ToAllClients` as well.

```cpp
static bool tellParty(int charges) {
    return sdk::Net::ToAllClients(reportCharges, charges);
}
```

All three functions return `true` if Acolyte queued the call or ran it locally. `ToServer` can return `true` even if the wand has no charges left, since `fireWand` is what checks the charges. If the player leaves or the object is destroyed before the call arrives, the function might never be called.

[Networking header](https://github.com/NotestQ/Acolyte/blob/main/include/Acolyte/net.h)
