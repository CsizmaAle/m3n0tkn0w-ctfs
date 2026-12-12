---
title: "WolvCTF 2026 – Cancelled"
date: 2026-12-12 09:02:00 +0200
solved: 2026-11-22 08:01:00 +0200
categories: [Events, WolvCTF 2026]
tags: [steganography, audio, spectrogram, audacity, noise-cancellation, phase-inversion]
media_subpath: /assets/img/posts/
---

## **Challenge Information**
**Title:**  Cancelled  
**Category**:  steganography  
**Platform:**  WolvCTF  
**Difficulty:**  
**Tags:**  steganography, audio, spectrogram, Audacity, noise-cancellation, phase-inversion  
**Date solved:**  22/11/2026 (DD/MM/YYYY)  
**Challenge Description**:  band kid intensifies  
How does Active Noise Cancellation work? Why do the two files sound the same? How can you hide things in sound? These are the questions you must ask to decrypt the files and find the flag.  
**Files provided**:  wav1.wav, wav2.wav  

## **Environment and Tools** 
**Operating System**:  macOS  
**Tools/ Software**:  Audacity  
**Programming Languages (if any)**:  -  

## **Recognition Pattern**
- Two audio files that sound the same + a hint about Active Noise Cancellation => one is (mostly) the other inverted; invert one and mix them so the common audio cancels and the hidden part remains
- "how can you hide things in sound" => check the spectrogram view, the flag is drawn into the frequencies

## **Approach and Methodology**

### **Steps Taken**
Since i was provided two audio files, i decided to open them in audacity in a single editing file.

I played around with different combinations of inverted and mixed tracks till one clicked:

1. spectrogram on both files
2. effect -> invert on wav2
3. tracks -> mix -> mix and render to new track
4. on the mix -> effect -> volume and compression -> normalize
5. mix track → **Effect → Pitch and Tempo → Change Speed and Pitch** → **Speed Multiplier: 16**
6. spectrogram settings (Max Frequency 1000 Hz, so the low-frequency flag shows up clearly)
![Audacity spectrogram settings used to reveal the flag](Cancelled_1.png)

## **Solution and Flag Retrieval**
Final Exploit / Command Used: invert wav2, mix with wav1, normalize and speed up, then read the flag from the spectrogram  
![the flag drawn into the mixed track's spectrogram](Cancelled_2.png)

## **Lessons Learned**
- when two audio files "sound the same", one is often the phase-inverted twin of the other; mixing them cancels the shared audio and leaves whatever was hidden
- text hidden in audio usually shows up in the spectrogram, not by listening

## **References**
- Audacity (https://www.audacityteam.org)
- claude.ai (https://claude.ai)
- WolvCTF 2026 public challenges repo (https://github.com/WolvSec/WolvCTF-2026-Challenges-Public)
