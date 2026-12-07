I'm **Deon Koman**, an Melbourne-based game programmer focusing on custom game engines in C++ and Unreal Engine 5 with an Advanced Diploma of game programming at AIE (Academy of Interactive Entertainment).

### Key Skills
- C++
- Unreal Engine 5
- CMake
- Building for Windows and Linux
- Visual Studio
- JetBrains Rider
- GameMaker

### Qualifications
- Diploma of Screen and Media
- Diploma of Information Technology
- Advanced Diploma of Professional Game Development (specialising in Game Programming)

# Projects I've worked on

---

### One-Man Protocol (Second year project)

<p align="center">
<img src="./media/omp_01.jpg" alt="One-Man Protocol Photo 1" width="320">
<img src="./media/omp_02.jpg" alt="One-Man Protocol Photo 2" width="320">
<img src="./media/omp_03.jpg" alt="One-Man Protocol Photo 3" width="320">
</p>

[itch.io page and download](https://twuffle.itch.io/one-man-protocol)

One-Man Protocol is a singleplayer FPS game made in Unreal Engine 5 made as our final project for our course. The game is set in an abandonded facility corrupted by evil plant life, and the layer must take down robots and make way through the facility to shut down the generators the plant life are feasting on.

As one of the programmers, I focused on implementing the **extending plant enemy and fire propogation system**. The plant enemy uses a **custom C++ voxel-based pathfinding volume using A***, with integration within the editor to allow for a streamlined workflow for level designers, and the fire propogation system coinsides with a **specialised actor-pooling system.**

---

### A Toys Curse (First year project)
<p align="center">
<img src="./media/toys-curse_01.png" alt="A Toy's Curse Photo 1" width="480">
<img src="./media/toys-curse_02.png" alt="A Toy's Curse Photo 2" width="480">
</p>

[itch.io page and download](https://siigulgames.itch.io/a-toys-curse)

A Toy's Curse is a singleplayer arena FPS made in Unreal Engine 5 as our first year project. Inside a toybox, you play as a stuffed teddy bear fighting through waves of harder and harder toys, of which have been forgotten to time.

I focused on designing and writing the underlying architecture for the game, including the player logic, weapon system, and AI system in C++. I designed these systems to be easily worked with within blueprints for designers to quickly iterate upon.

One of the challenges late into development was how dying felt anticlimactic and confusing due to the game over screen displaying immediately after dying, not knowing what killed you. The player death logic was simple but relied on the player actor being destroyed, so I was concerned that there wouldn't be time to implement it. Fortunately, I got the new death sequence implemented within a day, which not only made the game feel much better but also boosted my confidence.

---

### libvox: Smoothed voxel mesh generation library (Complex game system project)
<p align="center">
<img src="./media/vox_01.PNG" alt="Vox Photo 1" width="480">
<img src="./media/vox_02.PNG" alt="Vox Photo 2" width="480">
</p>

[Github Repository (library)](https://github.com/deonkoman/libvox/)

[Github Repository (example program)](https://github.com/deonkoman/vox-example/)

[Example program binary](https://github.com/deonkoman/vox-example/releases/)

This was a research project for creating a library that creates a mesh from a 3D Signed Distance Field (SDF) using voxels, that preserves smooth surfaces and sharp details using a method known as Dual Contouring. The intention was for it to work for games with fully destructible terrain and to it be real time, but due to time limitations I wasn't able to get it to what I envisioned and is quite slow as a result. What's here though could easily be expanded to use multithreading or compute shaders, but that was out of the scope given the time we had.

The example program uses my OpenGL program from our computer graphics unit as a base.

*Note: Despite the name "openGL-Slop" on the window, this was **not** vibecoded. No form of generative AI is used in any of these listed projects.*

---

### Touhou Koumakyou Playstation Vita port (Unofficial)

<p align="center">
<img src="./media/th06-vita_01.webp" alt="Touhou Koumakyou Vita Photo 1" width="320">
<img src="./media/th06-vita_02.webp" alt="Touhou Koumakyou Vita Photo 2" width="320">
<img src="./media/th06-vita_03.webp" alt="Touhou Koumakyou Vita Photo 3" width="320">
</p>

[Github Repository](https://github.com/deonkoman/th06-vita/)

[Download](https://github.com/deonkoman/th06-vita/releases/)

This is an unofficial homebrew Playstation Vita port of the [Touhou Koumakyou ~ the Embodiment of Scarlet Devil decompilation](https://github.com/GensokyoClub/th06/tree/portable) using vitasdk, a community-made devkit for the PS Vita, and vitaGL, an OpenGL wrapper for the PS Vita's proprietary graphics API (sceGxm). To create this port, I had to learn about Playstation Vita's filesystem, make relavent adjustments to load game assets from a convenient location and port the build system to CMake, which is formally used by vitasdk. A major issue I ran into was with the background music thread causing a crash every time it was made, which I fixed by moving it from a member function to a pure function.

---

### 2D Physics Engine

<p align="center">
<img src="./media/physics_01.PNG" alt="2D Physics Photo 1" width="640">
</p>

[Github Repository](https://github.com/deonkoman/2DPhysicsEngine/)

[Example program binary](https://github.com/deonkoman/2DPhysicsEngine/releases/)

This is a 2D physics simulation for our physics assessment. It features spheres, cubes, and complex polygons using the Separating Axis Theorem (SAT). SAT was not a requirement for the task but I wanted to push myself. Unfortunately there's no rotation but otherwise it's pretty solid.

*Note: Despite the name "PhysicsSlop" internally, this was **not** vibecoded. No form of generative AI is used in any of these listed projects.*

---

## Contact Information
- Email: deon.koman@gmail.com
- GitHub: https://www.github.com/deonkoman
- LinkedIn: https://www.linkedin.com/in/deon-koman-801799379/