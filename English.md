English VrBet is a modified form of ARPABET created with three goals in mind: 

### 1. To create a universal standardized transcription for the spoken English language.

ARPABET was originally developed to transcribe the English spoken at the time and place it was created, which was a 1970s General American accent. This frequently causes issues when trying to transcribe non-American speakers due to different phonemic shifts and mergers across dialects. For example, ARPABET does not distinguish the vowel /ɒ/, as the majority of American accents contextually merge the sound into /ɑ/ and /ɔ/.

Standard British English distinguishes three vowels:  
/ɒ/ as in "bother"  
/ɑː/ as in "father"  
/ɔː/ as in "author"  

However, in 1970s General American, the vowels /ɒ/ and /ɑː/ have merged into /ɑ/, causing "bother" and "father" to have the same vowel sound.  
Additionally, many contemporary American English speakers merge /ɔː/ as in "caught" with /ɑ/ as in "cot". This means what was once three distinct vowel sounds are now all realized as only one vowel for many Americans. Since the ARPABET standard has not been updated to reflect the sound changes that have occurred in the past five decades of spoken American English, the tools and materials created using it often invoking more dated, archaic pronunciation.

### 2. To create an updated format more suited to modern voice synthesis technology. 

ARPABET was limited to the constraints of methods of the 1970s, which not only caused it to be specialized for only a specific variety of English, but also it is not optimized for the capabilities of modern AI-based synthesis. ARPABET was developed when concatenative methods were used for speech synthesis, which would produce very robotic vocals. As machine learning technology progressed, the development of more realistic synthesized voices became possible. In the advent of modern voice synthesis, the standard in which the English is phonemically transcribed is still decades old and not optimized to provide sufficient information for AI-based learning.

VrBet introduces the transcription of word and syllable boundaries to provide additional context for AI to consistently discern allophonic variation.
For example, the phrases "pea stripe", "peace tripe", "pieced ripe" contain the same sequence of phonemes /piːstraɪp/.
However, due to each consonant in the sequence /str/ changing between the coda and onset position of the two words, the pronunciations by most English speakers are typically different for each phrase.

The typical allophonic realization of each phrase is as follows:  
"pea stripe" → /piː.straɪp/ → [pʰiː.ʃt̠ɹ̠aɪp]  
"peace tripe" → /piːs.traɪp/ → [pʰiːs.t̠ʰɹ̠aɪp]  
"pieced ripe" → /piːst.raɪp/ → [pʰiːst.ɹ̠aɪp]  

With VrBet, the broad phonemes are transcribed as {P IY1 S T R AY1 P}, which is identical to ARPABET. However, with the implementation of positional markers, VrBet is able to distinguish each of the three phrases.  
"pea stripe" → {P1 IY1 S1 T1 R1 AY1 P3}
"peace tripe" → {P1 IY1 S3 T1 R1 AY1 P3}
"pieced ripe" → {P1 IY1 S3 T3 R1 AY1 P3}


### 3. To create a system that is more legible and easier to understand by the general public.



