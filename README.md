# Voices of the security course

The recorded narration of the animations in [security](https://github.com/jk-boot-up/security). The pages play it from here, so that the course itself
stays small. Amy is the voice `en_US-amy-medium` of [Piper](https://huggingface.co/rhasspy/piper-voices).

Each file in `amy/` is one text, and its name is made from the words. To add new recordings, run this in the course, and push this repository:

```bash
tools/videokit/videokit.sh publish ../security-voices
```
