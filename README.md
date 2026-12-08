# NavEncoder

A Transformer that fuses a depth camera and a 2D LiDAR so a robot can navigate on its own, without a map,
around moving obstacles. I train it end-to-end with reinforcement learning (SAC) in ROS2 and Gazebo,
and it runs in real time on a Raspberry Pi 3 B+.

This was the main part of my PhD at IRSEEM (Rouen, France). A journal paper is in preparation,
and I will publish the code when it comes out. For now, this page shows the model, a recorded run and some results.

## Demo

![NavEncoder evaluation run in Gazebo](media/demo.gif)

The robot has to reach the red disc while the white cylinders move around the arena.
The GIF shows the full evaluation run at 4x speed (52 s, about 3.5 minutes in real time).
The same run as a video file: [navencoder_evaluation_x4.mp4](media/navencoder_evaluation_x4.mp4).

## How it works

![NavEncoder encoder](figures/architecture_encoder.png)

The encoder looks at the last 4 depth frames and the last 4 LiDAR scans (0.1 s apart).

- Each depth frame is split into 80 patches, and each 360° scan into 32 sectors. Every patch and sector becomes a token.
- Each sensor first looks at its own tokens with self-attention.
- Then the two sensors look at each other with cross-attention: depth reads the LiDAR, and the LiDAR reads depth.
- Finally, temporal attention lets each token see what happened at the same place in the previous frames.
  This is how the model picks up how obstacles move.

![NavEncoder goal pooling and SAC policy](figures/architecture_policy.png)

The goal (distance and angle), the last command and the distance to the closest obstacle become a query.
It picks the tokens that matter for reaching that goal, and the result is the state the actor uses
to output linear and angular velocity. The critic loss trains the whole encoder, end to end.

## Results at glance

Both models were trained for only 500 episodes, with the same setup.

| | NavEncoder | CNN fusion baseline |
|---|---|---|
| Parameters | 1.64 M | 15 M |
| Success rate | 90 % on test episodes | about 1 %, it does not learn in 500 episodes |

## Running it on a Raspberry Pi

The robot sends a new command every 100 ms, so the model has to be faster than that on a small CPU.
In full precision it took 255 ms per step on a Raspberry Pi 3 B+ (1 thread), which is too slow.

I used two tricks:

- **Streaming.** Past frames do not change, so I cache their features and only encode the new frame
  at each step. The output is exactly the same as before.
- **INT8 quantization.** Most layers run in 8-bit integers. I kept the 6 most sensitive layers
  in full precision so the actions stay close to the original.

| | Before | After |
|---|---|---|
| Raspberry Pi 3 B+ | 255 ms | **70 ms** (3.6x faster) |
| PC, 1 CPU core | 6.8 ms | **1.4 ms** (5x faster) |
| Model size | 7.0 MB | **2.7 MB** |

The actions differ from the full-precision model by 0.8 % on average, measured on real sensor data.

## What's next

- Distilling the encoder into a smaller one (ablation in progress).
- Moving to an NVIDIA Jetson Orin Nano with TensorRT.
- Publishing the code with the journal paper.

