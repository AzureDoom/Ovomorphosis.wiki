Ovomorphosis ships an **Infection Scanner** item that players use to check themselves or a nearby creature for xenomorph infection. The Infection Scanner API lets other mods add their own readings to that scan, so a single tool can report on every kind of parasite, pathogen, or contamination in a modpack.

If your mod tracks any kind of "something is wrong inside this entity" state, you can plug it into the scanner with a few lines of code and no hard dependency on Ovomorphosis.

All API classes live in the `mod.azure.ovomorphosis.api.scanner` package:

| Class | Purpose |
|---|---|
| `InfectionScanners` | The registry. Call `register(...)` once at startup. |
| `InfectionScanProvider` | Functional interface you implement. Returns a reading or `null`. |
| `ScanReading` | A record holding the text to show and how severe it is. |
| `ScanReading.Severity` | `NOTICE`, `WARNING`, or `CRITICAL`. Controls color, sound, and the scanner's model. |

---

## How a scan works

Understanding the scan lifecycle makes it much easier to write a provider that fits in.

1. The player uses the scanner. If they are looking at a living entity within roughly 4 blocks (with line of sight), that entity is locked in as the target. Otherwise the player scans **themselves**.
2. The scanner charges for **3 seconds** (60 ticks), beeping as it goes.
3. When the charge completes, the target is re-checked. If it died, changed dimension, or moved more than **8 blocks** away, the scan reports *target lost* and no providers are called.
4. Ovomorphosis builds the result, in this order:
   1. If **Gigeresque** or **AvP** is installed and its compat layer recognises an infection on the target, that mod's result is shown and the scan ends there. **Providers are not consulted in this case.**
   2. Ovomorphosis checks its own xenomorph infection.
   3. Every registered provider is called, in registration order.
5. All results are combined into a single action-bar message, a result sound is played, and the scanner's model changes to reflect the worst severity found.
6. The scanner takes 1 durability and goes on a 1.5 second cooldown.

Providers are only ever called **on the logical server**, from the server tick thread.

---

## Quick start

```java
import mod.azure.ovomorphosis.api.scanner.InfectionScanners;
import mod.azure.ovomorphosis.api.scanner.ScanReading;
import net.minecraft.network.chat.Component;

InfectionScanners.register((target, scanner, detailed) -> {
    if (!MyParasites.isInfested(target)) {
        return null; // nothing to report
    }
    return new ScanReading(
        Component.translatable("scanner.mymod.parasite"),
        ScanReading.Severity.WARNING
    );
});
```

That's all that's required. Returning `null` means "my mod has nothing to say about this entity", and the scanner moves on to the next provider.

---

## API reference

### `InfectionScanProvider`

```java
@FunctionalInterface
public interface InfectionScanProvider {
    @Nullable
    ScanReading scan(LivingEntity target, Player scanner, boolean detailed);
}
```

| Parameter | Description |
|---|---|
| `target` | The entity being scanned. May be the same object as `scanner` for a self-scan. Always alive and on the server. |
| `scanner` | The player holding the scanner. |
| `detailed` | `true` unless the server has enabled `disableInfectionScannerTimeOutput` in the Ovomorphosis config. When `false`, omit precise numbers (timers, percentages, raw values) and show only a qualitative state. |

Return a `ScanReading` to add a line to the result, or `null` to add nothing.

### `ScanReading`

```java
public record ScanReading(Component detail, Severity severity) {}
```

| Field | Description |
|---|---|
| `detail` | The text for your line. The scanner colors it according to `severity`. |
| `severity` | How serious the finding is. See below. |

### `ScanReading.Severity`

| Severity | Text color | Result sound pitch | Scanner model |
|---|---|---|---|
| `NOTICE` | Yellow | 1.0 | Unchanged (clear) |
| `WARNING` | Gold | 0.7 | Symptomatic |
| `CRITICAL` | Red | 0.5 | Critical |

When several readings are returned, the scanner uses the **highest** model and the **lowest** (most ominous) pitch across all of them, including Ovomorphosis's own infection result. A clear scan plays at pitch 1.5.

A non-clear model stays on the scanner for 5 seconds (100 ticks) and then resets. `NOTICE` readings appear in the message but never change the model, which makes them a good fit for low-level or early-stage findings.

### `InfectionScanners`

```java
public static void register(InfectionScanProvider provider);
public static List<ScanReading> collect(LivingEntity target, Player scanner, boolean detailed);
```

`register` adds a provider. There is no unregister, priority, or de-duplication, so register exactly once during mod initialization. The backing list is thread-safe, so registering from parallel mod-loading threads is fine.

