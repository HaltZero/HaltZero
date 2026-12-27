<a href="https://huilan-dive.pages.dev/"><img align="right" width="40%" src="https://raw.githubusercontent.com/HaltZero/huilan-dive/main/cover.jpg" alt="Play Springline · 回澜 in your browser"></a>

### [Springline · 回澜](https://github.com/HaltZero/huilan-dive)

I made this first-person cave diving game with Three.js. You can [play online](https://huilan-dive.pages.dev/) solo or with friends.

I didn’t want divers bumping into invisible walls, so I used [the same cave mesh](https://github.com/HaltZero/huilan-dive/blob/main/src/geometry.js) for rendering and collision detection.

v2.8.1 · [93 standard tests and 19 multiplayer tests](https://github.com/HaltZero/huilan-dive/blob/main/README.en.md#run-and-verify) · [114 simulated route replays](https://github.com/HaltZero/huilan-dive/blob/main/docs/verification.json)

### [Smart Road Guardian · 智环卫士](https://github.com/HaltZero/street-inspection-lab)

I led a team of five. We integrated a vehicle-mounted vision system with a management portal and an app for field crews.

In my [standalone Python experiment](https://github.com/HaltZero/street-inspection-lab/blob/main/inspection.py) with synthetic data, two streets [swap places in the rankings](https://github.com/HaltZero/street-inspection-lab/blob/main/test_inspection.py) if I count missed visits (`None`) as inspections with zero findings (`0`).

### [Zheye · 折页](https://github.com/HaltZero/Zheye)

I built this native macOS app to study offline. I turn PDF excerpts and screenshots into flashcards, hide the solutions, and print a [practice exam](https://github.com/HaltZero/Zheye/blob/main/docs/sample-exam.pdf) from the cards I miss. [OCR once read `x²` as `X`](https://github.com/HaltZero/Zheye/blob/main/docs/README.en.md), so I keep the original images on the cards and printouts.

### [Zhisuda · 职速达](https://github.com/HaltZero/zhisuda-showcase)

In [Zhisuda](https://zhisuda.zhijingplatform.top/), you can review AI suggestions alongside your résumé. I used a fictional draft in a [standalone Python demo](https://github.com/HaltZero/zhisuda-showcase/blob/main/stale_suggestion_demo.py) to [test](https://github.com/HaltZero/zhisuda-showcase/blob/main/test_stale_suggestion_demo.py) that an old suggestion can’t overwrite a newer edit. [Changelog](https://zhisuda.zhijingplatform.top/changelog/)

### [Campus Office Automation · 高校办公自动化系统](https://github.com/HaltZero/campus-office-automation-showcase)

For this database course project, I shared [sanitized attachment test cases](https://github.com/HaltZero/campus-office-automation-showcase/blob/main/docs/attachment-test-cases.md). My [standalone SQLite demo](https://github.com/HaltZero/campus-office-automation-showcase/blob/main/supply_claim_demo.py) and [tests](https://github.com/HaltZero/campus-office-automation-showcase/blob/main/test_supply_claim_demo.py) show how to retry a supply request without deducting stock twice.
