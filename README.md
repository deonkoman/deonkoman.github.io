I'm **Deon Koman**, a game programmer focusing on custom game engines in C++ and Unreal Engine.

### Key Skills
- C++
- Unreal Engine 5
- CMake
- Building for Windows and Linux
- Visual Studio
- JetBrains Rider
- GameMaker

# Projects I've worked on

---

### One-Man Protocol (Second year project)

[insert pics here]

[itch.io page and download](https://twuffle.itch.io/one-man-protocol)

One-Man Protocol is a singleplayer FPS game made in Unreal Engine 5 made as our final project for our course. As one of the programmers, I focused on implementing the **extending plant enemy and fire propogation system**. The plant enemy uses a **custom C++ voxel-based pathfinding volume using A***, with integration within the editor to allow for a streamlined workflow for level designers, and the fire propogation system coinsides with a **specilised actor-pooling system.**

---

### A Toys Curse (First year project)

[insert pics here]

itch.io page and download

---

### libvox: Smoothed voxel mesh generation library (Complex game system project)

[insert pics here]

Github Repository (library)

Github Repository (example program)

Exeample program binary

---

### Touhou Koumakyou Playstation Vita port (Unofficial)

[insert pics here]

[Github Repository](https://github.com/deonkoman/th06-vita/releases/)

[Download](https://github.com/deonkoman/th06-vita/releases/)

This is an unofficial homebrew Playstation Vita port of the [Touhou Koumakyou ~ the Embodiment of Scarlet Devil decompilation](https://github.com/GensokyoClub/th06/tree/portable) using vitasdk, a community-made devkit for the PS Vita, and vitaGL, an OpenGL wrapper for the PS Vita's proprietary graphics API (sceGxm). To create this port, I had to learn about Playstation Vita's filesystem, make relavent adjustments to load game assets from a convenient location and port the build system to CMake, which is formally used by vitasdk. A major issue I ran into was with the background music thread causing a crash every time it was made, which I fixed by moving it from a member function to a pure function.

# External Links