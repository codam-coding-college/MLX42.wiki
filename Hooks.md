# Hooks in MLX42

Hooks allow you to add your own functions to the main loop execution of the program, aka these functions get executed every frame.
They also serve to intercept certain key presses such as scrolling or pressing enter.

## Scroll hook
```c

/**
 * Callback function used to handle scrolling.
 * 
 * @param[in] x The mouse x delta.
 * @param[in] y The mouse y delta.
 * @param[in] param Additional parameter to pass onto the function.
 */
typedef void (*	t_mlx_scrollfunc)(double xdelta, double ydelta, void *param);

/**
 * This function sets the scroll callback, which is called when a scrolling 
 * device is used, such as a mouse wheel.
 * 
 * @param[in] mlx The MLX instance handle.
 * @param[in] func The scroll wheel callback function.
 * @param[in] param An additional optional parameter.
 */
void mlx_scroll_hook(t_mlx *mlx, t_mlx_scrollfunc func, void *param);
```

## Key hook

_If you get any compiler warnings from the keyhook function you can safely ignore those, this is caused by norme..._

Keep in mind that if you want fast detection of key presses it is recommended to use a generic hook in combination with `mlx_is_key_down`
this will give you a much faster response and execution of whatever it is you want to do if a key is down compared to a key hook. This is due to the glfw library used.

Use a key hook if you want single key press detection or slightly slower execution when pressing a key using `MLX_REPEAT`, the choice is yours.

```c

/**
 * Callback function used to handle key presses.
 * 
 * @param[in] key The key/keycode that was pressed.
 * @param[in] action The action is either MLX_PRESS, MLX_REPEAT or MLX_RELEASE. 
 * @param[in] param Additional parameter to pass onto the function.
 */
typedef void (*	t_mlx_keyfunc)(t_keys key, t_action action, void *param);

/**
 * This function sets the key callback, which is called when a key is pressed
 * on the keyboard. Useful for single key press detection.
 * 
 * @param[in] mlx The MLX instance handle.
 * @param[in] func The key press callback function.
 * @param[in] param An additional optional parameter.
 */
void mlx_key_hook(t_mlx *mlx, t_mlx_keyfunc func, void *param);
```

## Generic Hook

Generic hooks execute each frame and are useful for stuff that needs to be updated every frame.

```c
/**
 * Adds a function hook to the main loop. Aka, executes a function per frame.
 * 
 * @param[in] mlx The MLX instance handle.
 * @param[in] f The function.
 * @param[in] param The parameter to pass onto the function.
 * @returns Wether the hook was added successfully. 
 */
bool mlx_loop_hook(t_mlx *mlx, void (*f)(void *), void *param);
```