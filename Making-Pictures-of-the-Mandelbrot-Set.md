We will be sampling the Mandelbrot set in a rectangular grid and rendering each point as a square pixel. Doing this requires making some decisions.
1. how many pixels? N::Int -> 1000x1000
2. location, scale, and orientation? (center::Complex, middle_left::Complex)  
3. max number of iterations? maxiter::Int -> unknown function of unknown variables. "distance from the set" with "the right" metric
4. stop condition? stop()::Function{Complex -> boolean}
5. color? color()::Function{IteratorState -> RGB}