# Lab 11: Multiprocessing Mandelbrot Generator

**Author:** Joseph Hernandez  
**Course:** CPE 2600-111 
**Assignment:** Lab 11 - Multiprocessing  

## Overview

Uses Mandelbrot code to accept command line arguments and zoom in on the mandelbrot fractal using the calculations in mandel.c and on the git page.

Key implementation details:
* **Command-Line Parsing (`getopt`):** Extended `getopt` with `-p <number>` to set the maximum number of processes (1 to 50) and `-e <scale>` to set the ending zoom scale. Lab 12 extends with -t <number> to specify number of threads used within the processes.
* **Process Management (`fork` / `wait`):** In `run_movie()`, the parent process tracks `active_children` and `next_frame`. It forks new child processes until either the chosen aomunt of processes is reached or all 50 frames have been launched. Whenever the limit is reached, the parent waits for the child to finish and creates another assigning each child a frame. Inside each child process, `generate_image()` uses `thread_count` # of threads to render its assigned frame concurrently before saving the JPEG and exiting.
* **Color Mapping:** `iteration_to_color()` uses RGB polynomial gradient to color the Mandelbrot pattern

## Plots

* Lab 11:
![Runtime vs. Number of Processes](mandeltimes.png)

* Shows 
* P(1) = 258.172 s
* P(2) = 126.384 s
* P(5) = 49.862 s
* P(10) = 32.544 s
* P(13) = 28.932 s
* P(20) = 31.52 s

* The graph demonstrates the increasing efficiency of using more processors for complex calculations. Depending on the amount of processors in the device running the program it gets more efficient at different points. Since there are only 14 processors in the laptop the plot was made from, the system is fastest around that amount of processes. Depending on the device, the runtime will always be fastest around the max processors without going over that amount. After passing the amount of physical processors the speed will instead go back up as the processes fight for priority.

* Lab 12: 
![Runtime with Mixed thread/process Configurations](mandeltimes2.png)

* The chart shows the dramatic increases in speed when using multiprocessing and multithreading. Multiprocessing can be seen to have a greater impact in overall speed as comparing 1 thread and 20 processes (30.286s) to 1 process and 20 threads (34.728s). The most efficient configuration tested was 5 processes and 20 threads. However it is likely that with more fine tuning a more efficient configuration may be possible.

### Prerequisites
```bash
sudo apt update
sudo apt install libjpeg-dev ffmpeg
