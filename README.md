# 视频号游戏玩家视频号内容调研问卷 Demo

This repository hosts the interactive HTML demo for the 0702 version of the survey.

Demo entry: https://obitlyy.github.io/video-channel-game-survey-demo/

## Contents

- `index.html`: single-file interactive survey demo
- `.nojekyll`: keeps GitHub Pages from applying Jekyll processing
- `assets/`: retained static assets from the earlier demo version

## Demo Coverage

The current demo covers:

- 甄别
- 视频号行为与内容
- 游戏内容专项补充
- 基本信息

Key logic included:

- `S7 -> S8` dynamic game-type options
- `A3 -> A5-A32` content deep-dive branching
- `G3a -> G4S/G4Q/G4H` game-content diagnosis branching
- matrix questions, max-select limits, and termination paths
