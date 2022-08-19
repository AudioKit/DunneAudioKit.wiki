# SamplerData

``` swift
public struct SamplerData 
```

## Nested Type Aliases

### `FileWithSampleDescriptor`

A type to hold file with its sample descriptor

``` swift
public typealias FileWithSampleDescriptor = (sampleDescriptor: SampleDescriptor, file: AVAudioFile)
```

## Initializers

### `init(sampleDescriptor:file:)`

Initialize this sampler node for one file. There are many parameters, change them after initialization

``` swift
public init(sampleDescriptor: SampleDescriptor, file: AVAudioFile) 
```

#### Parameters

  - sampleDescriptor: File describing how the audio file should be used
  - file: Audio file to use for sample

### `init(filesWithSampleDescriptors:)`

Initialize this sampler node with many files. There are many parameters, change them after initialization

``` swift
public init(filesWithSampleDescriptors: [FileWithSampleDescriptor]) 
```

#### Parameters

  - filesWSampleDescriptors: An array of sample descriptors and files

### `init(sfzURL:)`

Initialize this sampler node with an SFZ style file. There are many parameters, change them after initialization

``` swift
public init(sfzURL: URL) 
```

#### Parameters

  - sfzURL: URL of the SFZ sound font file

### `init(sfzPath:sfzFileName:)`

Initialize this sampler node with SFZ path and file name. There are many parameters, change them after initialization

``` swift
public init(sfzPath: String, sfzFileName: String) 
```

#### Parameters

  - sfzPath: Path to SFZ file
  - sfzFileName: Name of SFZ file

## Methods

### `loadSFZ(url:)`

Load an SFZ at the given location

``` swift
public func loadSFZ(url: URL) 
```

Parameters:

  - url: File url to the SFZ file

### `loadAudioFile(from:file:)`

``` swift
public func loadAudioFile(from sampleDescriptor: SampleDescriptor, file: AVAudioFile) 
```

### `loadAudioFile(file:rootNote:noteFrequency:loKey:hiKey:loVelocity:hiVelocity:startPoint:endPoint:loopEnabled:loopStartPoint:loopEndPoint:)`

``` swift
public func loadAudioFile(file: AVAudioFile,
                              rootNote: UInt8 = 48,
                              noteFrequency: Float = 440,
                              loKey: UInt8 = 0,
                              hiKey: UInt8 = 127,
                              loVelocity: UInt8 = 0,
                              hiVelocity: UInt8 = 127,
                              startPoint: Float = 0,
                              endPoint: Float? = nil,
                              loopEnabled: Bool = false,
                              loopStartPoint: Float = 0,
                              loopEndPoint: Float? = nil) 
```

### `loadRawSampleData(from:)`

Load data from sample descriptor

``` swift
public func loadRawSampleData(from sampleDataDescriptor: SampleDataDescriptor) 
```

#### Parameters

  - sampleDataDescriptor: Sample descriptor information

### `loadCompressedSampleFile(from:)`

Load data from compressed file

``` swift
public func loadCompressedSampleFile(from sampleFileDescriptor: SampleFileDescriptor) 
```

#### Parameters

  - sampleFileDescriptor: Sample descriptor information

### `buildKeyMap()`

``` swift
public func buildKeyMap() 
```

### `buildSimpleKeyMap()`

``` swift
public func buildSimpleKeyMap() 
```
