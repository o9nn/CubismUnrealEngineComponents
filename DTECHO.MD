# DTECHO.MD - Deep Tree Echo Avatar Project Integration Guide

## Live2D Cubism SDK for Unreal Engine - Avatar Relevance Analysis

This repository contains the **Cubism Unreal Engine Components** - a production-ready framework for bringing 2D animated characters (Live2D Cubism models) into Unreal Engine 5. This is highly relevant to the **Deep Tree Echo UE Avatar Project** as it provides:

- Real-time 2D avatar rendering with expressive animation
- Voice-driven lip synchronization
- Autonomous behaviors (eye blinks, physics-based motion)
- Gaze targeting and user tracking
- Runtime avatar instantiation

---

## Avatar-Critical Features

### Voice Integration: Lip Sync System

**Component**: `UCubismLipSyncComponent`
**Location**: `Source/Live2DCubismFramework/Public/Effects/CubismLipSyncComponent.h`

```cpp
// Feed audio amplitude for real-time lip sync
void SetAudioValue(float Value);  // 0.0 - 1.0 amplitude

// Auto mode pulls from USoundWave audio sources
// Manual mode allows direct control from speech synthesis/TTS output
```

**Echo Integration Points**:
- Connect to audio output from speech synthesis
- Feed real-time amplitude envelope for responsive mouth animation
- Additive blending creates natural layering with expressions

---

### Presence & Attention: Eye System

**Component**: `UCubismEyeBlinkComponent`
**Location**: `Source/Live2DCubismFramework/Public/Effects/CubismEyeBlinkComponent.h`

Provides autonomous, natural blinking:
- Configurable mean interval and randomization
- Phase states: Idle -> Closing -> Closed -> Opening
- Manual override for expressive control (winks, prolonged eye contact)

**Component**: `UCubismLookAtComponent`
**Location**: `Source/Live2DCubismFramework/Public/Effects/CubismLookAtComponent.h`

Gaze targeting system:
- Track camera, world positions, or specific actors
- Raycast-based targeting for natural look-at behavior
- Creates sense of presence and attention

**Echo Integration Points**:
- Target user camera for VTuber-style engagement
- Dynamic gaze shifting for conversational presence
- Combine with attention system for contextual awareness

---

### Emotional Expression System

**Component**: `UCubismExpressionComponent`
**Location**: `Source/Live2DCubismFramework/Public/Effects/CubismExpressionComponent.h`

Expression blending for emotional states:
- Load expression presets from .exp3.json files
- Blend between expressions smoothly
- Layer with other animations

**Component**: `UCubismMotionComponent`
**Location**: `Source/Live2DCubismFramework/Public/Motion/CubismMotionComponent.h`

Animation playback system:
- Priority queue (Idle, Normal, Force)
- Motion blending with fade in/out
- Playback speed control
- Completion callbacks via delegates

**Echo Integration Points**:
- Map sentiment analysis to expression presets
- Trigger gesture motions from conversation context
- Layer idle animations with reactive expressions

---

### Physical Presence: Physics Simulation

**Component**: `UCubismPhysicsComponent`
**Location**: `Source/Live2DCubismFramework/Public/Physics/CubismPhysicsComponent.h`

Secondary motion physics:
- Hair, clothing, accessories respond to movement
- Gravity and wind vector controls
- Adds liveliness without manual animation

**Echo Integration Points**:
- Subtle physics for always-present "aliveness"
- Environmental response (wind during outdoor contexts)
- Movement inertia for dynamic feel

---

### Runtime Avatar Management

**Blueprint Library**: `ULive2DCubismFrameworkBPLibrary::SpawnCubismModel()`

Dynamic avatar instantiation:
- Spawn models at runtime from assets
- Switch between avatar variants
- RenderTarget support for avatar previews/HUD display

**Echo Integration Points**:
- Dynamic avatar loading for multi-persona support
- Avatar customization previews
- Picture-in-picture avatar rendering

---

## Architecture Overview for Echo Integration

