# CLAUDE.MD - AI Assistant Guide for Cubism Unreal Engine Components

## Project Overview

**CubismUnrealEngineComponents** is the open-source C++ plugin for integrating **Live2D Cubism 5** 2D character models into Unreal Engine 5 projects. This is part of the official Live2D Cubism SDK for Unreal Engine.

- **Current Version**: 5-r.1-beta.1
- **Supported UE Versions**: 5.3, 5.4, 5.5
- **License**: Live2D Open Software License (see LICENSE.md)

## Quick Reference

### Build Commands

```bash
# Standard UE plugin - build via Unreal Build Tool
# Place in Plugins/ folder of your UE C++ project
```

### Key Directories

| Directory | Purpose |
|-----------|---------|
| `Source/Live2DCubismFramework/` | Core runtime framework (main module) |
| `Source/Live2DCubismFrameworkEditor/` | Editor tools and extensions |
| `Source/Live2DCubismFrameworkImporter/` | Asset importers for Cubism JSON files |
| `Source/ThirdParty/Live2DCubismCore/` | Native Cubism Core library binaries |
| `Shaders/Private/` | Custom rendering shaders (.usf) |
| `Content/Materials/` | Pre-made blend mode materials |
| `Content/Samples/` | Example scenes and demo models |

## Architecture

### Core Component Hierarchy

```
UCubismModelComponent (Central Hub)
├── UCubismDrawableComponent[] - Visual mesh parts
├── UCubismParameterComponent[] - Animation parameters
├── UCubismPartComponent[] - Logical part groups
└── Child Effect Components:
    ├── UCubismMotionComponent - Motion/animation playback
    ├── UCubismExpressionComponent - Facial expressions
    ├── UCubismEyeBlinkComponent - Automatic eye blinking
    ├── UCubismLipSyncComponent - Audio-reactive lip sync
    ├── UCubismLookAtComponent - Gaze targeting
    ├── UCubismPhysicsComponent - Physics simulation
    ├── UCubismPoseComponent - Pose switching
    └── UCubismRendererComponent - Render management
```

### Update Execution Order

Components update in priority order (lower = earlier):
- 100-199: Motion, Raycast
- 200-299: Pose
- 300-599: Expressions, Eye Blink, Lip Sync
- 600-899: Physics
- 900: Model evaluation
- 1000: Rendering

## Key APIs

### Blueprint Functions

```cpp
// Spawn a model at runtime
ULive2DCubismFrameworkBPLibrary::SpawnCubismModel()

// UCubismModelComponent key methods
GetParameter(FString Name) -> UCubismParameterComponent*
GetPart(FString Name) -> UCubismPartComponent*
GetDrawable(FString Name) -> UCubismDrawableComponent*
```

### Parameter Blend Modes

- `Overwrite` - Replace parameter value
- `Additive` - Add to current value
- `Multiplicative` - Multiply current value

### Motion Priority Levels

- `None` - No priority
- `Idle` - Background idle animations
- `Normal` - Standard animations
- `Force` - Override all other motions

## Asset Types

| Cubism File | UE Asset Class |
|-------------|----------------|
| `.moc3` | `UCubismMoc3` |
| `model3.json` | `UCubismModel3Json` |
| `motion3.json` | Motion data |
| `exp3.json` | Expression data |
| `physics3.json` | Physics data |
| `pose3.json` | Pose data |

## Coding Standards

- Follow [Unreal Engine Coding Standard](https://dev.epicgames.com/documentation/en-us/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine)
- All public APIs use UPROPERTY/UFUNCTION macros for Blueprint exposure
- Components use ICubismUpdatableInterface for update ordering

## Common Tasks

### Adding a Cubism Model to Scene

1. Import model3.json and textures into Content Browser
2. Drag UCubismModelComponent onto Actor
3. Assign Model3Json asset to component
4. Add desired effect components (Motion, Physics, etc.)

### Enabling Lip Sync

1. Add UCubismLipSyncComponent to model actor
2. Configure target parameter IDs (mouth open parameters)
3. Feed audio amplitude via SetAudioValue() or use auto mode with USoundWave

### Enabling Physics

1. Add UCubismPhysicsComponent to model actor
2. Assign physics3.json asset
3. Configure Gravity and Wind vectors as needed

## Debugging

- Sample scenes in `Content/Samples/` demonstrate all features
- UCubismUpdateControllerComponent manages deterministic update order
- Check Cubism Core version compatibility via UCubismMoc3 APIs

## External Resources

- [Official Manual](https://docs.live2d.com/en/cubism-sdk-manual/cubism-sdk-for-unreal-engine/)
- [Live2D Creators Forum](https://community.live2d.com/)
- [SDK Download](https://www.live2d.com/en/sdk/download/unrealengine/)
