# Colors
Colors are a fundamental concept in graphics programming, where commonly a model, such as RGBA, is used for the displaying of images in computers.

## Composition
Colors are commonly represented as `4-byte` integers. This 4-byte integer is a grouping of four bytes: red, green, blue and alpha, where alpha means transparency.

To get a white, non-transparent color, all of the channels are set to the maximum value of a byte, `0xFF`:

Channel | Description   | RGBA representation
:------:|:-------------:|:-------------------:
`R`     | Red Channel   | `0xFF000000`
`G`     | Blue Channel  | `0x00FF0000`
`B`     | Green Channel | `0x0000FF00`
`A`     | Alpha Channel | `0x000000FF`

## Encoding & Decoding

Since each channel consists of a a byte and an integer is made up of 4 bytes we can perfectly fit our RGBA or RGB value inside of it. In order to set each byte we use the bit-shifting operations to move each bit of each byte backwards, since ints are stored in the from right to left, depending on [Endianness](https://www.section.io/engineering-education/what-is-little-endian-and-big-endian/).

An example of a function that combines our 4 individual bytes into an integer could be as follows:

```c
// 'Encodes' 4 Individual bytes into an int.
int new_rgba(int r, int g, int b, int a)
{
    return (r << 24 | g << 16 | b << 8 | a);
}
```

We can also do the reverse and retrieve each individual byte again:

```c
// Get the red channel.
int get_r(int rgba)
{
    // Move 3 bytes to the right, mask out the first byte.
    return ((rgba >> 24) & 0xFF);
}

// Get the green channel.
int get_g(int rgba)
{
    // Move 2 bytes to the right, mask out the first byte.
    return ((rgba >> 16) & 0xFF);
}

// Get the blue channel
int get_b(int rgba)
{
    // Move 1 byte to the right, mask out the first byte.
    return ((rgba >> 8) & 0xFF);
}

// Get the green Channel
int get_a(int rgba)
{
    // Move 0 bytes to the right, mask out the first byte.
    return (rgba & 0xFF);
}
```

## Example

In this small example we will create a whole new image and set it to one specific color:

```c
#include "MLX42/MLX42.h"

// Bytes Per Pixel since each pixel is represented as an integer it will be 4 bytes for 4 Channels.
#define BPP sizeof(int32_t)

int32_t	main(void)
{
    // Init mlx
    mlx_t* mlx = mlx_init(256, 256, "MLX42", true);
    
    if (!mlx) exit(EXIT_FAILURE);

    // Create the image
    mlx_image_t* img = mlx_new_image(mlx, 128, 128);

    // For each pixel in our image set it to 255, keep in mind that each pixel is 4 bytes (a.k.a 32-Bit) in width.
    memset(img->pixels, 255, img->width * img->height * BPP);

    // Draw the image
    mlx_image_to_window(mlx, img, 0, 0);

    // Run the main loop and terminate on quit    
    mlx_loop(mlx);
    mlx_terminate(mlx);

    return (EXIT_SUCCESS);
}

```