```
┌─────────────────────────────────────────────────────────────┐
│                    DEEP TREE ECHO SYSTEM                    │
├─────────────────────────────────────────────────────────────┤
│  Audio Pipeline          │  Context Engine                  │
│  ┌───────────────┐       │  ┌─────────────────────┐         │
│  │ Speech Output │───────┼──│ Sentiment Analysis  │         │
│  │ (TTS/Voice)   │       │  │ Attention Tracking  │         │
│  └───────┬───────┘       │  │ Conversation State  │         │
│          │               │  └──────────┬──────────┘         │
└──────────┼───────────────┼─────────────┼────────────────────┘
           │               │             │
           ▼               ▼             ▼
┌─────────────────────────────────────────────────────────────┐
│              CUBISM AVATAR INTEGRATION LAYER                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │ LipSyncComponent│  │ LookAtComponent │  │ Expression  │ │
│  │ ← Audio Amp     │  │ ← Gaze Target   │  │ ← Sentiment │ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
│                                                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │ EyeBlinkComponent│ │ MotionComponent │  │ Physics     │ │
│  │ ← Auto/Manual   │  │ ← Gestures      │  │ ← Ambient   │ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐│
│  │              UCubismModelComponent                      ││
│  │              (Central Avatar Hub)                       ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    UNREAL ENGINE 5 RENDERING                │
│           (Materials, Shaders, RenderTargets)               │
└─────────────────────────────────────────────────────────────┘
```

---

## Quick Start: Echo Avatar Setup

### 1. Model Component Setup

```cpp
// Core avatar actor components
UPROPERTY() UCubismModelComponent* AvatarModel;
UPROPERTY() UCubismLipSyncComponent* LipSync;
UPROPERTY() UCubismEyeBlinkComponent* EyeBlink;
UPROPERTY() UCubismLookAtComponent* LookAt;
UPROPERTY() UCubismExpressionComponent* Expression;
UPROPERTY() UCubismPhysicsComponent* Physics;
UPROPERTY() UCubismMotionComponent* Motion;
```

### 2. Voice-Driven Animation

```cpp
// Feed audio amplitude from Echo's speech output
void OnSpeechAmplitude(float Amplitude)
{
    LipSync->SetAudioValue(Amplitude);
}
```

### 3. Sentiment-Driven Expressions

```cpp
// Map Echo's sentiment to avatar expressions
void OnSentimentUpdate(EEchoSentiment Sentiment)
{
    switch(Sentiment)
    {
        case EEchoSentiment::Happy:
            Expression->PlayExpression(HappyExpAsset);
            break;
        case EEchoSentiment::Thoughtful:
            Expression->PlayExpression(ThinkingExpAsset);
            break;
        // ...
    }
}
```

### 4. Attention Tracking

```cpp
// Track user camera for engaged presence
void UpdateGaze(AActor* UserCamera)
{
    LookAt->SetTargetActor(UserCamera);
}
```

---

## Key Files for Echo Development

| Purpose | File Location |
|---------|---------------|
| Lip Sync | `Source/Live2DCubismFramework/Public/Effects/CubismLipSyncComponent.h` |
| Eye Blink | `Source/Live2DCubismFramework/Public/Effects/CubismEyeBlinkComponent.h` |
| Look At | `Source/Live2DCubismFramework/Public/Effects/CubismLookAtComponent.h` |
| Expressions | `Source/Live2DCubismFramework/Public/Effects/CubismExpressionComponent.h` |
| Motion | `Source/Live2DCubismFramework/Public/Motion/CubismMotionComponent.h` |
| Physics | `Source/Live2DCubismFramework/Public/Physics/CubismPhysicsComponent.h` |
| Model Core | `Source/Live2DCubismFramework/Public/Model/CubismModelComponent.h` |
| Runtime Spawn | `Source/Live2DCubismFramework/Public/Live2DCubismFrameworkBPLibrary.h` |

---

## Sample Scenes for Reference

Located in `Content/Samples/`:
- **LookAt/** - Gaze targeting implementation
- **Motion/** - Animation playback patterns
- **Expression/** - Expression switching
- **HUD/** - RenderTarget avatar display

---

## Why Live2D for Echo's Avatar

1. **Expressiveness**: 2D animation allows exaggerated, stylized expressions that feel more emotive than realistic 3D
2. **Performance**: Lightweight rendering compared to 3D character systems
3. **Artist Accessibility**: Large ecosystem of Live2D artists and existing models
4. **VTuber Heritage**: Battle-tested for real-time streaming avatar use cases
5. **UE5 Integration**: First-party SDK with full Blueprint support

---

## Future Considerations

- **Multi-avatar scenes**: SpawnCubismModel() enables runtime avatar switching
- **Avatar customization**: Parameter manipulation for appearance variations
- **HUD overlays**: RenderTarget support for PiP avatar display
- **Streaming integration**: Proven in VTuber/streaming contexts

---

*This SDK provides the animation and rendering foundation. Echo's intelligence brings it to life.*
