# Project 1: Text-to-Video and Face Replacement

Generated a video with the Lightricks LTX-Video Distilled Space using the prompt
"A North Indian girl giving lecture with clear visible face", then replaced the
face with my own using FaceFusion running locally. No models were trained.

## Tools
- Text-to-video: https://huggingface.co/spaces/Lightricks/ltx-video-distilled
- Face swap: FaceFusion (https://github.com/facefusion/facefusion), run locally on macOS

## Steps
1. Generated the video in the Space with the prompt above.
2. Took a clear photo of my face.
3. Ran `python facefusion.py run`, then used my photo as source and the generated video as target.
4. Ran the swap and exported the result.

## Results
- Presentation video: LINK_HERE
- Final video: LINK_HERE

Note: the final video is an AI-generated face swap made for coursework.
