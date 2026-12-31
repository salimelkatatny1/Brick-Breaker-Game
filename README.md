# Brick Breaker in C++

A desktop game built with C++ and CMUgraphicsLib. The player controls a paddle to keep the ball in play and clear a grid of bricks. A round begins with three lives.

[All projects](https://github.com/salimelkatatny1/Customer-Data-Project/tree/portfolio) · [Game loop](game.cpp) · [Brick behavior](Bricks.cpp) · [Paddle movement](paddle.cpp)

## How the game works

- The game loop handles toolbar input, game state, scoring and the timer.
- Six brick types implement their own collision responses. A bomb affects adjacent bricks, while a star can release a collectible that reverses paddle movement.
- The paddle class switches the movement direction while the reversal effect is active.

## Build on Windows

1. Install Visual Studio with the Desktop development with C++ workload, the MSVC v143 toolset and a compatible Windows SDK.
2. Open [CIE202-project.sln](CIE202-project.sln) in Visual Studio.
3. Select **Debug** and **Win32** (x86). Build the solution and launch it from the project directory so the program can resolve its relative asset paths.

The project contains the CMUgraphicsLib sources. Its Windows graphics dependencies make this a desktop build.
