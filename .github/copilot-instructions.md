# GitHub Copilot Instructions for Suppression (Continued) RimWorld Mod

## Mod Overview and Purpose

Suppression (Continued) is an update to the original Suppression mod by D A, adding new features and improving existing ones. The mod introduces suppression mechanics, which cause pawns to become suppressed if they take too much heavy fire. Suppressed pawns move slower, aim worse, and aim slower, making them easier targets. Over time, pawns recover from suppression when not taking fire.

## Key Features and Systems

- **Suppression Mechanics**: Pawns are affected by suppression when taking fire, which causes them to move slower, aim worse, and aim slower.
- **Hediff 'Suppressed'**: A new hediff is added to represent suppression, which collects suppression from bullet impacts and clears itself over time when not taking fire.
- **Translation Support**: The mod includes translations for French, Chinese, and Russian, thanks to the contributions of qux, Hellengi, and others.
- **Mood Affect**: Pawns with higher mood have a lower chance of getting suppressed.
- **Ranged Weapon Option**: The mod allows suppression to be applied only to pawns using a ranged weapon.
- **No HugsLib Requirement**: The legacy requirement for HugsLib has been removed.

## Coding Patterns and Conventions

- **C# Files**: The mod consists of several C# files that handle different aspects of the suppression mechanics.
  - **HarmonyPatches\Bullet_Impact.cs**: Contains the harmony patches for bullet impacts.
  - **Main.cs**: Contains the main entry point for the mod.
  - **SuppressionMod.cs**: Handles the mod's settings and settings window.
  - **SuppressionModSettings.cs**: Manages the mod's settings.
  - **SuppressionUtil.cs**: Contains utility functions for calculating impact severity and determining suppression effects.

- **XML Integration**: The mod uses XML files to define various game elements such as hediffs, effecters, and motes.
  - **About.xml**: Contains metadata about the mod, including its dependencies.
  - **TranslationTemplate\EffecterDef\Effecter_PawnSuppressed.xml**: Defines the visual effect for the suppressed state.
  - **TranslationTemplate\HediffDef\Hediffs_Global_Suppression.xml**: Defines the suppression hediff.
  - **TranslationTemplate\ThingDef\Mote_MetaStatus_Suppressed.xml**: Defines the mote for the suppressed status.

## Harmony Patching

Harmony patching is a common technique in RimWorld modding to modify the game's behavior without directly editing the game's source code. Suppression (Continued) uses harmony patches to modify the behavior of bullet impacts.

- **Bullet_Impact.cs**: Contains the `Prefix` method that is called before the original method when a bullet impacts a pawn. This method calculates the suppression severity and applies it to the pawn.

## Suggestions for Copilot

1. **XML File Creation and Management**: When creating or modifying XML files, Copilot can be used to generate the necessary XML tags and structure.
2. **Harmony Patching**: When implementing harmony patches, Copilot can be used to generate the basic structure of the patch, including the necessary method signatures and attributes.
3. **Utility Functions**: When implementing utility functions, Copilot can be used to generate boilerplate code and provide suggestions for common patterns and algorithms.

## Example Usage

### XML File Creation

To create a new XML file for a new hediff, you can use Copilot to generate the basic structure:

xml
<!-- HediffDef.xml -->
<HediffDef>
    <defName>Suppression</defName>
    <label>Suppressed</label>
    <description>A pawn is suppressed and moves slower, aiming worse, and aiming slower.</description>
    <stages>
        <li>
            <stageIndex>0</stageIndex>
            <label>Suppressed</label>
            <description>Moves slower, aiming worse, and aiming slower.</description>
            <severity>0.5</severity>
        </li>
    </stages>
</HediffDef>


### Harmony Patching

To create a harmony patch for modifying the behavior of bullet impacts, you can use Copilot to generate the basic structure:

csharp
using HarmonyLib;
using Verse;

[HarmonyPatch(typeof(Bullet), "Impact")]
public static class Bullet_Impact
{
    [HarmonyPrefix]
    public static bool Prefix(Bullet __instance, ref Thing hitThing)
    {
        if (hitThing is Pawn pawn)
        {
            // Calculate suppression severity
            float severity = SuppressionUtil.CalcImpactSeverity(__instance, pawn);

            // Apply suppression
            pawn.health.AddHediff(HediffDefOf.Suppression, null, severity);
        }

        return true;
    }
}


### Utility Functions

To create a utility function for calculating the suppression severity, you can use Copilot to generate the basic structure:

csharp
public static class SuppressionUtil
{
    public static float CalcImpactSeverity(Bullet bullet, Pawn pawn)
    {
        // Calculate suppression severity based on bullet type and pawn position
        float severity = /* ... */;

        return severity;
    }
}


By following these guidelines and using Copilot for code generation and suggestions, you can efficiently develop and maintain the Suppression (Continued) mod for RimWorld.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

