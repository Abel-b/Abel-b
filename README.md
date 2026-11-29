# Projects by Abel-b

Try three of my browser projects live, from peer-to-peer file sharing to planning poker and a playable arcade game.

[iShare](#ishare) · [iVote](#ivote) · [Snake](#snake) · [More projects](#more-projects)

## iShare

<a href="https://ishare.abelbwm.com/"><img src="./assets/project-ishare.webp" alt="Open iShare, showing its room setup and connection panel" width="900"></a>

**Pair two browsers with a room code and send files or notes directly between them.** Try it with a phone and a laptop, or open two tabs to see both sides of a transfer.

**[Open iShare ↗](https://ishare.abelbwm.com/)** · `WebRTC` `WebSockets` `Node.js`

<details>
<summary>How it works</summary>

The signaling server helps browsers find and connect to each other. Once connected, WebRTC data channels carry the files and notes directly. Rooms can be password-protected, and file transfers aren’t stored in the cloud.

</details>

## iVote

<a href="https://ivote.abelbwm.com/"><img src="./assets/project-ivote.webp" alt="Open iVote, showing estimation cards and the room setup form" width="900"></a>

**Estimate work together without anchoring on the first vote.** Start a room, invite another player, and reveal both estimates after everyone has voted.

**[Open iVote ↗](https://ivote.abelbwm.com/)** · `Node.js` `Express` `WebSockets`

<details>
<summary>How it works</summary>

WebSockets keep each room in sync. Votes are hidden until the host reveals them, and teams can choose Fibonacci, T-shirt sizes, or their own estimation scale.

</details>

## Snake

<a href="https://snake.abelbwm.com/"><img src="./assets/project-snake.webp" alt="Play Snake, showing its game board, score, and pace controls" width="900"></a>

**Play classic Snake with the controls and pace you want.** Use the keyboard, swipe, or use the on-screen controls. Switch on wrap-around walls for a different challenge.

**[Play Snake ↗](https://snake.abelbwm.com/)** · `React` `Canvas` `Web Audio`

<details>
<summary>How it works</summary>

Canvas draws the board, Web Audio supplies the sound, and keyboard, swipe, and on-screen controls all feed the same movement rules. The game tracks your personal best.

</details>

## More projects

- **[Habesha Pizza](https://github.com/Abel-b/Habesha-Pizza)** — A web menu and ordering project built during my early frontend work.
- **[TypingScript](https://github.com/Abel-b/TypingScript)** — A small project for practicing TypeScript.
- [Browse all repositories](https://github.com/Abel-b?tab=repositories)

## About

I’m a **software engineer** based in Bremen, Germany, with **4+ years of professional experience**.

[Portfolio](https://abelbwm.com/) · [Résumé](https://abelbwm.com/resume) · [LinkedIn](https://www.linkedin.com/in/abel-w-berhane) · [Email](mailto:abel@abelbwm.com)

<details>
<summary>Professional experience</summary>

### TeamViewer · Software Engineer

Mar 2024–present

- Build and maintain customer-facing features for the enterprise portal and the production web services that support it.
- Design frontend architecture for new web projects and improve the accessibility and usability of existing workflows.
- Investigate issues across frontend and service boundaries, fix defects, and support stable releases.

### Huawei · Software Developer

Sep 2022–Sep 2023

- Refactored a web-based audio tuning tool spanning a React and TypeScript frontend, a Node.js service, and a C++ parser.
- Defined interfaces between components written in different languages so they could be extended and tested independently.
- Wrote test specifications, ran system tests, and documented the results to validate the integration before release.

**Education** · BSc Computer Science, Constructor University

</details>
