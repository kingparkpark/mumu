# Native dialogue dubbing

## Lock the dialogue ledger before you shoot

- Record every line as dry voice before you shoot any picture, and lock the real seconds each line takes.

- Set each picture length from the locked line seconds, and never assign seconds to make a total fit a target length.

- Split a line that cannot be spoken inside its segment, and never cram a long line into a short segment.

- Place each spoken line on a shot where the speaker faces the camera with a visible moving mouth.

- Reshoot the speaking shot when a line lands on a back to camera walk or a frozen frame.

## Generate dialogue natively and re-dub only what misreads

- Generate dialogue inside the video model first, so mouths move with the words.

- Build each voice clone from 10 to 15 seconds of clean dry voice for that character, and test synthesise the clone before you use it.

- Follow the verified MiniMax clone flow of file upload with purpose voice clone followed by voice clone, using the helper script at ~/workspace/well749_v9/clone_voice.py.

- Re-dub only lines that are genuinely misread or unclear, and lock each re-dub to the original mouth open seconds.

- Verify the finished film with transcription after resampling audio to 16kHz, and treat homophone mishearings as transcription errors.

- Do not splice in a re-dub for a line that only differs by a homophone.

## Keep dialogue spoken only and one voice at a time

- Write onomatopoeia and device sounds only on the sound bed, and never put them inside dialogue quotes.

- Keep only one voice sounding at a time, and remove a scripted interruption instead of letting two voices overlap.

- Pair each shouted command with its physical result in the same shot, so a call to retreat moves the camera and the actors away.

- Check that the action direction matches the line, and reshoot when the camera moves toward a threat the dialogue tells the cast to flee.

## Turn a flat parameter dub into performed speech

- Do not rely on a per line table of emotion, speed, volume and pitch alone, because that table records flat on MiniMax speech-2.8-hd.

- Rewrite each line as performance text with breath gaps, stumbles and repetitions before you record it.

- Split the performance text into short blocks, and set emotion, speed, volume and pitch separately for each block.

- Do not ask speech-2.8-hd for a whisper emotion, because that model does not support it.

- Split a Fish Audio free model line into separate takes when its feeling must change mid sentence, because one tag covers a whole line.

## Diagnose generated audio defects with a spectrogram and level by direct sound

- Pull a spectrogram before you re-shoot a generated audio defect, and read it before you change any prompt.

- Treat broadband vertical transients stamped on action beats as baked into the generated track, and stop re-prompting them away after they survive repeated re-shoots.

- Rebuild the sound bed from the cleanest material in the film, low pass it, loop it with cross fades, and re-verify it with a spectrogram.

- Deliver the single segment the user asked for on its own first, instead of reassembling the whole film.

- Level voices by direct voice level rather than integrated loudness, because reverb inflates integrated loudness while the direct voice stays quiet.

- Deliver the dry voice track separately, and keep the background bed low enough that it never buries a voice.

## Available connectors

- [MiniMax](~/workspace/custom-connectors/custom.minimax/CONNECTOR.md) for speech synthesis and the verified voice clone flow.

- [Fish Audio](~/workspace/custom-connectors/custom.fish-audio/CONNECTOR.md) for speech synthesis with bracket direction tags on the free model.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use the dialogue ledger for a film with no generated dialogue, and dub the recorded lines in post instead of cramming them into short segments.

- Keep the native take whenever it is clear, and treat a clone re-dub as a repair for single lines rather than a default pass over the whole film.

- Ask the user which line sounds wrong before you re-dub anything, so you repair only the lines they flagged.
