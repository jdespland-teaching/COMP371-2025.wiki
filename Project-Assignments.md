# Description:
By the end of this course, your team must deliver a real-time 3D interactive application demonstrating that you’ve learned the basic theory, developed the skills, and mastered the use of the tools covered in the course. 

The specific form it takes is up to you. It may be a simple game, a virtual environment, or something different, and it may represent or feature any kind of content or functionality you are interested in (within reasonable limits of what is acceptable for a university course assignment), as long as you meet the basic requirements.

The first assignment is to be understood as a milestone for the final project. You are to then build upon that basis for the final assignment, with the same team you started with.

When presenting the assignment to a TA, the TA may ask you an individual question about the implementation, which you will have to answer without your team’s help.

You will also need to submit your code on Moodle, accompanied with a readme file indicating the keyboard + mouse controls, and the names of your team members.

## Programming Project Assignment 1
**Due: First day of week 5. (Week of July 28.)**
### Implementation specifications:
* Only the libraries used in the course tutorials may be used, unless otherwise specified. This means:
  * OpenGL
  * GLFW
  * GLM
  * GLEW (or GLAD)
  * stb_image.h
  * OBJloader from Tut05 (or Assimp)
  * Any part of the C++ standard library
* The application must feature an interactive camera controlled with mouse and keyboard. The camera must be able to:
  * Rotate to change its viewing direction.
  * Translate around the scene, in a “flying” or “walking” fashion.
  *  The movement controls that result in camera translation must be relative to the camera facing direction. (i.e. pressing “forward” makes the camera go forward relative to the direction it is currently facing).
* The 3D scene must feature multiple textured surfaces with different textures.
* The 3D scene must feature at least one of the following:
  * Dynamic lighting with multiple moving light sources. (Meaning the lights move around the scene).
  * Elements of the scene that are animated hierarchically with rotation, at least 2 levels deep. (This means something such as an articulated robot arm, or an orrery with orbiting planets and moons.)
* The texture images and 3D scene should be visually different than the ones in the tutorials.


## Programming Project Assignment 2
**Due: Final day of class.**
### Implementation specifications:
* All the requirements from Project Assignment 1 still apply.
  * This time, however, both the dynamic lighting and the hierarchically animated elements are required. The dynamic lighting must use the Phong model or better.
  * The camera motion requirements are also now loosened. If desired, the camera may now follow a different method of movement (such as tracking an object in the scene controlled by the user) and may have different controls, as long as there is still some interactive camera motion.
* The 3D scene must feature complex 3D models loaded from a file. (More complex than simple primitive shapes.)
* The 3D scene must feature dynamic shadows associated with moving lights.
* The application must feature additional interactions: elements of the scene that react to user input (beyond just the camera).
* Additional creativity and/or flourish beyond the bare minimum requirements.
  * This can take the form of either additional features, or extending required features beyond the basic minimum requirements and making advanced use of them.
