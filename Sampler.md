# Sampler

Sampler

``` swift
public class Sampler: Node 
```

## Inheritance

`Node`

## Initializers

### `init()`

Initialize without any descriptors

``` swift
public init() 
```

### `init(sfzURL:)`

``` swift
public init(sfzURL: URL) 
```

## Properties

### `connections`

Connected nodes

``` swift
public var connections: [Node] 
```

### `avAudioNode`

Underlying AVAudioNode

``` swift
public var avAudioNode: AVAudioNode 
```

### `masterVolumeDef`

Specification details for master volume

``` swift
public static let masterVolumeDef 
```

### `masterVolume`

Master Volume (fraction)

``` swift
@Parameter(masterVolumeDef) public var masterVolume: AUValue
```

### `pitchBendDef`

Specification details for pitchBend

``` swift
public static let pitchBendDef 
```

### `pitchBend`

Pitch offset (semitones)

``` swift
@Parameter(pitchBendDef) public var pitchBend: AUValue
```

### `vibratoDepthDef`

Specification details for vibratoDepth

``` swift
public static let vibratoDepthDef 
```

### `vibratoDepth`

Vibrato amount (semitones)

``` swift
@Parameter(vibratoDepthDef) public var vibratoDepth: AUValue
```

### `vibratoFrequencyDef`

Specification details for vibratoFrequency

``` swift
public static let vibratoFrequencyDef 
```

### `vibratoFrequency`

Vibrato speed (hz)

``` swift
@Parameter(vibratoFrequencyDef) public var vibratoFrequency: AUValue
```

### `voiceVibratoDepthDef`

Specification details for voiceVibratoDepth

``` swift
public static let voiceVibratoDepthDef 
```

### `voiceVibratoDepth`

Voice Vibrato amount (semitones)

``` swift
@Parameter(voiceVibratoDepthDef) public var voiceVibratoDepth: AUValue
```

### `voiceVibratoFrequencyDef`

Specification details for voiceVibratoFrequency

``` swift
public static let voiceVibratoFrequencyDef 
```

### `voiceVibratoFrequency`

Voice Vibrato speed (Hz)

``` swift
@Parameter(voiceVibratoFrequencyDef) public var voiceVibratoFrequency: AUValue
```

### `filterCutoffDef`

Specification details for filterCutoff

``` swift
public static let filterCutoffDef 
```

### `filterCutoff`

Filter cutoff (harmonic ratio)

``` swift
@Parameter(filterCutoffDef) public var filterCutoff: AUValue
```

### `filterStrengthDef`

Specification details for filterStrength

``` swift
public static let filterStrengthDef 
```

### `filterStrength`

filterStrength

``` swift
@Parameter(filterStrengthDef) public var filterStrength: AUValue
```

### `filterResonanceDef`

Specification details for filterResonance

``` swift
public static let filterResonanceDef 
```

### `filterResonance`

Filter resonance (dB)

``` swift
@Parameter(filterResonanceDef) public var filterResonance: AUValue
```

### `glideRateDef`

Specification details for glideRate

``` swift
public static let glideRateDef 
```

### `glideRate`

Glide rate (seconds per octave)

``` swift
@Parameter(glideRateDef) public var glideRate: AUValue
```

### `attackDurationDef`

Specification details for attackDuration

``` swift
public static let attackDurationDef 
```

### `attackDuration`

Amplitude attack duration (seconds)

``` swift
@Parameter(attackDurationDef) public var attackDuration: AUValue
```

### `holdDurationDef`

Specification details for holdDuration

``` swift
public static let holdDurationDef 
```

### `holdDuration`

Amplitude hold duration (seconds)

``` swift
@Parameter(holdDurationDef) public var holdDuration: AUValue
```

### `decayDurationDef`

Specification details for decayDuration

``` swift
public static let decayDurationDef 
```

### `decayDuration`

Amplitude decay duration (seconds)

``` swift
@Parameter(decayDurationDef) public var decayDuration: AUValue
```

### `sustainLevelDef`

Specification details for sustainLevel

``` swift
public static let sustainLevelDef 
```

### `sustainLevel`

Amplitude sustain level (fraction)

``` swift
@Parameter(sustainLevelDef) public var sustainLevel: AUValue
```

### `releaseDurationDef`

Specification details for releaseDuration

``` swift
public static let releaseDurationDef 
```

### `releaseDuration`

Amplitude release duration (seconds)

``` swift
@Parameter(releaseDurationDef) public var releaseDuration: AUValue
```

### `filterAttackDurationDef`

Specification details for filterAttackDuration

``` swift
public static let filterAttackDurationDef 
```

### `filterAttackDuration`

Filter Amplitude attack duration (seconds)

``` swift
@Parameter(filterAttackDurationDef) public var filterAttackDuration: AUValue
```

### `filterDecayDurationDef`

Specification details for filterDecayDuration

``` swift
public static let filterDecayDurationDef 
```

### `filterDecayDuration`

Filter Amplitude decay duration (seconds)

``` swift
@Parameter(filterDecayDurationDef) public var filterDecayDuration: AUValue
```

### `filterSustainLevelDef`

Specification details for filterSustainLevel

``` swift
public static let filterSustainLevelDef 
```

### `filterSustainLevel`

Filter Amplitude sustain level (fraction)

``` swift
@Parameter(filterSustainLevelDef) public var filterSustainLevel: AUValue
```

### `filterReleaseDurationDef`

