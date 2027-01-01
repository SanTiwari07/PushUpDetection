<p align="center">
  <img src="docs/images/banner.webp" width="100%" alt="Push-up Detection: counts your push-ups through a webcam.">
</p>

<h1 align="center">Push-up Counter</h1>

<p align="center">
  <strong>Your webcam counts the push-ups, so you can stop counting.</strong><br>
  It runs in the browser. There is nothing to install.
</p>

<p align="center">
  <a href="https://santiwari07.github.io/PushUpDetection/"><img src="https://img.shields.io/badge/Try_it_with_your_camera-c2410c?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Try it with your camera"></a>
</p>

Was that 17 or 18? Face your webcam, start, and the number goes up by itself.

## How it counts

<p align="center">
  <img src="docs/images/how-it-counts.webp" width="100%" alt="Three steps: head up, nose more than 90 pixels below the shoulder line, then back up, which adds one">
</p>

The page finds your nose, shoulders and wrists in every frame. Going down and coming back up counts as one. The gap between the two limits stops a small wobble from adding extra push-ups.

If it cannot see all five points clearly, it shows "Low confidence" and waits.

## Good to know

- **Face the camera.** Your head, shoulders and both hands need to be in the picture.
- **Distance matters.** The limits are in pixels, so very far away they are harder to reach.
- **It counts, it does not coach.** It cannot tell a good push-up from a bad one.
- **Your video stays with you.** The model runs on your own device.

It grew out of my [skeleton detection](https://github.com/SanTiwari07/SkeletonDetection) page.

## Built with

p5.js, ml5.js and PoseNet.

This project is finished and archived. Thank you for stopping by.

## Licence

© 2026 Sanskar Tiwari. All rights reserved. You may view this project, but you need my written permission to use any part of it. See [LICENSE](LICENSE).

<p align="center"><sub><b>Push-up Counter</b> · <a href="https://santiwari07.github.io">More projects by Sanskar Tiwari</a></sub></p>
