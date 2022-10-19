This section includes more implementational details. Any vanilla field and method names will be using [Quilt mapping names](https://github.com/QuiltMC/quilt-mappings) as they're unencumbered.

## Cuddly item

This is the class common to all items defined by this mod. It defines the following:

- Receiving and storing a "subtitle" when it is initialized in the code (constructor declaration);
- The NBT key for the username of the "owner", `CuddlyItem.OWNER_KEY = "Owner"`;
- How to attach the "owner"'s username when it is crafted (`onCraft` override, place NBT `{Owner:"<username>"}` in the resulting `ItemStack`);
- Attaching a tooltip to an `ItemStack` if it has a subtitle or the `ItemStack` has an "owner", and appropriately so if it is renamed (`appendTooltip` override);
- Divide the mining speed when using a cuddly item to mine by four (`getMiningSpeedMultiplier` override).

### Displaying the username of the owner

Cuddly items can display the item of the "owner". This is an entirely cosmetic feature and does not affect gameplay.

Since there's no ownership system in Minecraft, it uses the same trick as written books do, by storing the username in NBT and displaying in the tooltip. Items that have been crafted or renamed will have the username of the player that crafted or renamed it had at the time of doing so. There is no way to remove a displayed name from an item.

Knowing this, under normal survival play, only three states are possible for any cuddly item:
|   | **Unnamed** | **Renamed** |
|:---|---|---|
| **With owner tag** | Yes | Yes |
| **Without owner tag** | Possible with Klappar Haj; impossible otherwise | Impossible |

## Mixins

To complete the functionality of the mod, as well as preventing bugs, mixins were used. The functionality of each is explained below, in a logical order:

  - **`PlayerEntityRenderer`**\
    This mixin ensures the player has the `CROSSBOW_HOLD` arm pose. It takes control of both arms, and points them where the player is looking at. It is similar to how normal bows are held, but has an easier injection point, and makes the render code for normal items (vast majority) untouched.

  - **`BipedEntityModel`**\
    This mixin turns the arms down and inwards regardless of pitch if the player holds a cuddly item. The injection point insures that the code is only run when the player's pose is a crossbow hold.

  - **`AnvilScreenHandler`**\
    This mixin makes sure that the renamer's username is stored when a cuddly item is renamed, doing so exactly the same as when it is crafted. Additionally, there's a supporting mixin into `ForgingScreenHandler` giving this one access to the player field.

  - **`AllayEntity`**\
    This mixin prevents players giving Allays a cuddly item. This prevents a bug where the Allay would hold sharks through its head. On later examination, it was found that this change prevented players from accidentally giving an Allay the item if they were holding it on their off-hand.