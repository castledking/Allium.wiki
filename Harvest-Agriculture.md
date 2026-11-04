# Harvest Agriculture

Allium Harvest is a modern, Folia-compatible agricultural system featuring custom crops, multi-tier sprinklers, dynamic fertilizers, progressive soil hydration, and a cooking station.

All configuration files live in `plugins/Allium/harvest/`:
- `config.yml` — Storage engine, soil rules, tick rates, and pacing.
- `crops/<crop>.yml` — Individual crop definitions (e.g. `tomato.yml`).
- `fertilizers.yml` — Fertilizer effects (speed, yield, quality, retainers).
- `sprinklers.yml` — Sprinkler ranges, rates, and particle effects.
- `spawner-models.yml` — Spawner overlay display models.
- `kitchen.yml` — Cooking station recipes and utensils.

---

## 1. Display Entity Rendering

Traditional custom crop plugins repurpose vanilla tripwire hooks, mushrooms, or note blocks. This causes block update lag, lighting artifacts, and limits models to block bounds.

**Allium Harvest renders crops entirely as Display Entities:**
- Farmland remains standard farmland; the crop visual is an entity attached above it.
- Full support for 3D Nexo, Oraxen, or custom resource pack models.
- Smooth scaling and animations between growth stages.
- No phantom block collisions or piston exploits.

---

## 2. Growth Paths: Mutual Exclusivity

When a seed is planted, Allium evaluates a **single weighted roll** to determine the crop's entire growth path:

```
Weighted Draw:  Normal (85%) │ Golden (5%) │ Gigantic (10%)
```

A crop never morphs between growth paths mid-cycle. If a seed rolls `gigantic`, it grows through the gigantic visual stages and yields gigantic drops upon harvest.

---

## 3. Crop Quality Tiers

Harvesting a mature crop executes a second weighted roll to determine the product's quality:
- **Normal** (Standard crop item)
- **Bronze** (Enhanced sale value / cooking ingredient)
- **Silver** (High-tier cooking attribute)
- **Gold** (Rare variant)
- **Diamond** (Maximum tier with unique sparkle lore)

---

## 4. Fertilizers & Soil Hydration

Farmland hydration in Harvest directly dictates growth speed and crop health.

### Fertilizer Types
Fertilizers can be applied to farmland before planting or during early growth stages:
- **Speed Fertilizer**: Accelerates time required per growth stage.
- **Yield Fertilizer**: Multiplies harvested crop drops.
- **Quality Fertilizer**: Shifts the quality roll toward Gold and Diamond tiers.
- **Retainer Compost**: Keeps farmland hydrated without a nearby water source.

### Sprinklers
Sprinklers provide automated hydration and fertilization across configured radii:
- Placed on water or piped reservoirs.
- Emits ambient water droplet particles.
- Continuously hydrates surrounding farmland, preventing soil decay and crop wilting.
