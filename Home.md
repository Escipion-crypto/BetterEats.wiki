
# 🍎 Better Eats Wiki: Installation & Setup

## Choosing a Launcher

To get the most out of **Better Eats**, we recommend using a modern launcher that handles mod dependencies automatically.

* ⭐ **Modrinth App** – Recommended for a seamless experience and easy updates.
* ⭐ **Prism Launcher** – Recommended for advanced users who want total control over their instances.
* **Minecraft Launcher** – Functional, but requires manual installation of the mod and its dependencies.

## Installing the Mod

Since **Better Eats** is built for high-performance visual clarity, it currently focuses on the **Fabric Loader** for Minecraft 1.21.5.

### 1. Install Fabric Loader

Ensure you have the **Fabric Loader** installed for version 1.21.5. This is a lightweight, reliable option that does not change Minecraft's core gameplay, only how it handles mods.

### 2. Add Dependencies

> **Note:** There is a difference between the **Loader** (which runs the mod) and the **[Fabric API](https://modrinth.com/mod/fabric-api)** (the library the mod is built on).
> **Better Eats** requires the [Fabric API](https://modrinth.com/mod/fabric-api) to be present in your mods folder to function correctly.

### 3. Adding Better Eats

* **Modrinth/Prism:** Search for "Better Eats" in the content browser and click install.
* **Manual Install:** Download the `.jar` from your source and drop it into your `%appdata%\.minecraft\mods` folder alongside the Fabric API.

---

## Technical Features

### Static Item Rendering

Unlike the vanilla "eating" animation that swings the item into the center of your face, **Better Eats** overrides the `HeldItemRenderer`. It forces the `itemUsageProgress` to remain at the idle state ($0.0$ or $1.0$ depending on the internal float), keeping the food in your peripheral vision.

### Combat Visibility

By removing the screen-blocking animation, players maintain a 100% clear view of their crosshair and opponents while consuming:

* Food (Steak, Golden Apples, etc.)
* Potions and Glass Bottles
* Milk Buckets

---

## Compatibility

* **Sodium:** Fully compatible. Better Eats does not interfere with rendering engines.
* **Iris Shaders:** Fully compatible. The static hand position remains consistent even with shaders enabled.
* **Resource Packs:** Better Eats uses the standard item models. Any 3D or 2D resource pack you use will still look correct, just without the intrusive animation.

---

## Need Help?

If the item still seems to "twitch" when you start eating, ensure you are not using other mods that overhaul the first-person arm (like certain "Real Camera" mods), as they may conflict with the renderer.

For further support, please check the **Issues** tab on our project page.

---

**Would you like me to help you format a "Frequently Asked Questions" section for this wiki as well?**