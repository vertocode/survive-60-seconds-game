Build a complete browser game called "Survive 60 Seconds".

The story: I am a developer on call. Bugs are attacking the production server, and I have to keep it alive for 60 seconds.

How it plays:
- The server sits in the center of the screen and has a health bar. Bugs come from all sides and damage it.
- I move with WASD or the arrow keys, aim with the mouse, and hold the mouse button to shoot.
- If a bug touches me, I get knocked back and can't shoot for one second.
- A 60-second countdown is always visible. It should start easy and get intense.

Enemies:
- Typo: small, fast and weak. Comes in groups.
- Memory Leak: slow, and grows bigger and stronger the longer it stays alive.
- Infinite Loop: circles around the server before it attacks.
- Boss, "The Friday Deploy": arrives when 20 seconds are left, with a big entrance and at least two different attacks.

Power-ups that defeated bugs sometimes drop:
- Coffee: I shoot much faster for a few seconds.
- Rubber Duck: a duck follows me and shoots bugs for a few seconds.
- Hotfix: repairs part of the server's health.

Winning and losing:
- If the server is alive when the countdown ends, I win: "PRODUCTION SURVIVED".
- If its health reaches zero, I lose: "PRODUCTION IS DOWN".
- Defeating bugs gives points, and defeating the boss gives a big bonus. Show my score and my best score, and keep the best score after I close the browser.

Also include:
- A start screen that explains the controls in a few words.
- Sound effects, and a key to mute them.
- A key to restart right away.

Make it fun, and make it look and feel like a finished game, not a demo. The visual style is your choice.

Technical rules:
- Put everything in one index.html file that works when I double-click it, with no internet connection.
- No libraries, no build step and no downloaded images or sounds. Draw and generate everything in code.
- It has to run smoothly in Chrome on a laptop and fit the window at any size.

Work only inside this folder. Don't ask me questions, make the decisions yourself. Check your work before you finish, then tell me it is ready.
