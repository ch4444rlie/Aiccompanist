# AIccompanist

**Work in Progress** - An experimental AI-powered music transcription tool for generating sheet music and piano accompaniments from audio files.

> **Note**: This project is in active development. Features may be incomplete, and results may vary depending on audio quality and musical complexity. Contributions and feedback are welcome as we work toward a stable release.

## About

AIccompanist is an open-source project aimed at democratizing music transcription by leveraging state-of-the-art machine learning models. The goal is to provide a free alternative to expensive transcription services by automatically extracting melodies, harmonies, and chord progressions from audio files.

## Current Features

- **Source Separation**: Isolates vocals, bass, drums, and other instruments using Hybrid Demucs
- **Melody Extraction**: Converts audio to MIDI notes using basic-pitch AI model  
- **Chord Detection**: Analyzes harmonic content to identify chord progressions (basic implementation)
- **Sheet Music Generation**: Creates notation in MusicXML and MIDI formats
- **Piano Arrangements**: Generates two-handed piano accompaniments
- **File Organization**: Automatic input/output directory management

## Known Limitations

- **Audio Format Support**: Currently limited to MP3 files
- **Chord Recognition**: Basic major chord detection only (minor, 7th, and complex chords in development)
- **Timing Accuracy**: Rhythm quantization needs improvement
- **Key Detection**: Currently assumes C major (automatic key detection planned)
- **Performance**: Processing can be slow on CPU-only systems
- **Results Quality**: Varies significantly based on source material complexity

---

**Disclaimer**: This is experimental software. Results quality depends heavily on source material and may require manual editing. 
