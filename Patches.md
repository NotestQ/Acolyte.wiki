# Gameplay patch reference

[Setup](#enable-attributes-in-cmake) / [Patch attributes](#patch-attributes) / [Register from init](#register-a-patch-from-init) / [Reading an entry](#reading-an-entry) / [Cancellation](#cancellation) / [Patch targets](#patch-targets)

## Enable attributes in CMake

Add `acolyte_enable_patches` to the same `CMakeLists.txt` you added your DLL to. E.g. for [FireCap](https://github.com/NotestQ/Acolyte/wiki/SDK#3-build-firecap) I'd do the following.

```cmake
add_library(FireCap SHARED mod.cpp)
include("${ACOLYTE_SDK}/include/Acolyte/patching.cmake")
acolyte_enable_patches(FireCap)
```

When you compile your mod, `generate.py` adds the code Acolyte uses to register the attributes. Players don't need Python installed.

If you're [registering your patches in init](#register-a-patch-from-init) and aren't using any attributes you can skip this step.

## Patch attributes

Similar to [Harmony](https://harmony.pardeike.net/v2/articles/patching.html#patch-class), Acolyte lets you patch functions through attributes.

`Prefix` is called before the action you're patching and `Postfix` afterwards. E.g. [Player::Hurt](#playerhurt) is called before Vagante checks the player's defenses. [Player::ApplyDamage](#playerapplydamage) is called when Vagante deducts the HP. If the player blocked all the damage, `Hurt` will have been called but `ApplyDamage` won't be.

### Patch a function

All the patches use `<Acolyte/patches.h>`. The examples that use extra data or log something also use `<Acolyte/extradata.h>` and `<Acolyte/logger.h>` respectively.

```cpp
#include <Acolyte/patches.h>
#include <Acolyte/extradata.h>
#include <Acolyte/logger.h>

static Logger patchLog("PatchExamples");
```

```cpp
[[acolyte::patch(Player::ApplyDamage, Prefix)]] // Runs before Vagante deducts HP
static void halveFireDamage(DamageType type, int& amount) {
    if (type == DAMAGE_FIRE) amount /= 2;
}
```

You can specify just the parameters you're going to use, in whichever order you want. The names and types are listed under [Player::ApplyDamage](#playerapplydamage).

If I wanted to halve **all** damage I'd only need `amount`.

```cpp
[[acolyte::patch(Player::ApplyDamage, Prefix)]]
static void halveDamage(int& amount) {
    amount /= 2;
}
```

### Group patches in a struct

If you're patching the same target twice you can also use a struct. The functions in the struct need to be `static`.

```cpp
struct [[acolyte::patch(Player::ApplyDamage)]] FireDamage {
    inline static int fireHits = 0;
    inline static float hpLostToFire = 0;

    static void Prefix(DamageType type) {
        if (type == DAMAGE_FIRE) fireHits++;
    }

    static void Postfix(DamageType type, float hpLost) {
        // Another mod could've changed amount after our prefix
        if (type == DAMAGE_FIRE) hpLostToFire += hpLost;
    }
};
```

You can also put a tagged function in a header. If several files in the same DLL include it, Acolyte registers the patch once.

### Priority and changing a value

Patches run in order from `High` to `Normal` to `Low`. The default is `Normal`. Mods with the same priority run in load order.

For this example, keep `halveFireDamage` from above and add the following patch.

```cpp
// Or use [[acolyte::patch(Player::ApplyDamage, Prefix, Low)]]
[[acolyte::patch(Player::ApplyDamage, Prefix)]]
[[acolyte::priority(Low)]]
static void limitFireDamage(DamageType type, int& amount) {
    if (type == DAMAGE_FIRE && amount > 3) amount = 3;
}
```

If I took 10 fire damage, `halveFireDamage` would reduce it to 5 and `limitFireDamage` would cap it at 3. Had I capped it first, I'd have taken 1 since `amount` is an integer.

### Register a patch from init

Or you can do it the same way you'd connect a signal. Pass a function that takes the corresponding `Context` by reference.

```cpp
#include <Acolyte/patches.h>

static void halveFireHit(sdk::ApplyDamagePrefix& hit) {
    if (hit.type == DAMAGE_FIRE) hit.amount /= 2;
}

static void init() { // Call once when the DLL loads
    sdk::Player::ApplyDamage.Prefix(halveFireHit);

    // Or pass an anonymous function directly
    // sdk::Player::ApplyDamage.Prefix([](sdk::ApplyDamagePrefix& hit) {
    //     if (hit.type == DAMAGE_FIRE) hit.amount /= 2;
    // });
}
```

To set the priority here, pass it as the second argument, e.g. `sdk::Player::ApplyDamage.Prefix(halveFireHit, sdk::Priority::High)`. The [first mod example](https://github.com/NotestQ/Acolyte/wiki/SDK#2-write-firecap) shows where to call `init()`.

## Reading an entry

### Context

The struct you receive when registering the patch in `init`. E.g. if you're registering a `Player::ApplyDamage` prefix you'll receive a `sdk::ApplyDamagePrefix&` and you can change the damage with `hit.amount` as in the example above.

### Named parameters

The variables you can use when patching through attributes. E.g. in [Player::UseSkill](#playeruseskill) you can take `SkillType type` if you only need to know what skill is being used, or `SkillType& type` if you want to change it.

```cpp
[[acolyte::patch(Player::UseSkill, Prefix)]]
static void strongerFireballs(SkillType type, float& strength) {
    if (type == FIREBALL) strength *= 2;
}
```

The [Player::ApplyDamage](#playerapplydamage) postfix lists `float hpLost`, so you can't take `float& hpLost`. Vagante already deducted the HP. If you wanted to change the damage, you'd change `amount` in the prefix.

Don't keep a pointer to an item for later. The player might've dropped or used it by the next frame.

### Cancellation

Patch functions return `void`. If the prefix takes an `sdk::PatchDecision&`, you can prevent the action with `Deny`.

If I didn't want the player to drop artifacts, I'd patch [Inventory::Drop](#inventorydrop).

```cpp
[[acolyte::patch(Inventory::Drop, Prefix)]]
static void keepArtifacts(Item& item, sdk::PatchDecision& decision) {
    if (item.artifact) decision.Deny();
}
```

The remaining prefixes will still be called. If the drop is denied, `succeeded` will be `false` in the postfix and the player will keep the item.

### Permission checks

Suppose one mod prevents the player from equipping crossbows and another wants to make an exception for artifacts.

```cpp
[[acolyte::patch(Inventory::Equip, Prefix)]]
static void blockCrossbows(Item& item, sdk::PatchDecision& decision) {
    if (item.itemType == ITEMTYPE_CROSS_BOW) decision.Deny();
}

[[acolyte::patch(Inventory::Equip, Prefix)]]
static void allowArtifactCrossbows(Item& item, sdk::PatchDecision& decision) {
    if (item.itemType == ITEMTYPE_CROSS_BOW && item.artifact) decision.ForceAllow();
}
```

`ForceAllow` takes precedence over `Deny` regardless of load order. Had I used `Allow` here I still wouldn't be able to equip an artifact crossbow.

#### Allow

Allows the action provided no other mod denies it. If you want to let the player replace a cursed ring you can check what Vagante would've done first.

```cpp
[[acolyte::patch(Inventory::Equip, Prefix)]]
static void replaceCursedRings(sdk::EquipSlot slot, std::optional<bool> vanillaAllowed, sdk::PatchDecision& decision) {
    if (slot != sdk::EquipSlot::RingOne && slot != sdk::EquipSlot::RingTwo) return;
    if (vanillaAllowed == false) decision.Allow();
}
```

#### Deny

Prevents the action unless another mod calls `ForceAllow`. Check out [Cancellation](#cancellation) above.

#### ForceAllow

Overrides `Deny`. Allowing a cast won't give the player the charges they need to actually cast it.

#### ForceDeny

Prevents the action even if another mod called `ForceAllow`. This is how Acolyte prevents a player from dropping an [absolutely cursed item](https://github.com/NotestQ/Acolyte/wiki/Playable-content#setabsolutecurse).

```cpp
#include <Acolyte/item.h>

[[acolyte::patch(Inventory::Drop, Prefix)]]
static void keepItem(Item& item, sdk::PatchDecision& decision) {
    if (sdk::Item::HasAbsoluteCurse(item)) decision.ForceDeny();
}
```

#### Result

Gets the decision so far. Defaults to `sdk::Vote::Default`, in which case Vagante's check is used. `vanillaAllowed`, when available, is the result of that check before any patches.

```cpp
[[acolyte::patch(Inventory::Equip, Prefix, Low)]]
static void checkEquip(sdk::PatchDecision& decision) {
    // Another Low priority patch could still override this
    if (decision.Result() == sdk::Vote::Deny)
        patchLog.Log("A mod denied the equip");
}
```

## Patch targets

| Game object or system | Patch targets | Where the patch runs online |
| --- | --- | --- |
| Player | [StartCast](#playerstartcast) / [UseSkill](#playeruseskill) / [SkillCooldown](#playerskillcooldown) / [CastRecovery](#playercastrecovery) / [Heal](#playerheal) / [Attack](#playerattack) / [Jump](#playerjump) / [StartRoll](#playerstartroll) / [ChangeForm](#playerchangeform) / [Revive](#playerrevive) / [UseItem](#playeruseitem) / [UseKey](#playerusekey) | Server |
| Player | [Hurt](#playerhurt) / [ApplyDamage](#playerapplydamage) | Hurt player's game |
| Player | [RecalculateStats](#playerrecalculatestats) | Server when it changes stats, then the player's game when it receives the update |
| Player | [Spend](#playerspend) | Wherever Vagante charges the cost. Keep the same rule on the server and clients. |
| Unit | [Hurt](#unithurt) / [ApplyDamage](#unitapplydamage) | Hurt player's game for a player hit, server for a monster hit |
| Unit | [ApplyStatusEffect](#unitapplystatuseffect) / [RemoveStatusEffect](#unitremovestatuseffect) | Server |
| Unit | [Death](#unitdeath) | Server for monsters. A player's death can run on both the server and that player's computer |
| Inventory | [PickUp](#inventorypickup) | Server |
| Inventory | [Equip](#inventoryequip) / [Stack](#inventorystack) | Server for remote requests. A local swap or merge can also run on the client |
| Inventory | [Drop](#inventorydrop) | Server for drop requests. Dropping one item from a stack can also run on the client |
| Item | [SetCursed](#itemsetcursed) | Client or server, wherever Vagante tries to curse or uncurse the item |
| SpellEntity | [FirstStep](#spellentityfirststep) / [Step](#spellentitystep) | Server |
| Weapon | [StartAttack](#weaponstartattack) / [ReleaseAttack](#weaponreleaseattack) / [ResolveAttack](#weaponresolveattack) / [ProjectileSource](#weaponprojectilesource) | Server |
| Monster | [ApplyScaling](#monsterapplyscaling) | Server and clients when they set up the monster |
| Monster | [DropLoot](#monsterdroploot) / [SelectTarget](#monsterselecttarget) | Server |
| Bonfire | [Offer](#bonfireoffer) / [Rest](#bonfirerest) / [Cook](#bonfirecook) | Server |
| Shop | [Price](#shopprice) | Buyer's game for the preview, server for the final price |
| Shop | [Buy](#shopbuy) | Server |
| Loot | [Roll](#lootroll) | Server for monster drops, caller's game for a local roll |
| Affinity | [Roll](#affinityroll) | Game of the player selecting Random |
| Run | [End](#runend) / [NextLevel](#runnextlevel) | Server |
| Spawn | [Budget](#spawnbudget) / [Enemy](#spawnenemy) | Server |
| Lobby | [Admit](#lobbyadmit) | Host |
| Projectile | [Spawn](#projectilespawn) / [Impact](#projectileimpact) | Server |

## Player

### Player::StartCast

Called when a player attempts to cast, before the windup begins. If you want to change the strength of the skill when it is used, check out [Player::UseSkill](#playeruseskill).

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::CastPrefix` | `Player& player`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::CastFinished` | `Player& player`, `bool cancelled` |

**Postfix**

`cancelled` tells you if a prefix stopped the cast. If it's false, Vagante still gets to check whether the player can cast.

**Example**

Prevent casting while the player is in water.

```cpp
[[acolyte::patch(Player::StartCast, Prefix)]]
static void castOutsideWater(Player& player, sdk::PatchDecision& decision) {
    if (player.inWater) decision.Deny();
}
```

If you wanted to count how many attempts were cancelled, you'd use the postfix. Another mod could've cancelled the cast as well.

```cpp
struct CancelledCasts {
    int amount = 0;
};

[[acolyte::patch(Player::StartCast, Postfix)]]
static void countCancelledCasts(Player& player, bool cancelled) {
    if (!cancelled) return;
    auto casts = sdk::ExtraData::Attach<CancelledCasts>(&player);
    casts->amount++;
}
```

### Player::UseSkill

Called when a player attempts to use an equipped skill, including casts through a rod.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::UseSkillPrefix` | `Player& player`, `Skill& skill`, `SkillType& type`, `float& strength`, `bool& rod`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::UseSkillPostfix` | `Player& player`, `SkillType type`, `float strength`, `bool cancelled`, `bool rod` |

**Prefix**

Changing `type` replaces the cast effect. The equipped skill still supplies its stats, charges, and cooldown. If Vagante has no cast effect for the requested ID, Acolyte keeps the original type. Setting `rod` to true allows a cast with no charges left. Replacing the selected skill in the player's skill list cancels the attempt.

**Postfix**

`cancelled` tells you whether Acolyte stopped the attempt. Vagante can still reject the cast for lack of charges or an active cooldown. If you want to change how many charges a cast spends, check out [Player::Spend](#playerspend).

If you want to change the delay after a cast, check out [Player::SkillCooldown](#playerskillcooldown) for the equipped skill's cooldown or [Player::CastRecovery](#playercastrecovery) for the delay before the player can cast any skill.

**Example**

Cast Ice Bolt when using Fireball.

```cpp
[[acolyte::patch(Player::UseSkill, Prefix)]]
static void freezeFireballs(SkillType& type) {
    if (type == FIREBALL) type = ICE_BOLT;
}
```

Or, if you only wanted to change Fireballs cast through a rod, you could do the following.

```cpp
[[acolyte::patch(Player::UseSkill, Prefix)]]
static void changeRodSpell(bool rod, SkillType& type, float& strength) {
    if (!rod || type != FIREBALL) return;
    type = ICE_BOLT;
    strength *= 2; // This only affects this cast
}
```

### Player::SkillCooldown

Called when Vagante starts the equipped skill's cooldown. If you used [freezeFireballs](#playeruseskill), `type` would be `ICE_BOLT` but `equippedType` would still be `FIREBALL`.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::SkillCooldown` | `Player& player`, `SkillType type`, `SkillType equippedType`, `int& frames` |
| Postfix | `sdk::SkillCooldownSet` | `Player& player`, `SkillType type`, `SkillType equippedType`, `int frames` |

**Prefix**

Set `frames` to zero or less to clear the cooldown for this use.

**Postfix**

Runs when `useSkill` returns. Removing the skill in the cooldown prefix skips both the cooldown and its postfix.

**Example**

Halve Fireball's cooldown.

```cpp
[[acolyte::patch(Player::SkillCooldown, Prefix)]]
static void quickerFireball(SkillType equippedType, int& frames) {
    if (equippedType == FIREBALL) frames /= 2;
}
```

To get the cooldown after the other mods have changed it, use the postfix.

```cpp
[[acolyte::patch(Player::SkillCooldown, Postfix)]]
static void logFireballCooldown(SkillType equippedType, int frames) {
    if (equippedType == FIREBALL)
        patchLog.Log("I can use Fireball again in " + std::to_string(frames) + " frames");
}
```

### Player::CastRecovery

Called when Vagante sets how long the player has to wait before casting again. E.g. I might want to cast Ice Bolt immediately after casting Heal, but still have to wait before casting Heal again. Some cast attempts can start this timer even if the skill itself doesn't go on cooldown.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::CastRecovery` | `Player& player`, `SkillType type`, `SkillType equippedType`, `unsigned& frames` |
| Postfix | `sdk::CastRecoverySet` | `Player& player`, `SkillType type`, `SkillType equippedType`, `unsigned frames` |

**Prefix**

`frames` sets both the recovery duration and the time remaining.

**Postfix**

Runs before the `Player::UseSkill` postfix. Denying the cast in the `UseSkill` prefix skips both timers.

**Example**

Remove the casting recovery after Heal.

```cpp
[[acolyte::patch(Player::CastRecovery, Prefix)]]
static void skipHealRecovery(SkillType type, unsigned& frames) {
    if (type == HEAL) frames = 0;
}
```

### Player::RecalculateStats

Called whenever Vagante recalculates a player's stats. E.g. if I drink a Vitality Up potion in someone else's lobby, the following happens.

1. The server gives me 1 Vitality, recalculates my maximum HP and calls the postfix.
2. When I receive the updated stats, my game recalculates my maximum HP and calls the postfix as well.

If I wanted my maximum HP to be at least 30, I'd want the postfix to be called both times. If I wanted to count how many potions I drank, I'd use [Player::UseItem](#playeruseitem). Equipping a pair of boots can also recalculate my stats.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::StatsUpdate` | `Player& player` |
| Postfix | `sdk::StatsUpdate` | `Player& player` |

**Example**

Give players at least 30 maximum HP.

```cpp
[[acolyte::patch(Player::RecalculateStats, Postfix)]]
static void minimumHealthPool(Player& player) {
    if (player.maxHp < 30.f) player.maxHp = 30.f;
}
```

### Player::Hurt

Called in the hurt player's game before Vagante checks their defenses. `source` is the immediate cause, such as a projectile, and `instigator` is the entity credited with the hit. Either can be null.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::HurtPrefix` | `Player& player`, `DamageType& type`, `bool& critical`, `std::shared_ptr<Entity>& source`, `std::shared_ptr<Entity>& instigator`, `int& amount`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::HurtPostfix` | `Player& player`, `DamageType type`, `bool critical`, `Entity* source`, `Entity* instigator`, `sdk::HitOutcome outcome`, `float hpLost` |

**Postfix**

`outcome` is `NoEffect`, `Hurt`, `Blocked`, `Dodged`, or `Cancelled`. `hpLost` covers the whole hit and is zero on cancellation.

**Example**

Ignore poison damage.

```cpp
[[acolyte::patch(Player::Hurt, Prefix)]]
static void ignorePoisonDamage(DamageType type, sdk::PatchDecision& decision) {
    if (type == DAMAGE_POISON) decision.Deny();
}
```

If you wanted to count blocked hits, you'd have to do it here since a fully blocked hit never reaches `ApplyDamage`.

```cpp
struct BlockedHits {
    int amount = 0;
};

[[acolyte::patch(Player::Hurt, Postfix)]]
static void countBlocks(Player& player, sdk::HitOutcome outcome) {
    if (outcome != sdk::HitOutcome::Blocked) return;
    auto hits = sdk::ExtraData::Attach<BlockedHits>(&player);
    hits->amount++;
}
```

### Player::ApplyDamage

Called in the hurt player's game when Vagante deducts HP. A fully blocked hit skips this target. As with [Player::Hurt](#playerhurt), `source` and `instigator` can each be null.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::ApplyDamagePrefix` | `Player& player`, `DamageType type`, `bool critical`, `Entity* source`, `Entity* instigator`, `int originalAmount`, `int& amount` |
| Postfix | `sdk::ApplyDamagePostfix` | `Player& player`, `DamageType type`, `bool critical`, `Entity* source`, `Entity* instigator`, `int originalAmount`, `int amount`, `float hpLost` |

**Prefix**

`originalAmount` is the damage before either apply-damage target runs. `amount` includes edits from [Unit::ApplyDamage](#unitapplydamage) and earlier player prefixes.

**Postfix**

`hpLost` tells you how much HP Vagante took off the player here. The player postfix runs before the unit postfix.

**Example**

Cap fire damage at 3.

```cpp
[[acolyte::patch(Player::ApplyDamage, Prefix)]]
static void capFireDamage(DamageType type, int& amount) {
    if (type == DAMAGE_FIRE && amount > 3) amount = 3;
}
```

E.g. if Vagante calculated 8 damage, our mod capped it at 3 and another mod reduced it to 1, `originalAmount` would be 8 and `amount` would be 1.

```cpp
[[acolyte::patch(Player::ApplyDamage, Postfix)]]
static void logFireDamage(DamageType type, int originalAmount, int amount, float hpLost) {
    if (type != DAMAGE_FIRE) return;
    patchLog.Log("Fire damage went from " + std::to_string(originalAmount) + " to " + std::to_string(amount));
    patchLog.Log("Lost " + std::to_string(hpLost) + " HP");
}
```

### Player::Heal

Called when Vagante processes a request to heal a player. `source` can point to an item, a spell, or a bonfire. It can also be null.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::HealPrefix` | `Player& player`, `int& amount`, `Entity* source`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::HealPostfix` | `Player& player`, `int amount`, `float hpGained`, `bool cancelled`, `Entity* source` |

**Postfix**

`hpGained` is how much HP the player got back. Returns 0 at full HP or if the heal was cancelled.

**Example**

Double healing from bonfires.

```cpp
[[acolyte::patch(Player::Heal, Prefix)]]
static void doubleBonfireHealing(Entity* source, int& amount) {
    if (source && source->type == TYPE_BONFIRE) amount *= 2;
}
```

If I'm missing 2 HP and double the bonfire's healing from 5 to 10, `hpGained` will still be 2.

```cpp
struct BonfireHealing {
    float amount = 0;
};

[[acolyte::patch(Player::Heal, Postfix)]]
static void countBonfireHealing(Player& player, Entity* source, float hpGained) {
    if (!source || source->type != TYPE_BONFIRE || hpGained <= 0) return;
    auto healing = sdk::ExtraData::Attach<BonfireHealing>(&player);
    healing->amount += hpGained;
}
```

### Player::Attack

Called when a player attempts a weapon attack. If you want to know whether the swing hit anything or how much damage it dealt, check out [Weapon::ResolveAttack](#weaponresolveattack).

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::ActionPrefix` | `Player& player`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::ActionResult` | `Player& player`, `bool started` |

**Postfix**

`started` becomes true when Vagante reaches the swing or throw step.

**Example**

Prevent attacks while rolling.

```cpp
[[acolyte::patch(Player::Attack, Prefix)]]
static void preventAttacksDuringRoll(Player& player, sdk::PatchDecision& decision) {
    if (player.rolling) decision.Deny();
}
```

### Player::Jump

Called when the server processes a jump. A guest's game sends its own movement, so the guest can still move upward even if your prefix denies the jump.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::ActionPrefix` | `Player& player`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::ActionResult` | `Player& player`, `bool started` |

**Postfix**

`started` becomes true when Vagante records the jump.

**Example**

Count successful jumps.

```cpp
struct JumpCount { unsigned jumps = 0; };

[[acolyte::patch(Player::Jump, Postfix)]]
static void countJumps(Player& player, bool started) {
    if (started) ++sdk::ExtraData::Attach<JumpCount>(&player)->jumps;
}
```

### Player::StartRoll

Called when the server decides whether the player enters the rolling state. Denying a guest's roll here can still leave them moving on their own screen. [Player::Jump](#playerjump)

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::ActionPrefix` | `Player& player`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::ActionResult` | `Player& player`, `bool started` |

**Postfix**

`started` is true if the attempt was allowed and the player is rolling when Vagante returns.

**Example**

Deny the rolling state underwater.

```cpp
[[acolyte::patch(Player::StartRoll, Prefix)]]
static void preventUnderwaterRoll(Player& player, sdk::PatchDecision& decision) {
    if (player.inWater) decision.Deny();
}
```

### Player::ChangeForm

Called when the game attempts to switch a player between `Living`, `Skeleton`, and `Wraith`. Asking for the player's current form skips these callbacks.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::FormChange` | `Player& player`, `sdk::PlayerForm from`, `sdk::PlayerForm to` |
| Postfix | `sdk::FormChange` | `Player& player`, `sdk::PlayerForm from`, `sdk::PlayerForm to` |

**Postfix**

`to` is the form the player ended up in. In the prefix, it's the requested form.

**Example**

Log when a player becomes a skeleton.

```cpp
[[acolyte::patch(Player::ChangeForm, Postfix)]]
static void recordSkeletonForm(sdk::PlayerForm from, sdk::PlayerForm to) {
    if (from != to && to == sdk::PlayerForm::Skeleton)
        patchLog.Log("Player became a skeleton.");
}
```

### Player::Revive

Called when Vagante revives a player. Switching wraith forms also calls `revive(false)` internally and skips this target.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::RevivePrefix` | `Player& player`, `bool& effects` |
| Postfix | `sdk::Revival` | `Player& player`, `bool effects` |

**Example**

Log a revived player's HP.

```cpp
[[acolyte::patch(Player::Revive, Postfix)]]
static void recordRevival(Player& player) {
    if (!player.isSkeleton && player.hp > 0)
        patchLog.Log("Player revived with " + std::to_string(player.hp) + " HP.");
}
```

Or, if you wanted to disable the effects when reviving a player, you'd change `effects` in the prefix.

```cpp
[[acolyte::patch(Player::Revive, Prefix)]]
static void disableReviveEffects(bool& effects) {
    effects = false;
}
```

### Player::Spend

Called when Vagante spends a charge, key, piece of ammunition or inventory item. Keep the same cost rule on the host and guests so they agree on how many are left.

- For `sdk::SpendReason::Cast`, read `skill`. `item` is null.
- For `Key`, `Ammo` and `UseItem`, read `item`. `skill` is null. If the player uses one item on another, `item` is the one whose stack pays the cost.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::SpendCost` | `Player& player`, `Item* item`, `Skill* skill`, `sdk::SpendReason reason`, `int& amount` |
| Postfix | `sdk::Spent` | `Player& player`, `Item* item`, `Skill* skill`, `sdk::SpendReason reason`, `int amount` |

**Prefix**

`amount` starts at one. Set it to zero to keep the resource while allowing the action. The result is clamped to the available count or charges, and at most one for a boss key.

**Postfix**

`amount` is the quantity actually spent after those limits.

**Example**

Shoot without consuming arrows.

```cpp
[[acolyte::patch(Player::Spend, Prefix)]]
static void keepArrows(sdk::SpendReason reason, Item* item, int& amount) {
    if (reason == sdk::SpendReason::Ammo && item && item->itemType == ITEMTYPE_ARROW)
        amount = 0;
}
```

If you wanted to do the same for Heal, you'd check `skill` instead.

```cpp
[[acolyte::patch(Player::Spend, Prefix)]]
static void freeHeal(sdk::SpendReason reason, Skill* skill, int& amount) {
    if (reason == sdk::SpendReason::Cast && skill && skill->skillType == HEAL)
        amount = 0; // Still needs a charge to start the cast
}
```

### Player::UseItem

Called when a player attempts to use a held item. If the player applies it to another inventory item, `target` points to that item. Otherwise it can be null.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::ItemUsePrefix` | `Player& player`, `Item& item`, `std::shared_ptr<Item>& target`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::ItemUsed` | `Player& player`, `Item& item`, `Item* target`, `bool used` |

**Prefix**

`target` can be another live item held by the same player, or null for untargeted use. Vagante still checks whether the item can be used that way.

**Postfix**

`used` is false if Vagante rejected the use or a prefix stopped it. If you want to know how much of the stack was consumed, check out [Player::Spend](#playerspend).

**Example**

Prevent using an item on a cursed item.

```cpp
[[acolyte::patch(Player::UseItem, Prefix)]]
static void protectCursedTargets(std::shared_ptr<Item>& target, sdk::PatchDecision& decision) {
    if (target && target->cursed) decision.Deny();
}
```

If I wanted to count the Vitality Up potions I drank, as in [RecalculateStats](#playerrecalculatestats), I'd do the following.

```cpp
struct VitalityPotions {
    int amount = 0;
};

[[acolyte::patch(Player::UseItem, Postfix)]]
static void countVitalityPotions(Player& player, Item& item, bool used) {
    if (!used || item.itemType != ITEMTYPE_POTION_VITALITY_UP) return;
    auto potions = sdk::ExtraData::Attach<VitalityPotions>(&player);
    potions->amount++;
}
```

### Player::UseKey

Called when a player attempts to open a valid target with a boss key. If you want the player to keep the key after using it, check out [Player::Spend](#playerspend).

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::KeyUsePrefix` | `Player& player`, `Entity& target`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::KeyUsed` | `Player& player`, `Entity& target`, `bool opened` |

**Postfix**

`opened` becomes true when the interaction finishes.

**Example**

Log when a boss key opens its target.

```cpp
[[acolyte::patch(Player::UseKey, Postfix)]]
static void recordKeyUse(bool opened) {
    if (opened) patchLog.Log("Opened a boss-key target.");
}
```

## Unit

### Unit::Hurt

Called in the hurt player's game for a hit on a player, or on the server for a hit on a monster. A monster with its own hurt routine must call the shared one to reach this target. `source` is the immediate cause and `instigator` is the entity responsible. Either can be null.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::UnitHurtPrefix` | `Unit& unit`, `DamageType& type`, `bool& critical`, `std::shared_ptr<Entity>& source`, `std::shared_ptr<Entity>& instigator`, `int& amount`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::UnitHurtPostfix` | `Unit& unit`, `DamageType type`, `bool critical`, `Entity* source`, `Entity* instigator`, `sdk::HitOutcome outcome`, `float hpLost` |

**Postfix**

`outcome` is `NoEffect`, `Hurt`, `Blocked`, `Dodged`, or `Cancelled`. `hpLost` is the HP decrease across the routine, or zero on cancellation.

**Example**

Protect bats from fire damage.

```cpp
[[acolyte::patch(Unit::Hurt, Prefix)]]
static void protectBatsFromFire(Unit& unit, DamageType type, sdk::PatchDecision& decision) {
    if (unit.type == TYPE_BAT && type == DAMAGE_FIRE) decision.Deny();
}
```

### Unit::ApplyDamage

Called when Vagante deducts HP from a player or monster. `source` and `instigator` can each be null.

For a player hit, the order is `Unit::ApplyDamage` prefix → [Player::ApplyDamage](#playerapplydamage) prefix → HP loss → player postfix → unit postfix. Applying a bonus in both prefixes counts it twice.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::UnitApplyDamagePrefix` | `Unit& unit`, `DamageType type`, `bool critical`, `Entity* source`, `Entity* instigator`, `int originalAmount`, `int& amount` |
| Postfix | `sdk::UnitApplyDamagePostfix` | `Unit& unit`, `DamageType type`, `bool critical`, `Entity* source`, `Entity* instigator`, `int originalAmount`, `int amount`, `float hpLost` |

**Prefix**

`originalAmount` is the damage before either target runs. For player hits, edits to `amount` carry through to the player prefix.

**Postfix**

`amount` includes edits from both targets. `hpLost` is the actual HP decrease at this deduction.

**Example**

Reduce critical hits over 1 damage by one point.

```cpp
[[acolyte::patch(Unit::ApplyDamage, Prefix)]]
static void reduceCriticalDamage(bool critical, int& amount) {
    if (critical && amount > 1) --amount;
}
```

### Unit::ApplyStatusEffect

Called when Vagante tries to apply a status effect to a unit, including when it refreshes an existing effect.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::ApplyStatusPrefix` | `Unit& unit`, `StatusEffectType& type`, `int& duration`, `float& strength`, `std::shared_ptr<Entity>& instigator`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::StatusChanged` | `Unit& unit`, `StatusEffectType type`, `sdk::StatusResult result` |

**Prefix**

Changing `type` uses the replacement effect's stacking rules and sprite. `duration` uses game timer units. `instigator` identifies the entity responsible.

**Postfix**

`result` is `Added`, `Refreshed`, `Ignored`, or `Cancelled`. Immunity or an existing effect with more time left can produce `Ignored`.

**Example**

Shorten poison duration.

```cpp
[[acolyte::patch(Unit::ApplyStatusEffect, Prefix)]]
static void shortenPoison(StatusEffectType type, int& duration) {
    if (type == STATUS_POISON && duration > 1) duration /= 2;
}
```

Refreshing the poison doesn't count as getting poisoned again, hence the check for `Added`.

```cpp
struct TimesPoisoned {
    int amount = 0;
};

[[acolyte::patch(Unit::ApplyStatusEffect, Postfix)]]
static void countPoisonings(Unit& unit, StatusEffectType type, sdk::StatusResult result) {
    if (unit.type != TYPE_PLAYER || type != STATUS_POISON || result != sdk::StatusResult::Added) return;
    sdk::ExtraData::Attach<TimesPoisoned>(&unit)->amount++;
}
```

### Unit::RemoveStatusEffect

Called when Vagante tries to remove a status effect by type, e.g. when a player cures poison. If the poison wears off on its own, this patch won't run.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::RemoveStatusPrefix` | `Unit& unit`, `StatusEffectType& type`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::StatusChanged` | `Unit& unit`, `StatusEffectType type`, `sdk::StatusResult result` |

**Postfix**

`result` is `Removed` if the effect was present, `Ignored` if it was absent, or `Cancelled` if a prefix vetoed the removal.

**Example**

Log when poison is cured.

```cpp
[[acolyte::patch(Unit::RemoveStatusEffect, Postfix)]]
static void recordCure(StatusEffectType type, sdk::StatusResult result) {
    if (type == STATUS_POISON && result == sdk::StatusResult::Removed)
        patchLog.Log("Poison cured.");
}
```

### Unit::Death

Called when a player or monster dies. A player's death can call the patch in both their game and the server. To count each death once, skip the call where `unit.level->clientSide` is true. Removing a living unit from the level skips this target. [Count a death once](https://github.com/NotestQ/Acolyte/wiki/Multiplayer#counting-a-death-once)

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::Death` | `Unit& unit`, `Entity* source`, `Entity* instigator` |
| Postfix | `sdk::Death` | `Unit& unit`, `Entity* source`, `Entity* instigator` |

**Prefix**

`source` is the lethal hit's immediate cause and `instigator` is the credited entity. Either can be null, particularly for a player death observed on the server.

**Postfix**

Runs immediately after the prefix. If you want to prevent a hit from killing a unit, check out [Unit::ApplyDamage](#unitapplydamage).

**Example**

Log kills credited to a player.

```cpp
[[acolyte::patch(Unit::Death, Postfix)]]
static void recordPlayerKill(Unit& unit, Entity* instigator) {
    if (unit.type != TYPE_PLAYER && instigator && instigator->type == TYPE_PLAYER)
        patchLog.Log("Player credited with a kill.");
}
```

## Inventory

The server handles remote inventory requests. Local equip attempts, stack merges and dropping one item from a stack can also run their patches in the game changing the inventory.

### Inventory::Equip

Called when a player attempts to equip an item, including when cycling melee or ranged weapons. `item` is the incoming item and `outgoing` is the previous occupant, or null if the slot was empty. The `sdk::EquipSlot` values are `Head`, `Neck`, `Chest`, `Hands`, `RingOne`, `RingTwo`, `Feet`, `Melee`, and `Ranged`.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::EquipPrefix` | `Inventory& inventory`, `Player& player`, `Item& item`, `Item* outgoing`, `sdk::EquipSlot slot`, `std::optional<bool> vanillaAllowed`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::EquipPostfix` | `Inventory& inventory`, `Player& player`, `Item& item`, `Item* outgoing`, `sdk::EquipSlot slot`, `std::optional<bool> vanillaAllowed`, `bool equipped` |

**Prefix**

`vanillaAllowed` is false if the outgoing item is cursed. `decision.Allow()` permits the swap if the slot is still valid and contains the same outgoing item after the callbacks.

**Postfix**

`equipped` is true if the requested item occupies the slot. Restoring absolute-cursed equipment skips the prefix.

**Example**

Prevent equipping crossbows.

```cpp
[[acolyte::patch(Inventory::Equip, Prefix)]]
static void denyCrossbows(Item& item, sdk::PatchDecision& decision) {
    if (item.itemType == ITEMTYPE_CROSS_BOW) decision.Deny();
}
```

If you wanted to know whether a player actually replaced an item, check `equipped` and `outgoing` in the postfix.

```cpp
[[acolyte::patch(Inventory::Equip, Postfix)]]
static void checkReplacedItem(Item* outgoing, bool equipped) {
    if (!equipped || !outgoing) return; // The slot could've been empty
    if (outgoing->cursed) patchLog.Log("Replaced a cursed item");
}
```

### Inventory::PickUp

Called when the inventory processes a pickup. Items collected for a player's starting loadout skip these callbacks.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::PickUpPrefix` | `Inventory& inventory`, `Item& item`, `unsigned& quantity`, `bool& quiet`, `bool& effect`, `int& x`, `int& y`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::TransferResult` | `Inventory& inventory`, `Item& item`, `unsigned quantity`, `bool succeeded`, `Item* result` |

**Prefix**

Use a positive `quantity` for a stackable item. Set `x` and `y` to the inventory slot, or set both to `-1` for automatic placement.

**Postfix**

If the player picks up arrows and already has a stack, `result` can point to that stack. `item` is what they picked up. If the pickup failed or a mod cancelled it, `result` is null.

**Example**

Log the arrow count in the receiving stack.

```cpp
[[acolyte::patch(Inventory::PickUp, Postfix)]]
static void reportArrowStock(Item* result) {
    if (result && result->itemType == ITEMTYPE_ARROW)
        patchLog.Log("Arrows in stack after pickup: " + std::to_string(result->count));
}
```

If I picked up 5 arrows and already had 12, `result->count` would be 17 if they stacked. If I wanted to double just the 5 arrows, I'd change `quantity` in the prefix. I'd end up with 22 arrows.

```cpp
[[acolyte::patch(Inventory::PickUp, Prefix)]]
static void doublePickedUpArrows(Item& item, unsigned& quantity) {
    if (item.itemType == ITEMTYPE_ARROW) quantity *= 2;
}
```

### Inventory::Drop

Called when the game attempts to drop an item from an inventory. `quantity` is one for a single unit or the original count for a whole stack.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::TransferPrefix` | `Inventory& inventory`, `Item& item`, `unsigned quantity`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::TransferResult` | `Inventory& inventory`, `Item& item`, `unsigned quantity`, `bool succeeded`, `Item* result` |

**Prefix**

Replacing the item in its inventory slot during a slot-based drop stops the drop.

**Postfix**

`result` points to the dropped item, which can be a split-off copy. It is null if the drop failed.

**Example**

Prevent dropping the boss key.

```cpp
[[acolyte::patch(Inventory::Drop, Prefix)]]
static void keepBossKey(Item& item, sdk::PatchDecision& decision) {
    if (item.itemType == ITEMTYPE_BOSS_KEY) decision.Deny();
}
```

If you drop one arrow from a stack, `item` can still be in your inventory. `result` is the arrow on the ground.

```cpp
[[acolyte::patch(Inventory::Drop, Postfix)]]
static void checkDroppedStack(Item& item, Item* result) {
    if (result && result != &item)
        patchLog.Log("Split off " + std::to_string(result->count) + " from the stack");
}
```

### Inventory::Stack

Called when the inventory considers merging an incoming item with an existing stack. One pickup can try several candidates, so a single incoming item can reach this prefix more than once.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::StackCheck` | `Inventory& inventory`, `Item& incoming`, `Item& stack`, `bool vanillaAllowed`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::StackResult` | `Inventory& inventory`, `Item& incoming`, `Item& stack`, `bool merged` |

**Prefix**

`vanillaAllowed` means the item types match. `decision.Allow()` permits a merge across types. Acolyte skips the incoming item itself, non-stackable candidates, replaced slots, and merges that would overflow the count.

**Postfix**

Runs once for the selected stack after the merge attempt. Rejected candidates skip the postfix.

**Example**

Keep cursed and uncursed items in separate stacks.

```cpp
[[acolyte::patch(Inventory::Stack, Prefix)]]
static void separateCursedStacks(Item& incoming, Item& stack, sdk::PatchDecision& decision) {
    if (incoming.cursed != stack.cursed) decision.Deny();
}
```

## Item

### Item::SetCursed

Called when Vagante tries to curse or uncurse an item. To keep a permanent curse when a player uses a scroll, check `item.permanentCursed` for the curse the item has now. The `cursed` and `permanent` arguments tell you what Vagante wants to change it to.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::CursePrefix` | `Item& item`, `bool& cursed`, `bool& permanent`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::CurseResult` | `Item& item`, `bool cursed`, `bool permanent`, `bool applied` |

**Prefix**

An absolute curse blocks clearing either flag.

**Postfix**

`applied` is true when the call was allowed and both flags match the request, even if they already matched.

**Example**

Keep permanent curses on items.

```cpp
[[acolyte::patch(Item::SetCursed, Prefix)]]
static void keepPermanentCurse(Item& item, bool cursed, bool permanent, sdk::PatchDecision& decision) {
    if (item.permanentCursed && (!cursed || !permanent)) decision.ForceDeny();
}
```

## SpellEntity

### SpellEntity::FirstStep

Called the first time Vagante updates the spell, when its frame counter is zero. `caster` can be null.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::SpellStep` | `SpellEntity& spell`, `SpellType type`, `Unit* caster` |
| Postfix | `sdk::SpellStep` | `SpellEntity& spell`, `SpellType type`, `Unit* caster` |

**Prefix**

Runs before the first [SpellEntity::Step](#spellentitystep) prefix. If you want to change which skill the player casts, check out [Player::UseSkill](#playeruseskill).

**Postfix**

Runs after the first `SpellEntity::Step` postfix.

**Example**

Increase Healing Circle's starting strength.

```cpp
[[acolyte::patch(SpellEntity::FirstStep, Prefix)]]
static void strengthenHealingCircle(SpellEntity& spell, SpellType type) {
    if (type == SPELL_HEAL_CIRCLE) spell.strength *= 1.5f;
}
```

### SpellEntity::Step

Called on every shared spell update, including the first. `type` and `caster` describe the spell at the start of that update. `caster` can be null.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::SpellStep` | `SpellEntity& spell`, `SpellType type`, `Unit* caster` |
| Postfix | `sdk::SpellStep` | `SpellEntity& spell`, `SpellType type`, `Unit* caster` |

On the first update, both callbacks run between the [SpellEntity::FirstStep](#spellentityfirststep) prefix and postfix.

**Example**

Cap Fire Wave's strength.

```cpp
[[acolyte::patch(SpellEntity::Step, Prefix)]]
static void limitFireWave(SpellEntity& spell, SpellType type) {
    if (type == SPELL_FIRE_WAVE && spell.strength > 2.f) spell.strength = 2.f;
}
```

## Weapon

### Weapon::StartAttack

Called when Vagante attempts to start a weapon swing. Thrown daggers bypass this target. `wielder` is the weapon's parent unit and can be null. If you want to stop a player from attacking, check out [Player::Attack](#playerattack).

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::Attack` | `Weapon& weapon`, `Unit* wielder` |
| Postfix | `sdk::Attack` | `Weapon& weapon`, `Unit* wielder` |

**Postfix**

Runs only if the weapon is swinging after the attempt.

**Example**

Count swings started by a player.

```cpp
struct SwingCount { unsigned swings = 0; };

[[acolyte::patch(Weapon::StartAttack, Postfix)]]
static void countPlayerSwings(Unit* wielder) {
    if (wielder && wielder->type == TYPE_PLAYER)
        ++sdk::ExtraData::Attach<SwingCount>(wielder)->swings;
}
```

### Weapon::ReleaseAttack

Runs on the first request to release an active swing. `wielder` can be null.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::Attack` | `Weapon& weapon`, `Unit* wielder` |
| Postfix | `sdk::Attack` | `Weapon& weapon`, `Unit* wielder` |

**Postfix**

The swing can resolve before this callback runs. If you want to know whether it hit anything or how much damage it dealt, check out [Weapon::ResolveAttack](#weaponresolveattack).

**Example**

Log swings still active after release.

```cpp
[[acolyte::patch(Weapon::ReleaseAttack, Postfix)]]
static void recordRelease(Weapon& weapon) {
    if (weapon.swinging) patchLog.Log("Swing is still active after release.");
}
```

### Weapon::ResolveAttack

Called when a weapon swing ends. Misses and interrupted swings also reach this target. `wielder` can be null.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::Attack` | `Weapon& weapon`, `Unit* wielder` |
| Postfix | `sdk::AttackResult` | `Weapon& weapon`, `Unit* wielder`, `bool hit`, `float damage` |

**Prefix**

Runs immediately before Vagante clears the weapon's swinging state.

**Postfix**

`hit` means the weapon recorded at least one target. `damage` is the total actual damage recorded for the swing. In multiplayer, only the server gets this total for a shared weapon.

**Example**

Log the total damage of a swing that hit.

```cpp
[[acolyte::patch(Weapon::ResolveAttack, Postfix)]]
static void recordSwingDamage(bool hit, float damage) {
    if (hit) patchLog.Log("Damage this swing: " + std::to_string(damage));
}
```

### Weapon::ProjectileSource

Called when Vagante attaches a thrown item to a projectile or spends ammunition for a shot.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::ProjectileItem` | `Weapon& weapon`, `Item& item`, `Projectile& projectile` |
| Postfix | `sdk::ProjectileItem` | `Weapon& weapon`, `Item& item`, `Projectile& projectile` |

**Postfix**

For a throw, this only runs if Vagante attached the item to the projectile. For a shot, it runs after Vagante spends the ammo, even if a mod made the shot free. [Player::Spend](#playerspend)

**Example**

Enchant projectiles supplied by cursed items.

```cpp
[[acolyte::patch(Weapon::ProjectileSource, Postfix)]]
static void markCursedShots(Item& item, Projectile& projectile) {
    if (item.cursed) projectile.enchanted = true;
}
```

## Monster

### Monster::ApplyScaling

Called when Vagante applies health and damage multipliers for the current player count, including when a client receives the monster. Acolyte's high-priority prefix extends the multiplayer curve beyond four players.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::Scaling` | `Monster& monster`, `int players`, `float& health`, `float& damage` |
| Postfix | `sdk::Scaled` | `Monster& monster`, `int players`, `float health`, `float damage` |

**Prefix**

A normal- or low-priority callback sees the multipliers after Acolyte extends them.

If you want to see how much HP a unit lost to a hit, check out [Unit::ApplyDamage](#unitapplydamage).

**Example**

Cap the co-op damage multiplier.

```cpp
[[acolyte::patch(Monster::ApplyScaling, Prefix)]]
static void capCoopDamage(int players, float& damage) {
    if (players > 1 && damage > 1.5f) damage = 1.5f;
}
```

### Monster::DropLoot

Called for each monster reward, including loose gold, generated Mimic and Spriggan drops, items a Mimic releases, and the contents of a champion's sack. Kill credit and experience are handled separately.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::MonsterDropPrefix` | `Monster& monster`, `Item* container`, `std::shared_ptr<Item>& item`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::DroppedLoot` | `Monster& monster`, `Item* container`, `Item* item` |

**Prefix**

To replace a reward, supply a fresh item for this level from `sdk::Item::Create`. Denying the reward skips only that item or coin. `container` points to the sack for a stored reward and is null for a loose drop.

**Postfix**

`item` is null if the reward was suppressed.

**Example**

Double the arrows in a champion's sack.

```cpp
[[acolyte::patch(Monster::DropLoot, Prefix)]]
static void doubleChampionArrows(Item* container, std::shared_ptr<Item>& item) {
    if (container && item && item->itemType == ITEMTYPE_ARROW) item->count *= 2;
}
```

If you wanted to prevent a monster from dropping something, deny just that drop. For replacing the item altogether, check out [Item::Create](https://github.com/NotestQ/Acolyte/wiki/Playable-content#create).

```cpp
[[acolyte::patch(Monster::DropLoot, Prefix)]]
static void preventLoosePoison(Item* container, std::shared_ptr<Item>& item, sdk::PatchDecision& decision) {
    if (container) return; // Leave the contents of the sack alone
    if (item && item->itemType == ITEMTYPE_POTION_POISON) decision.Deny();
}
```

### Monster::SelectTarget

Called when Vagante finishes looking for a target for a monster. A boss or enemy that picks a target in its own attack routine can bypass this patch.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::TargetChoice` | `Monster& monster`, `std::shared_ptr<Unit>& target` |
| Postfix | `sdk::TargetChosen` | `Monster& monster`, `Unit* target` |

**Prefix**

`target` is the unit the monster would chase. An empty search keeps its existing target. Assign a unit from the same level to redirect the monster, or call `target.reset()` to clear its choice. A replacement marked for removal or belonging to another level is ignored.

**Postfix**

`target` can be null.

**Example**

Clear the target if it is a skeleton player.

```cpp
[[acolyte::patch(Monster::SelectTarget, Prefix)]]
static void spareSkeletons(std::shared_ptr<Unit>& target) {
    if (target && target->type == TYPE_PLAYER && static_cast<Player&>(*target).isSkeleton)
        target.reset();
}
```

## Bonfire

### Bonfire::Offer

Called when a bonfire processes an offering. An item offered from inventory has already been dropped, so rejecting it leaves it on the ground. If you want to keep the item in the inventory, check out [Inventory::Drop](#inventorydrop).

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::OfferingPrefix` | `Bonfire& bonfire`, `Item& item`, `int& value`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::OfferingResult` | `Bonfire& bonfire`, `Item& item`, `bool accepted` |

**Prefix**

Runs when Vagante has an offering value, before it marks the item as sacrificed.

**Postfix**

`accepted` is true if this call marked the item as sacrificed. An attempt that skips the value calculation can still reach the postfix.

**Example**

Make an arrow offering worth at least 2.

```cpp
[[acolyte::patch(Bonfire::Offer, Prefix)]]
static void improveArrowOfferings(Item& item, int& value) {
    if (item.itemType == ITEMTYPE_ARROW && value < 2) value = 2;
}
```

### Bonfire::Rest

Called when a player tries to take a free seat at a bonfire, even if another player has already lit it.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::RestPrefix` | `Bonfire& bonfire`, `Player& player`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::RestResult` | `Bonfire& bonfire`, `Player& player`, `bool started` |

**Prefix**

The fire is already lit. If you deny the seat, the player can still move. If they interact with the fire again while they're already sitting down, neither callback runs.

If you want to track healing from a particular bonfire, check out [Player::Heal](#playerheal). Its `source` identifies the fire.

**Example**

Prevent resting while the player is in water.

```cpp
[[acolyte::patch(Bonfire::Rest, Prefix)]]
static void restAboveWater(Player& player, sdk::PatchDecision& decision) {
    if (player.inWater) decision.Deny();
}
```

Here's the counter from the [multiplayer example](https://github.com/NotestQ/Acolyte/wiki/Multiplayer#where-a-patch-runs). `started` tells us whether they actually sat down.

```cpp
struct TimesRested {
    int amount = 0;
};

[[acolyte::patch(Bonfire::Rest, Postfix)]]
static void countRests(Player& player, bool started) {
    if (!started) return;
    sdk::ExtraData::Attach<TimesRested>(&player)->amount++; // Only used on the server
}
```

### Bonfire::Cook

Called when a bonfire checks whether it can cook a creature. `player` can be null when the recipe has no associated player.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::Cook` | `Bonfire& bonfire`, `Unit& ingredient`, `Player* player`, `ItemType& food` |
| Postfix | `sdk::Cooked` | `Bonfire& bonfire`, `Unit& ingredient`, `Player* player`, `ItemType food`, `bool queued` |

**Prefix**

Runs only when Vagante finds a recipe. An out-of-range `food` leaves that recipe in place.

**Postfix**

`queued` means the food will come out later. If Vagante found no recipe, `queued` is false and `food` is `ITEMTYPE_UNKNOWN`.

**Example**

Replace rotten chicken with roasted chicken.

```cpp
[[acolyte::patch(Bonfire::Cook, Prefix)]]
static void cookFreshChicken(ItemType& food) {
    if (food == ITEMTYPE_ROTTEN_CHICKEN) food = ITEMTYPE_ROASTED_CHICKEN;
}
```

## Shop

### Shop::Price

Called when the shop calculates an item's price, including when you're just looking at it. The Merchant background's discount has already been applied.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::ShopPrice` | `Shop& shop`, `Item& item`, `int originalPrice`, `int& price` |
| Postfix | `sdk::PricedItem` | `Shop& shop`, `Item& item`, `int originalPrice`, `int price` |

**Prefix**

`originalPrice` is the whole-gold price after the shop modifier. Negative `price` values are clamped to zero.

The player might see the price their game calculated until they receive the server's price. Hovering over the item again won't recalculate it. Reopening the shop or changing the item's base price will. If you want to know whether the player bought the item, check out [Shop::Buy](#shopbuy).

**Example**

Sell arrows for half price.

```cpp
[[acolyte::patch(Shop::Price, Prefix)]]
static void discountArrows(Item& item, int& price) {
    if (item.itemType == ITEMTYPE_ARROW) price /= 2;
}
```

### Shop::Buy

Called when a player tries to buy something. If I don't have enough gold my game might not even ask the server to buy it. If you want to change the price the player sees while browsing, check out [Shop::Price](#shopprice).

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::PurchasePrefix` | `Shop& shop`, `Item& item`, `int price`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::PurchaseResult` | `Shop& shop`, `Item& item`, `int price`, `bool bought` |

**Prefix**

`price` is the price the server calculated. Before completing the sale, the shop checks that the buyer agreed to this price, the same item is still in stock, and the party has enough gold.

**Example**

Refuse sales of cursed items.

```cpp
[[acolyte::patch(Shop::Buy, Prefix)]]
static void refuseCursedGoods(Item& item, sdk::PatchDecision& decision) {
    if (item.cursed) decision.Deny();
}
```

`shop.goldEarned` already tells you how much gold the shop made. If you wanted to keep track of how many times someone bought a potion, check `bought` in the postfix.

```cpp
struct PotionSales {
    int amount = 0;
};

[[acolyte::patch(Shop::Buy, Postfix)]]
static void countPotionSales(Shop& shop, Item& item, bool bought) {
    if (!bought) return;
    if (item.itemType <= ITEMTYPE_POTION_START || item.itemType >= ITEMTYPE_POTION_END) return;

    auto sales = sdk::ExtraData::Attach<PotionSales>(&shop);
    sales->amount++;
}
```

## Loot

### Loot::Roll

Called when the game picks an item type from a weighted loot pool. The server rolls shared monster loot. A mod can also roll the pool locally.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::LootPool` | `std::vector<ItemRarity>& candidates`, `std::optional<ItemPoolType> rootPool`, `std::optional<ItemPoolType> pool`, `int itemLevel` |
| Postfix | `sdk::LootRoll` | `ItemType& result`, `std::optional<ItemPoolType> rootPool`, `std::optional<ItemPoolType> pool`, `int itemLevel` |

`rootPool` identifies the originally requested pool and `pool` identifies the pool supplying this weighted roll. Either is empty for a pool outside the generator's named table. `itemLevel` is the level used to filter eligible items.

**Prefix**

Each `ItemRarity` in `candidates` has an item `type` and a relative weight `rarityPart`. Acolyte removes invalid types and unusable weights and recomputes the total before the roll.

**Postfix**

A replacement `result` must be in the range from zero through `ITEMTYPE_UNKNOWN`, inclusive.

**Example**

Double the weight of bows in chest loot.

```cpp
[[acolyte::patch(Loot::Roll, Prefix)]]
static void favorChestBows(std::optional<ItemPoolType> rootPool, std::vector<ItemRarity>& candidates) {
    if (rootPool != POOL_CHEST) return;
    for (auto& entry : candidates) {
        if (entry.type == ITEMTYPE_BOW) entry.rarityPart *= 2.f;
    }
}
```

Or, if you wanted to replace poison potions in chests after the roll, change `result` directly.

```cpp
[[acolyte::patch(Loot::Roll, Postfix)]]
static void replaceChestPoison(std::optional<ItemPoolType> rootPool, ItemType& result) {
    if (rootPool == POOL_CHEST && result == ITEMTYPE_POTION_POISON)
        result = ITEMTYPE_POTION_HEAL;
}
```

## Affinity

### Affinity::Roll

Called in the character menu of the player choosing Random. Their game sends the selected affinities with the character choice. The starting pool contains eligible vanilla affinities and custom affinities with skills and `availableToRandom` enabled.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::AffinityPool` | `std::vector<sdk::WeightedAffinity>& candidates`, `int& count` |
| Postfix | `sdk::AffinityRoll` | `std::vector<AffinityType>& result` |

**Prefix**

`count` defaults to four. Each `sdk::WeightedAffinity` has an affinity `type` and relative `weight`. The roll draws registered types with positive, finite weights, without repeats, until it reaches `count` or runs out of candidates.

**Postfix**

Acolyte removes unregistered IDs and duplicates from `result` after the callbacks.

**Example**

Double the weight of Archery.

```cpp
[[acolyte::patch(Affinity::Roll, Prefix)]]
static void favorArchery(std::vector<sdk::WeightedAffinity>& candidates) {
    for (auto& entry : candidates) {
        if (entry.type == ARCHERY) entry.weight *= 2.f;
    }
}
```

Increasing the weight doesn't guarantee you'll get Archery. If I rolled any trees and none of them were Archery, I could replace the last one with it.

```cpp
[[acolyte::patch(Affinity::Roll, Postfix)]]
static void replaceLastTree(std::vector<AffinityType>& result) {
    if (result.empty()) return; // Another mod might've set count to 0
    for (auto type : result) {
        if (type == ARCHERY) return;
    }
    result.back() = ARCHERY;
}
```

## Run

### Run::End

Called when the game attempts to end a run in defeat or victory. `ending` is `sdk::Ending::Defeat` or `sdk::Ending::Victory`.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::EndingPrefix` | `GameEngine& game`, `sdk::Ending ending`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::RunEnded` | `GameEngine& game`, `sdk::Ending ending`, `bool committed` |

**Postfix**

When `committed` is true, Vagante has already set `gameOver` or `gameComplete`.

**Example**

Log a completed victory.

```cpp
[[acolyte::patch(Run::End, Postfix)]]
static void recordVictory(sdk::Ending ending, bool committed) {
    if (committed && ending == sdk::Ending::Victory) patchLog.Log("Run won.");
}
```

### Run::NextLevel

Called during a level transition. In multiplayer both callbacks run on the server. The prefix runs at most once per transition, after Vagante chooses the destination.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::Destination` | `GameEngine& game`, `sdk::LevelKind& kind`, `unsigned& floor`, `Room*& room` |
| Postfix | `sdk::Arrived` | `GameEngine& game`, `Level& level` |

**Prefix**

`kind` is `Floor`, `Camp`, `Branch`, `Arena`, `Tutorial`, `FinalFight`, or `CustomWorld`. Edit `kind` to reroute the transition or `floor` to change the game's floor index. `room` is the selected custom-world room, initially null for ordinary destinations. Supply a valid `Room*` when redirecting to `CustomWorld`.

**Postfix**

Runs after the load returns, only if Vagante proposed a destination and has a current level.

**Example**

Skip camp destinations.

```cpp
[[acolyte::patch(Run::NextLevel, Prefix)]]
static void skipCamps(sdk::LevelKind& kind) {
    if (kind == sdk::LevelKind::Camp) kind = sdk::LevelKind::Floor;
}
```

## Spawn

### Spawn::Budget

Called when Vagante generates the level and spends its budget on monsters. The budget and the amount spent are in the generator's cost units.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::SpawnBudget` | `Level& level`, `float& budget` |
| Postfix | `sdk::SpentBudget` | `Level& level`, `float budget`, `float spent` |

**Prefix**

Negative finite values of `budget` become zero. A non-finite edit leaves Vagante's original budget in place.

**Postfix**

`budget` is the budget at the end of placement. `spent` is the cost of the monsters placed.

**Example**

Reduce the monster budget by a quarter.

```cpp
[[acolyte::patch(Spawn::Budget, Prefix)]]
static void reduceSpawnBudget(float& budget) {
    budget *= 0.75f;
}
```

### Spawn::Enemy

Called when Vagante chooses a regular monster for tile `x`, `y`. The initial pool contains the monster Vagante chose for that tile and biome, with weight one.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::SpawnPool` | `Level& level`, `int x`, `int y`, `std::vector<sdk::WeightedEnemy>& candidates` |
| Postfix | `sdk::SpawnedEnemy` | `Level& level`, `Entity* entity`, `EntityType type` |

**Prefix**

Each `sdk::WeightedEnemy` has a `type` and a relative `weight`. For example, if a bat and a slime both have weight one, either is equally likely. Use a type above `TYPE_ENEMY_BEGIN` and below `TYPE_BOSS_GOBLIN`, and a positive, finite weight. If the list has no valid enemies, Vagante skips the spawn.

**Postfix**

`entity` points to the spawned monster when available. A skipped spawn reports a null `entity` and the originally proposed `type`.

**Example**

Give slimes a chance to spawn in place of bats.

```cpp
[[acolyte::patch(Spawn::Enemy, Prefix)]]
static void allowSlimesWithBats(std::vector<sdk::WeightedEnemy>& candidates) {
    if (candidates.size() == 1 && candidates.front().type == TYPE_BAT)
        candidates.push_back({TYPE_SLIME, 1.f});
}
```

If you wanted to know where each slime spawned, use the postfix.

```cpp
[[acolyte::patch(Spawn::Enemy, Postfix)]]
static void logSpawnedSlime(Entity* entity) {
    if (!entity || entity->type != TYPE_SLIME) return;
    patchLog.Log("Spawned a slime at " + std::to_string(entity->x) + ", " + std::to_string(entity->y));
}
```

## Lobby

### Lobby::Admit

Called when the host decides whether a player joining the lobby can play or has to spectate. `kind` distinguishes a `NewPlayer`, `ReturningPlayer`, or `Spectator`. Capacity and compatibility checks still apply, and reserved seats for returning players count toward capacity.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::Admission` | `Server& server`, `ClientConnectionData& connection`, `sdk::AdmissionKind kind`, `bool vanillaAllowed`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::AdmissionResult` | `Server& server`, `ClientConnectionData& connection`, `sdk::AdmissionKind kind`, `bool vanillaAllowed`, `sdk::Vote decision`, `bool admitted` |

**Prefix**

`vanillaAllowed` is true for a reconnect or a join as a player in character selection. A new arrival during a run defaults to spectator. Call `decision.Allow()` to admit them as a player.

**Postfix**

`admitted` tells you whether the host added them as an active player. `decision` is the final `sdk::Vote` from the prefixes.

**Example**

Allow a spectator to join as a player.

```cpp
[[acolyte::patch(Lobby::Admit, Prefix)]]
static void allowSpectators(sdk::AdmissionKind kind, sdk::PatchDecision& decision) {
    if (kind == sdk::AdmissionKind::Spectator) decision.Allow();
}
```

`Allow` won't make room in a full lobby. If you want to know whether the player actually got a slot, use `admitted`.

```cpp
[[acolyte::patch(Lobby::Admit, Postfix)]]
static void checkSpectator(sdk::AdmissionKind kind, bool admitted) {
    if (kind == sdk::AdmissionKind::Spectator && admitted)
        patchLog.Log("Spectator joined as a player");
}
```

## Projectile

### Projectile::Spawn

Called when Vagante adds a projectile to the level. For some projectiles, Vagante only sets who threw them afterwards. If you want to know which item supplied the shot, check out [Weapon::ProjectileSource](#weaponprojectilesource).

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::ProjectileSpawn` | `Projectile& projectile`, `ProjectileType type`, `Level& level` |
| Postfix | `sdk::ProjectileSpawn` | `Projectile& projectile`, `ProjectileType type`, `Level& level` |

**Example**

Make magic arrows bright.

```cpp
[[acolyte::patch(Projectile::Spawn, Prefix)]]
static void brightenMagicArrows(Projectile& projectile, ProjectileType type) {
    if (type == PROJECTILE_MAGIC_ARROW) projectile.bright = true;
}
```

### Projectile::Impact

Called when a projectile makes contact with a world entity.

| Order | Context | Named parameters |
| --- | --- | --- |
| Prefix | `sdk::ImpactPrefix` | `Projectile& projectile`, `ProjectileType type`, `std::shared_ptr<Entity>& target`, `sdk::PatchDecision& decision` |
| Postfix | `sdk::ProjectileImpactResult` | `Projectile& projectile`, `ProjectileType type`, `Entity& target`, `bool cancelled` |

**Prefix**

Assign another live entity from the same level to `target` to redirect the impact. An empty target, the projectile itself, or an invalid replacement keeps the original contact.

**Postfix**

An impact can deal zero damage even when `cancelled` is false. If you want to know how much HP the target lost, check out [Unit::ApplyDamage](#unitapplydamage).

**Example**

Ignore arrow-trap impacts on players.

```cpp
[[acolyte::patch(Projectile::Impact, Prefix)]]
static void ignorePlayerArrowTraps(ProjectileType type, std::shared_ptr<Entity>& target, sdk::PatchDecision& decision) {
    if (type == PROJECTILE_ARROW_TRAP && target && target->type == TYPE_PLAYER) decision.Deny();
}
```