Specification details for filterReleaseDuration

``` swift
public static let filterReleaseDurationDef 
```

### `filterReleaseDuration`

Filter Amplitude release duration (seconds)

``` swift
@Parameter(filterReleaseDurationDef) public var filterReleaseDuration: AUValue
```

### `pitchAttackDurationDef`

Specification details for pitchAttackDuration

``` swift
public static let pitchAttackDurationDef 
```

### `pitchAttackDuration`

Pitch Amplitude attack duration (seconds)

``` swift
@Parameter(pitchAttackDurationDef) public var pitchAttackDuration: AUValue
```

### `pitchDecayDurationDef`

Specification details for pitchDecayDuration

``` swift
public static let pitchDecayDurationDef 
```

### `pitchDecayDuration`

Pitch Amplitude decay duration (seconds)

``` swift
@Parameter(pitchDecayDurationDef) public var pitchDecayDuration: AUValue
```

### `pitchSustainLevelDef`

Specification details for pitchSustainLevel

``` swift
public static let pitchSustainLevelDef 
```

### `pitchSustainLevel`

Pitch Amplitude sustain level (fraction)

``` swift
@Parameter(pitchSustainLevelDef) public var pitchSustainLevel: AUValue
```

### `pitchReleaseDurationDef`

Specification details for pitchReleaseDuration

``` swift
public static let pitchReleaseDurationDef 
```

### `pitchReleaseDuration`

Pitch Amplitude release duration (seconds)

``` swift
@Parameter(pitchReleaseDurationDef) public var pitchReleaseDuration: AUValue
```

### `pitchADSRSemitonesDef`

Specification details for pitchADSRSemitones

``` swift
public static let pitchADSRSemitonesDef 
```

### `pitchADSRSemitones`

Pitch EG Amount duration (semitones)

``` swift
@Parameter(pitchADSRSemitonesDef) public var pitchADSRSemitones: AUValue
```

### `restartVoiceLFODef`

Specification details for restartVoiceLFO

``` swift
public static let restartVoiceLFODef 
```

### `restartVoiceLFO`

Voice LFO restart (boolean, 0.0 for false or 1.0 for true) - resets the phase of each voice lfo on keydown

``` swift
@Parameter(restartVoiceLFODef) public var restartVoiceLFO: AUValue
```

### `filterEnableDef`

Specification details for filterEnable

``` swift
public static let filterEnableDef 
```

### `filterEnable`

Enale Filter Flag

``` swift
@Parameter(filterEnableDef) public var filterEnable: AUValue
```

### `loopThruReleaseDef`

Specification details for loopThruRelease

``` swift
public static let loopThruReleaseDef 
```

### `loopThruRelease`

Loop Thru Release (boolean, 0.0 for false or 1.0 for true)

``` swift
@Parameter(loopThruReleaseDef) public var loopThruRelease: AUValue
```

### `isMonophonicDef`

Specification details for isMonophonic

``` swift
public static let isMonophonicDef 
```

### `isMonophonic`

isMonophonic (boolean, 0.0 for false or 1.0 for true)

``` swift
@Parameter(isMonophonicDef) public var isMonophonic: AUValue
```

### `isLegatoDef`

Specification details for isLegato

``` swift
public static let isLegatoDef 
```

### `isLegato`

isLegato (boolean, 0.0 for false or 1.0 for true)

``` swift
@Parameter(isLegatoDef) public var isLegato: AUValue
```

### `keyTrackingFractionDef`

Specification details for keyTrackingFraction

``` swift
public static let keyTrackingFractionDef 
```

### `keyTrackingFraction`

keyTrackingFraction (-2.0 to +2.0, normal range 0.0 to 1.0)

``` swift
@Parameter(keyTrackingFractionDef) public var keyTrackingFraction: AUValue
```

### `filterEnvelopeVelocityScalingDef`

Specification details for filterEnvelopeVelocityScaling

``` swift
public static let filterEnvelopeVelocityScalingDef 
```

### `filterEnvelopeVelocityScaling`

filterEnvelopeVelocityScaling (fraction 0.0 to 1.0)

``` swift
@Parameter(filterEnvelopeVelocityScalingDef) public var filterEnvelopeVelocityScaling: AUValue
```

## Methods

### `loadSFZ(url:)`

``` swift
public func loadSFZ(url: URL) 
```

### `load(avAudioFile:)`

``` swift
public func load(avAudioFile: AVAudioFile) 
```

### `update(data:)`

``` swift
public func update(data: SamplerData) 
```

### `play(noteNumber:velocity:channel:)`

Play the sampler

``` swift
public func play(noteNumber: MIDINoteNumber,
                     velocity: MIDIVelocity,
                     channel: MIDIChannel = 0) 
```

#### Parameters

  - noteNumber: MIDI Note Number
  - velocity: Velocity of the note
  - channel: MIDI Channel

### `stop(noteNumber:channel:)`

Stop the sampler playback of a specific note

``` swift
public func stop(noteNumber: MIDINoteNumber, channel: MIDIChannel = 0) 
```

#### Parameters

  - noteNumber: MIDI Note number

### `silence()`

Silence all notes immediately.

``` swift
public func silence() 
```

### `sustainPedal(pedalDown:)`

Activate the sustain pedal

``` swift
public func sustainPedal(pedalDown: Bool) 
```

#### Parameters

  - pedalDown: Whether the pedal is down (activated)
