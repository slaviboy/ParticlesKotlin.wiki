# Particles Kotlin Wiki
 
## ParticlesKotlin
Simple particles is open source library that allows to easily create particles and fully customize them, written in Kotlin. The library consist of two types of particles: dust and line particles, you can specify the solid color, the particles radius(size) and speed of the particles. Each time the method  **update()** is called, the particles are moved in a randomly generated direction using the velocity properties **vx** and **vy**, corresponding to the horizontal and vertical directions.

![](https://github.com/slaviboy/ParticlesKotlin/blob/master/screens/home.gif)

### Dust Particles
Dust particles, are made using the [DustParticlesGenerator](https://github.com/slaviboy/ParticlesKotlin/blob/master/particles/src/main/java/com/slaviboy/particles/dust/DustParticlesGenerator.kt) class, in the dust package, you can use it in a separate View or sub-classes like SurfaceView, TextureView. The particle class has draw method that is used, for drawing the particles on a particular canvas, from the view where the particles will be drawn. The particles themselves are presented using the DustParticle class, that has all the needed properties for controlling a particle. 

![](https://github.com/slaviboy/ParticlesKotlin/blob/master/screens/3.png)

DustParticlesGenerator Properties
* **minRadius** -(Double) the minimum allowed particle radius to which the particles can shrink
* **maxRadius** -(Double) the maximum allowed particle radius to which the particles can grow
* **numberParticles** -(Int) the number of particles that will be drawn
* **particlesColor** -(Int) 32-bit integer representation of a solid color
* **particlesRadialGradient** -(RadialGradient)[https://developer.android.com/reference/android/graphics/RadialGradient] radial gradient, that is set as color to the particles 
* **isVisible** -(Boolean) determine whether particles should be drawn on canvas
* **particlesSpeed** -(Double) particles speed 1.0 normal speed, 2.0 twice the normal speed
 
```Kotlin
// create dust particle generator
val dustParticlesGenerator = DustParticlesGenerator(
     viewWidth = width,   // width is the width of the view
     viewHeight = height, // height is the height of the view
     minRadius = 0.0,
     maxRadius = 30.0,
     particlesRadialGradient = RadialGradient(
         0.0f,
         0.0f,
         30.0f,
         intArrayOf(Color.BLUE, Color.TRANSPARENT),
         floatArrayOf(0.0f, 0.9f),
         Shader.TileMode.MIRROR
     )
)

// call this method whenever you want to update the particles
dustParticlesGenerator.update()

// call this method to draw the particles, it is usually called in the onDraw method of the view
dustParticlesGenerator.draw(canvas, paint, true)
```
If you use radial gradient and not solid color make sure you match the value for the **maxRadius** and the value for the third argument of the RadialGradient constructor which is the radius of the gradient.

The third argument for the **draw()** method is argument called **clearCanvas** ,it controls the clearing of the canvas. If you set it to false, the canvas would not be cleared and the particles with there new position will be draw on bitmap that will then be draw on canvas. That way a interesting effect can be achieved that is show in the image below. 

![](https://github.com/slaviboy/ParticlesKotlin/blob/master/screens/4.png)

_**You can see the full source code [here](https://github.com/slaviboy/ParticlesKotlin/blob/master/app/src/main/java/com/slaviboy/simpleparticlesexample/drawing/TextureView.kt)**_

### Line Particles
Line particles, are made using the [LineParticlesGenerator](https://github.com/slaviboy/ParticlesKotlin/blob/master/particles/src/main/java/com/slaviboy/particles/line/LineParticlesGenerator.kt) class, in the line package, you can use it in a separate View or sub-classes like SurfaceView, TextureView. The class has draw method that is used, for drawing the particles on given canvas from the view. You can specify the radius for all particles, set random solid color for each particle and set the minimum and maximum distance that form a range for line creation between the two particles. That determines if line should be drawn between every two particles that are used.
 
![](https://github.com/slaviboy/ParticlesKotlin/blob/master/screens/1.png)

LineParticlesGenerator Properties 
* **minDistance** -(Double) minimum distance needed for line
* **maxDistance** -(Double) minimum distance between two particles for forming line
* **numberParticles** -(Int) the number of allowed particles
* **particlesColor** -(Int) 32-bit integer representation of a solid color for the particles
* **particlesSpeed** -(Double) particles speed factor
* **particlesRadius** -(Double) radius of the particles
* **lineColor** -(Int) 32-bit integer representation of a solid color for the lines 
* **linesWidth** -(Double) stroke width of the lines
* **isVisible** -(Boolean) particles should be drawn on canvas
 
```Kotlin
val lineParticlesGenerator = LineParticlesGenerator(
    viewWidth = width,   // width is the width of the view
    viewHeight = height, // height is the height of the view
    particlesRadius = 30.0,
    particlesColor = Color.BLUE
)
```

Just as with the dust particles the third argument for the **draw()** method is argument called **clearCanvas** ,that controls the clearing of the canvas. If you set it to false, the canvas would not be cleared and the particles with there new position will be draw on bitmap that will then be draw on canvas. That way a interesting effect can be achieved that is show in the image below. 

![](https://github.com/slaviboy/ParticlesKotlin/blob/master/screens/2.png)

## Implementing the particle effects in TextureView or SurfaceView
You can check the full [source code](https://github.com/slaviboy/ParticlesKotlin/tree/master/app/src/main/java/com/slaviboy/simpleparticlesexample/drawing) that is available, showing you one way of implementing the two particle types, with SurfaceView and TextureView. A separate drawing thread is created for each view, for handling the calculations and the operations used in the drawing. TextureView is better for drawing huge amount of particles, since it uses HA(Hardware Acceleration). 
 