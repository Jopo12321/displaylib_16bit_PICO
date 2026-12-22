# Advanced Buffer Mode Readme

This mode was added in Version 2.1.0. and is non-default.

Advanced buffer mode allows the library to write to a global screen buffer (`_screenBuffer`) instead of directly writing to the VRAM of the display. This mode is off by default but can be enabled for specific use cases where buffering is advantageous.

Advanced buffer mode offers several key benefits. It enables double buffering, where all drawing operations are first performed in memory and then written to the display in a single operation. With batch drawing, multiple graphics operations can be completed before updating the screen, improving rendering efficiency. The memory-resident buffer also allows for custom effects like fading or blending to be applied before display. Additionally, since memory operations are faster than direct display writes, this approach leads to optimized performance for applications with frequent updates.

However, it comes with limitations. It requires significant heap memory and flushing the buffer to the display can introduce a performance overhead. Compatibility is also a concern on memory-constrained devices. Use advanced buffer mode when you need complex rendering, visual effects, or performance optimizations. For simpler applications where memory is limited, direct display drawing may be more suitable. Bear in mind many functions in normal mode have some form of local buffered writes already.

Some examples of SRAM usage for selected display sizes and PICO's.

| Display size bytes | SRAM PICO | SRAM % used |
| ---- | --- | --- |
| 96x64 12,288 | RP2040 264 KB | 5 |
| 96x64 12,288 | RP2350 512 KB | 2 |
| 240x320 153,600 | RP2040 264 KB | 57 |
| 240x320 153,600 | RP2350 512 KB | 30 |

## Enabling Advanced Buffer Mode

To enable advanced buffer mode, you need to define the macro `dislib16_ADVANCED_SCREEN_BUFFER_ENABLE`. This macro is located in the file `displaylib_16_graphics.hpp` (line 26 USER OPTION 2). By default, this macro is commented out or undefined. Once enabled, the library will use the `_screenBuffer` for many drawing operations instead of writing directly to the display VRAM.

## Usage

1. setBuffer, sets the buffer allocates memory for a buffer to cover entire screen, call at setup of Display operations.
2. destroyBuffer, destroys buffer de-allocates memory, call at end of Display operations.
3. clearBuffer, fills buffer with a colour, by default black.
4. writeBuffer, writes buffer in a single SPI buffered write to screen.

## Functions

Once enabled The following functions will write to screen Buffer instead of VRAM of display.

1. drawPixel()
2. All Bitmap functions.
3. All Draw text functions only IF **textCharPixelOrBuffer = true**
4. All graphics functions except fillRectBuffer. It uses a local buffer in function to write to display VRAM. fillRectBuffer is wrapped by fillScreen. So fillRectBuffer and fillscreen will still write directly to VRAM of display.

## Double buffer mode with DMA

Double buffer mode is an optional extension of advanced buffer mode and is off by default. It uses two buffers: you draw into one while DMA sends the other to the display. `writeBuffer()` swaps the buffers, starts the transfer and returns, so the CPU can draw the next frame while the current one is being sent.

### Enabling double buffer mode

Define the macro `dislib16_ADVANCED_SCREEN_DOUBLE_BUFFER_ENABLE` in one of these ways. It turns on `dislib16_ADVANCED_SCREEN_BUFFER_ENABLE` automatically.

* Comment in USER OPTION 3 in the file `displaylib_16_graphics.hpp`.
* Define it in CMake, for example `add_compile_definitions(dislib16_ADVANCED_SCREEN_DOUBLE_BUFFER_ENABLE)`. It must apply to every source file that includes the library, not only to the library sources.

Link `hardware_dma` as well as `hardware_spi` if you use your own CMakeLists.txt.

### Double buffer usage

```cpp
myTFT.setBuffer();                    // allocates both buffers and claims a DMA channel
myTFT.setTextCharPixelOrBuffer(true); // text is drawn to the buffer
while (true)
{
	myTFT.clearBuffer();
	// draw the whole frame here
	myTFT.writeBuffer();              // returns while the frame is being sent
}
```

Two more functions are available. They can be called in all modes, but only have an effect in double buffer mode.

1. isBufferBusy, returns true while a frame is being sent.
2. waitBuffer, waits until the frame is sent and then releases the SPI bus (CS high). The library calls it before every SPI write, so you do not need it before drawing.

### Double buffer limits

* Draw the whole frame every time. After writeBuffer the draw buffer holds an older frame, not the one just sent. Code that only draws changes will flicker, for example the GC9D01 demo.
* Memory use is doubled. Two buffers for a 240x320 display need 307,200 bytes, which does not fit in the SRAM of an RP2040.
* Functions that write directly to VRAM, such as fillScreen and text with textCharPixelOrBuffer = false, wait for the running transfer first.
* CS stays low after a transfer until the next library call that uses SPI. Call waitBuffer before another device uses the same SPI bus, and before you initialise or reset the display again.
* Use the display from one core only, and not from an interrupt.
* DMA is used with hardware SPI and writeBuffer(0). Software SPI and row by row mode, writeBuffer(1), still block until the data is sent. The same applies if no DMA channel is free.

## Examples

There are examples for Advanced buffer mode. These are called "frame_buffer". ALL examples for GC9D01 are for advanced buffer mode.
