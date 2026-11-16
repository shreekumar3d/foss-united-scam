
This project will generate a video of a scam being run by the Directors, CEO and Staff of FOSS United Foundation.

This documents just one part of the scam. It's a trailer. Or Part 1 so to speak. The "CSR-1" scam run by "Satta" Sai Rahul Poruri, CEO and Director of FOSS United and his sidekicks.

The complete video must be generated using ffmpeg. script-actual.ods is a split of the entire video. Each column has the following meaning:

  * The video is a sequence of scenes, each identified by a unique "Scene ID"
  * "Video content" describes what is shown on the screen. If provided, this may be overlaid with the content mentioned in "On screen graphics"
  * "references" and "extras" columns are extra reference material
  * the "dialogue" column is what the narrator (me) will be speaking in the video

I will be providing a video/audio segment (video or audio-only file) for each of the scene IDs. This will include the "dialogue" part. Note that most of the dialogue is in english, but there are significant parts in Hindi, and Kannada as well. A very short segment of Malayalam too. Note that if there is an audio segment, it will be played with the the graphics. If it is a video segment if will play almost full screen, with overlaid graphics as mentioned. Any exceptions will be provided in the "On screen graphics" column. Audio and video will be recorded from my mobile. I guess this is required to ensure consistency of audio level and quality. Also, whatever clips I provide (audio/video), please do not clip them - no processing needs to be done on them - including suppressing silence. (Haven't thought about noise reduction yet). Input audio/video files will be in media/scenes/<scene-id>/

Rerendering a full video is a lot of work. My idea is that each scene will be rendered as a separate video file. If I change a scene, only that segment needs to be regenerated. Generating a complete video file is a simpler matter of concatenating the videos. To save time, and eliminate glitches, this must not involve transcoding. Uncompressed audio should be fine in the intermediate scene outputs. All the scenes must be generated with the same code and properties. I only need support for hard cuts.  The final combined output must have the audio level normalized.

Here is how I intend to do the videos:

  * generate a makefile, which supports targets <scene-ID> and "<scene-ID>-play". The "play" target will just print the name of the video for that scene and play the video using VLC player.
  * The default target of the makefile (invoked just as "make") must generate the entire video.
  * if I change script-actual.ods significantly, then regenerate the makefiles and any scripts. I will request this specifically when required.

The idea is to release the video on LinkedIn first, but also on YouTube at the same time.

The video will have no subtitles (even to make it LinkedIn friendly).  I can add a scene to ask the viewer to turn ON the audio, in the beginning, if required.

No need to do anything now with all this, ask me more questions.

