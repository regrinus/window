#### ~~Handling window resize events `WindowEvent::Resized() => {}`~~
~~If you resize the window by dragging its edge, you might notice that 
the OpenGL surface (`gl_surface.resize`) and the viewport (`gl.viewport`) 
do not update to match the new dimensions. I’m not one to make demands of others, 
but if I happen to find a solution, I might share it—it could be helpful to someone, 
though I’ll leave that entirely up to your discretion.~~
- [x] Implemented (it seems)

#### Implementation of a square/triangle (optional)
At the moment, nothing is being displayed on the screen. One could 
suggest adding text output, but that’s still a long way off, as it 
requires a deep understanding of how everything works. I’m not 
compelling you to do this—it’s entirely up to you.
- [ ] Not implemented