`collect` runs every provider and returns the non-null readings. It is used by the scanner item itself, and you can also call it if your own mod has a diagnostic tool that wants to show the same information.

---

## How your reading is displayed

The scanner shows a single action-bar message. Ovomorphosis adds the target's name for you, so **do not include the entity's name in your `detail` text.**

If the target has no Ovomorphosis infection, the first provider reading is wrapped with the target's name, and any further readings are appended with a gray ` | ` separator:

```
Steve: Pathogen: Symptomatic (42%) | Your Parasite: Present
```

If the target *does* have an Ovomorphosis infection, that line comes first and every provider reading is appended after it:

```
Steve is infected: Critical (12s) | Pathogen: Symptomatic (42%)
```

If nobody reports anything, the scanner shows its green *clear* message.

Because everything shares one action-bar line, keep your `detail` short. A label and a state, plus at most one number in detailed mode, is the sweet spot.

The severity color is applied to your component's root style. Any parts of your component that already have their own color keep it, and everything else inherits the severity color.

---

## Recommended setup: soft dependency

Most mods will want scanner support **only when Ovomorphosis is installed**. The safe pattern is to keep every reference to Ovomorphosis classes inside a separate class that is only touched after you've checked the mod is loaded. This way the JVM never tries to load `InfectionScanners` when Ovomorphosis is absent.

### 1. Add Ovomorphosis as a compile-only dependency

Add Ovomorphosis to your build as `compileOnly` (or `modCompileOnly` on Fabric Loom) so you can compile against the API without bundling it.

```groovy
dependencies {
    // NeoForge / Forge (ModDevGradle, ForgeGradle)
    compileOnly "[<ovomorphosis maven coordinates>](mod.azure.ovomorphosis:ovomorphosis-neoforge-${minecraft_version}):${ovomorphosis_version}"

    // Fabric (Loom)
    modCompileOnly "[<ovomorphosis maven coordinates>:<version>](mod.azure.ovomorphosis:ovomorphosis-fabric-${minecraft_version}:${ovomorphosis_version})"
}
```

### 2. Declare an optional dependency in your mod metadata

**NeoForge** (`neoforge.mods.toml`):

```toml
[[dependencies.yourmodid]]
    modId = "ovomorphosis"
    type = "optional"
    versionRange = "[1,)"
    ordering = "NONE"
    side = "BOTH"
```

**Forge 1.20.1** (`mods.toml`):

```toml
[[dependencies.yourmodid]]
    modId = "ovomorphosis"
    mandatory = false
    versionRange = "[1,)"
    ordering = "NONE"
    side = "BOTH"
```

**Fabric** (`fabric.mod.json`):

```json
"suggests": {
  "ovomorphosis": "*"
}
```

### 3. Isolate the integration in its own class

```java
public final class OvomorphosisCompat {

    public static final String OVOMORPHOSIS_ID = "ovomorphosis";

    private OvomorphosisCompat() {}

    /** Call this from your common mod initialization. */
    public static void init() {
        if (Platform.isModLoaded(OVOMORPHOSIS_ID)) {
            Scanner.register(); // Scanner is only class-loaded here
        }
    }

    // Every reference to Ovomorphosis classes lives inside this nested class.
    private static final class Scanner {

        static void register() {
            InfectionScanners.register((target, scanner, detailed) -> read(target, detailed));
        }

        @Nullable
        private static ScanReading read(LivingEntity target, boolean detailed) {
            // ...
        }
    }
}
```

Replace `Platform.isModLoaded` with whatever your loader or multiloader platform service provides (`ModList.get().isLoaded(...)` on NeoForge/Forge, `FabricLoader.getInstance().isModLoaded(...)` on Fabric).

---

## Full example: Pathogenesis

Pathogenesis, a Pathogen/Neomorph addon for Ovomorphosis, uses the scanner API to report both active infections and environmental exposure. It's a good template for a provider that handles more than one kind of state.

