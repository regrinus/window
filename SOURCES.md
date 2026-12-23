<!-- To be honest, I’ve never liked taking things without citing the source. 
I know this is a common issue, especially with the rise of AI—have you 
ever wondered where artificial intelligence gets its code? Naturally, it 
doesn’t invent anything on its own. That is precisely why I created this file: 
to document where I sourced the code and which specific lines were taken. -->

# Sources / Gratitude

### ```https://docs.rs/winit/latest/winit/```
It was from this source that I took the implementation for creating an 
empty window, which was included in the first commit.
(hash: a410654; date: 23.12.2026)

### ```https://github.com/grovesNL/glow/blob/main/examples/hello/src/main.rs```
For the implementation of the second and third commits (hashes: b145dc6 and 59dfd9d), 
the source code was taken from here—specifically, from the 
`#[cfg(feature = "glutin_winit")]` and `#[cfg(feature = "sdl2")]` blocks. (But, with my modifications—though, come to think of it...) [lines 18-128]

### ```https://github.com/rust-windowing/glutin/blob/master/glutin_examples/src/lib.rs```
It was this specific source that helped me implement the "Resized" 
task (line 148 in the source), in the latest commit (hash: 8e78346). [lines 100-114]

<!-- Over time, the sources will clearly be supplemented. -->