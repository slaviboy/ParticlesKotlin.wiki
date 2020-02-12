# Simple Particles Kotlin Wiki
 
## Simple Particles
Simple particles is open source library written in Kotlin. The library allows to easily create particles and fully customize them by your choice. The library consist of two types: Dust and Line particle, you can specify the solid color, the particles radius(size) and speed of the particles. Each time the particles are redrawn, using the **drawOn()** method, they are moved in a randomly generated direction using the velocity properties **vx** and **vy**, corresponding to the horizontal and vertical directions.

### Dust Particles
Dust particles, are made using the particles class, in the dust package, you can use it in a separate View or sub-classes like SurfaceView, TextureView. The particle class has draw method that is used, for drawing the particles on a particular canvas from the view itself, where the particles will be drawn. The particles radius for the dust particles is generated randomly, and you can specify min and max radii.

![](https://github.com/slaviboy/SimpleParticlesAndroid/blob/master/screens/home2.png)

Dust Particles Properties
* **minRadius** -(Float) the minimum allowed particle radius
* **maxRadius** -(Float) the maximum allowed particle radius
* **numberParticles** -(Int) the number of allowed particles
* **color** -(Int) 32-bit integer representation of a solid color
* **radialGradient** -(RadialGradient) radial gradient color for the particles
* **hasRandomColor** -(Boolean) if random solid color will be generated for each particle
* **isVisible** -(Boolean) particles should be drawn on canvas
* **speed** -(Float) particles speed factor

Example of dust particles creation using some of the available properties
```Kotlin
 val dustParticles = com.slaviboy.particles.dust.Particles(
     viewWidth = width,
     viewHeight = height,
     maxRadius = 10.0f,
     radialGradient = RadialGradient(
          0.0f,
          0.0f,
          10.0f,
          intArrayOf(Color.BLUE, Color.TRANSPARENT),
          floatArrayOf(0.1f, 1.0f),
          Shader.TileMode.MIRROR
     )
 )
```

### Line Particles
Line particles, are made using the particles class, in the line package, you can use it in a separate View or sub-classes like SurfaceView, TextureView. The particle class has draw method that is used, for drawing the particles on a particular canvas from the view itself, where the particles will be drawn. You can specify the radius for all particles, set random solid color for each particle and set the minimum and maximum distance that form a range for line creation between the two particles. That determines if line should be drawn between every two particles that are used.
 
![](https://github.com/slaviboy/SimpleParticlesAndroid/blob/master/screens/home1.png)

* **radius** -(Float) the radius for all particles
* **minDistance** -(Float) minimum distance needed for line
* **maxDistance** -(Float) minimum distance between two particles for forming line
* **numberParticles** -(Int) the number of allowed particles
* **particleColor** -(Int) 32-bit integer representation of a solid color for the particles
* **lineColor** -(Int) 32-bit integer representation of a solid color for the lines
* **hasRandomColor** -(Boolean) if all lines and particles should have random colors
* **isVisible** -(Boolean) particles should be drawn on canvas
* **speed** -(Float) particles speed factor

Example of line particles creation using some of the available properties
```Kotlin
 val lineParticles = com.slaviboy.particles.line.Particles(
     viewWidth = width,
     viewHeight = height,
     radius = 30.0f,
     particleColor: Color.BLUE
 )
```

## Implementing the particle models in TextureView or SurfaceView
There is a [example](https://github.com/slaviboy/SimpleParticlesAndroid/tree/master/app/src/main/java/com/slaviboy/simpleparticlesexample/drawing) available, showing one way of implementing the two particle types, with SurfaceView and TextureView. A separate drawing thread is created for each view, for handling the calculations and the operations used in the drawing. TextureView is better for drawing huge amount of particles, since it uses HA(Hardware Acceleration). 
 