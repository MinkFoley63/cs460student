Name: Michael Foley
LOGGING WORK DAYS (was originally listed as a day by day, but later compacted to summarize the 3 week process better):

12/3 - 12/5: Today I had started my approach to the final project. The overall idea is to start animating my cats (more realistic over time) into 3D space using Three.js and Polycam with atleat a basic static in place bipedal movement that the user can control and test. This is so that I can have atleast one avatar to start of the portfolio for what I want to add in the future. Unfortunately I had a sever lepse in my judgement on how ETHICALLY still I could keep the cat, so until i'm done engineering a way to possibly keep them still in a way thats morally sound I had to think of another way of capturing them semi photo realistically. Luckily their are plenty of other ways to capture their essence (dimensions & texture) to a decent extent based on photos. The original photos used for textures and dimensions are in the assets folder (which will be added upon over time of course)

12/6 - 12/8: Fortunately as one does when learning blender they run into easy to use Meta rig Armatures which had decided to use to speed things up as doing the UV unwrapping woulds take a while. Unfortunatly I did not find out about the scripting portion of UV unwrapping which would have sped this problem until up way to late and ended up manually doing it. 

12/9 -12/13: On the 9th I had unfortunately had a bad cold that I had contracted from a family and had been bed ridden for a little bit. Between being bed ridden and having other work on my plate I had not been able to get much done at the time, however I had setup a basic new canvas and got both Tweakpane and most of the scene and css seutup. I had also thought out and partly wrote the glb loader and it's status as well as function headers I would be using. It was around this timeI had gotten both tips and ideas for testing/understanding light outcomes, error handling and where to look for quaternion and overall transformation logic from a math . (Links down below to what I used to understand what I need to do going forward).

12/14 - 12/17: By this time I had gotten the resource links I needed and was ready to complete both the rest of the funcs Tweakpane edits and color formating. The person I asked for sugestions on research was a former tutor who got me on the right mindset on how to approach this type of independent research  esspecially with 2 tips that helped me approach the Sway/Stride animation. Although the "assistance" was minor and no actual code was shared I did think it was important to mention as it did help me with the main animation which will be the start for the day in the life part 2 of this project.

12/18 - 12/21: I had finished up the fixed the final animate funcion as well as a couple of minor details I missed before. I hope to start expanding more done in the coming days post project as this will be a side hobby for me and a learning experience as well for future days. Even with finals, work, home problems, and sickness I think I did a pretty decent job in these final days finishing up the details and minor fixes like the small detail that same how didn't save and I had to reread through what was causing the sidview point the wrong direction again. Overall I think I did pretty Ok in the final stretch!

REPOSITORY
https://github.com/MinkFoley63/cs460student

FUTURE PROSPECTS!: As I was not able to get as much do as I thought (due to me being a slow learner) I still feel that I had accomplished a lot and have a new understanding that for many different things in graphics their is multiple approaches and esspecially a new sense of structure when it comes to working with Three.js and Quaternions. Now that I have better footing over the coming days weeks and so on hope to start animating their day in a lifes and try out splats of them in their favorite room as an extra form of avatar outside the one I programmed here. Further down the line as I stated in my fast forward I want to eventually 4D gaussian splats however, I need to engineer a way to keep them ETHICALLY still so that I can than buy more high end cameras to start trying it out my self. With that being said I will over time try to do more accurate depictions of my cats through blender as I get better at using the tools in the interum. Hope you enjoyed and I hope to give more updates in the future!

Main Primary Sources Used:
- Reassurance with blender
https://docs.blender.org/manual/en/4.1/animation/armatures/introduction.html

- Three.js Quaternion::
  https://threejs.org/docs/pages/Quaternion.html

- Three.js Vector3:
  https://threejs.org/docs/pages/Vector3.html

- Three.js Object3D:
  https://threejs.org/docs/pages/Object3D.html

- Three.js Matrix Transformations:
  https://threejs.org/manual/pages/matrix-transformations.html

- Three.js Scene Graph:
  https://threejs.org/manual/pages/scenegraph.html

- Three.js SkinnedMesh:
  https://threejs.org/docs/pages/SkinnedMesh.htm- WebGLFundamentals

- Helped with understanding underlying deformation
  webglfundamentals skinning 
  https://webglfundamentals.org/webgl/lessons/webgl-skinning.html

Agy was used for minor touch ups as the teacher encouraged us to use it in small amounts for polishing however I barely used it. I stated in the comments where and what minor details I had used it for!

The "custom" cat skeletal structure is based on Blender's default Rigify cat metarig. The Rigify metarig source code is licensed under the GNU General Public License v2.0 or later. The cats details like mesh and texture were entirely handcrafted by your truely.