```java
@Nullable
private static ScanReading read(LivingEntity target, boolean detailed) {
    var host = PathogenHosts.get(target);
    if (host == null) {
        return null;
    }

    // An active infection takes priority over exposure.
    var infection = host.infection();
    if (infection != null) {
        var stage = infection.stage();
        var stageName = Component.translatable(
            "scanner.pathogenesis.stage." + stage.name().toLowerCase(Locale.ROOT)
        );

        // Respect the "detailed" flag: only show the percentage when allowed.
        var detail = detailed
            ? Component.translatable(
                "scanner.pathogenesis.infected",
                stageName,
                (int) (infection.progress() * 100)
            )
            : Component.translatable("scanner.pathogenesis.infected_no_time", stageName);

        var severity = switch (stage) {
            case EXPOSED, INCUBATING -> Severity.NOTICE;
            case SYMPTOMATIC -> Severity.WARNING;
            case TERMINAL -> Severity.CRITICAL;
        };
        return new ScanReading(detail, severity);
    }

    // No infection: report exposure, but only above the "low" threshold.
    var exposure = host.exposure();
    if (exposure == null || exposure.exposure() < PathogenExposureEffects.LOW) {
        return null;
    }

    var value = exposure.exposure();
    String band;
    Severity severity;
    if (value >= PathogenExposureEffects.EXTREME) {
        band = "extreme";
        severity = Severity.CRITICAL;
    } else if (value >= PathogenExposureEffects.HIGH) {
        band = "high";
        severity = Severity.WARNING;
    } else if (value >= PathogenExposureEffects.MODERATE) {
        band = "moderate";
        severity = Severity.NOTICE;
    } else {
        band = "low";
        severity = Severity.NOTICE;
    }

    var bandName = Component.translatable("scanner.pathogenesis.exposure." + band);
    var detail = detailed
        ? Component.translatable("scanner.pathogenesis.exposure", bandName, value)
        : Component.translatable("scanner.pathogenesis.exposure_no_value", bandName);
    return new ScanReading(detail, severity);
}
```

A few things worth copying from this example:

- **One reading per provider.** A provider returns at most one `ScanReading`, so decide what matters most (here, infection beats exposure) rather than trying to report everything.
- **Every severity maps from a real state.** Early stages are `NOTICE`, so they show up in text without making the scanner look alarming.
- **Two translation keys per message**, one for `detailed` and one without numbers.
- **Low values return `null`**, so trivial readings don't clutter the result.

### Matching lang entries

Your translation keys belong in **your** mod's lang file. For the example above, `en_us.json` would contain something along these lines:

```json
{
  "scanner.pathogenesis.infected": "Pathogen: %s (%s%%)",
  "scanner.pathogenesis.infected_no_time": "Pathogen: %s",
  "scanner.pathogenesis.stage.exposed": "Exposed",
  "scanner.pathogenesis.stage.incubating": "Incubating",
  "scanner.pathogenesis.stage.symptomatic": "Symptomatic",
  "scanner.pathogenesis.stage.terminal": "Terminal",

  "scanner.pathogenesis.exposure": "Spore exposure: %s (%s)",
  "scanner.pathogenesis.exposure_no_value": "Spore exposure: %s",
  "scanner.pathogenesis.exposure.low": "Low",
  "scanner.pathogenesis.exposure.moderate": "Moderate",
  "scanner.pathogenesis.exposure.high": "High",
  "scanner.pathogenesis.exposure.extreme": "Extreme"
}
```

Remember to escape a literal percent sign as `%%` in translation strings.

---

## Best practices

- **Return `null` when there's nothing to report.** Don't return a "clear" reading; the scanner already handles the all-clear message.
- **Keep providers cheap.** They run on the server thread at the moment the scan completes. Read cached state; avoid world searches, chunk loads, or heavy computation.
- **Never throw.** Exceptions are not caught by the scanner. A provider that throws will abort the scan for that player, so guard against missing or malformed data and return `null` instead.
- **Don't mutate anything.** A scan is a read. Don't advance infections, cure, damage, or change state from inside a provider.
- **Honor `detailed`.** Server owners disable precise output on purpose, usually to keep infection timing a mystery. Only show numbers when `detailed` is `true`.
- **Don't add the target's name.** The scanner prefixes it for you.
- **Use translatable components.** The message is built on the server and sent to the client, so use `Component.translatable` with keys from your own lang file rather than literal English text.
- **Handle self-scans.** `target` can be the scanning player. Make sure your lookup works for players, not just mobs.
- **Register once.** Calling `register` twice will produce duplicate lines in every scan.

---

## FAQ

**Can I add more than one line?**
Each provider contributes at most one `ScanReading`. If you genuinely track two unrelated systems, you can register two providers, but most mods are better served by picking the single most important finding.

**Can I control where my line appears?**
No. Readings appear in registration order after Ovomorphosis's own infection result. There is no priority system.

**Why didn't my reading show up even though my provider returned one?**
Check whether Gigeresque or AvP is installed. If either of those mods' compat layers recognises an infection on the target, its result replaces the whole scan and providers are skipped. Also confirm the scan didn't end with *target lost* (target died or moved more than 8 blocks away during the charge).

**Can I build my own scanning item on top of this?**
Yes. Call `InfectionScanners.collect(target, player, detailed)` from your own item or block and display the returned readings however you like. Each reading's `severity().color`, `.pitch`, and `.model` give you the same styling hints Ovomorphosis uses.
