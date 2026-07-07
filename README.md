# From Space to Sea 

A third-person action-adventure exploration game built in **Unity 6 (6000.0.13f1 LTS)**. Take on the role of a stranded astronaut navigating a hostile, crystal-rich alien environment. To escape, you must gather dynamic gear, complete a multi-stage quest line for an ancient Whale deity, and eliminate the tyrannical Dragon Boss guarding your path home.

---

## ### Core Features & Mechanics

### Dynamic Inventory & Stat Scaling
* **Dynamic Modifiers:** Collecting any of the 9 unique weapons instantly reconfigures the player's core combat stats ($D$ for Damage, $R$ for Range) dynamically.
* **Percentage-Based Defense:** Picking up defensive shields applies a specialized percentage-based damage reduction modifier (`0.10f` or `0.30f`) to incoming enemy attacks.
* **Persistent HUD:** Active equipment configurations, damage yields, and defense percentages are mapped directly to a permanent UI HUD layout string.

### Multi-Stage Proximity Questing
* **Proximity Triggers:** Structural NPC interactions are governed by context-aware proximity trigger loops.
* **Contextual Dialogue:** Approaching the main NPC without the required narrative item displays a structural progression hint. Delivering the required item unlocks sequential quest staging, executes external boss awakening behaviors, and updates world properties.
* **Auto-Resetting UI:** Exiting the interaction radius seamlessly restores the permanent weapon stats to the screen space, maintaining a clutter-free interface.

### Layer-Masked AoE Combat System
* **Spatial Queries:** Attacks utilize optimized spatial overlap queries targeting specific game layers rather than performing expensive global asset checks.
* **String Tag Filtering:** Tag filtering distinguishes basic targets (`Enemy`) from structural boss models (`Boss`), routing damage calls efficiently.

### Continuous Audio Architecture
* **Infinite Loops:** Features a dedicated manager to automatically instantiate and handle background music track assets on an infinite loop throughout the scene.

### Definitive State Loop (Game Over & Respawn)
* **Time Freeze:** Depleting health loops freeze gameplay time scales (`Time.timeScale = 0f`), alter system cursor tracking restrictions, and display a structural recovery layout.
* **Clean State Reset:** Integrated UI hooks handle clean scene reloading to completely reset the sandbox state upon player retry.

---

## ### Weapon & Shield Matrix

| Weapon Type | Attack Damage | Attack Range | Design Use Case |
| :--- | :---: | :---: | :--- |
| **Dagger** | 5 | 2 | Starter weapon found near spawn. |
| **Axe** | 10 | 2 | Early game heavy physical upgrade. |
| **Sword** | 18 | 3 | Standard balanced melee choice. |
| **Kunai** | 10 | 8 | Mid-range rapid agility weapon. |
| **Wand** | 25 | 10 | Entry-level ranged magical weapon. |
| **Spellbook** | 30 | 13 | High-tier ranged projectile alternative. |
| **Scepter** | 35 | 15 | Safest maximum range weapon for boss strategies. |
| **Chakram** | 40 | 9 | Heavy mid-range burst damage selection. |
| **Scythe** | 45 | 6 | Absolute maximum damage output; requires close proximity. |

| Shield Type | Damage Reduction | Modifier Value |
| :--- | :---: | :---: |
| **Wooden Shield** | 10% | `0.10f` |
| **Silver Shield** | 30% | `0.30f` |

---

## ### Technical Project Directory Structure

```text
Assets/
└── _Project/
    ├── BGM/                # Looping environment .wav audio files
    ├── Materials/          # Skyboxes, shaders, and surface textures
    ├── Meshes/             # 3D assets and modular terrain pieces
    ├── Scenes/             # Master environment layout configurations
    └── Scripts/            # Core architecture and operational C# logic
