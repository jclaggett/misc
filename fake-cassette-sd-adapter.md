# Fake Cassette Tape with Micro SD Card (Cassette Adapter)

## Concept

Modify a dead cassette shell so it plays digital audio files through a standard cassette player's magnetic playback head, impersonating real magnetic tape.

## Component Layout

- Empty/dead cassette shell as the housing
- Micro SD card + SD card reader module
- Microcontroller (e.g., ESP32 or small ARM MCU) to read audio files from the card
- Digital-to-analog converter (DAC) or PWM output stage
- Op-amp to condition the signal to line level
- Small coil positioned precisely at the playback head gap to generate a magnetic field the head reads via electromagnetic induction
- Optional pinch roller to engage the player's capstan for speed synchronization
- Small lithium battery for onboard power (the player's head contacts supply no usable power)
- Mounting hardware to hold the coil aligned within microns of where the head expects tape

## How It Works

1. The player's capstan spins (or an internal mechanism maintains speed)
2. The microcontroller reads WAV or MP3 files from the micro SD card
3. The DAC converts digital audio to an analog waveform
4. The op-amp amplifies it to the correct level
5. The coil at the head gap produces a magnetic field the player's head picks up through induction, exactly as it would from real tape
6. The player's existing preamp and equalization process it as normal tape audio

## Key Challenges

- Mechanical alignment of the coil to the head gap within microns
- Reliable onboard power (battery required)
- Matching signal amplitude and frequency response
- Preventing mechanical rattle inside the shell
- Consistent tape speed emulation
