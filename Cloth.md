## Workflow

##### Disclaimer
**This is a WIP / Placeholder**

The following pages hopefully demonstrate a comprehensive CFX workflow based on experience gathered solely on the Vizio_Raccoon project at Jamm in July-October 2023. The process should be further refined and detailed.

It should be considered that all modeling revisions happen within Marvelous Designer. Attempts to further refine a piece of cloth with sculpting externally are a major hurdle in this workflow. (This video should discourage you from attempting to do so:  
[Troubleshooting Marvelous Designer Import Problems](https://www.youtube.com/watch?v=uzIrgL-EeeU&list=PLaHNGOAvlc5NiQ0yy1P02Dw4FCVCExrsY&index=3))


CFX steps should be considered sequentially in the order described here. Use "Page Navigation" on the left of this wiki page to help you get to your subject of interest.

_(Video are generally sped up and meant to be watched full screen, hitting pause every now and then)_


### Garment Modeling


#### Marvelous Designer Garmenting

All the values mentioned here are defined for Marvelous Designer working in mm. When working in cm, you may need to adjust some of them.


##### Garment Naming

Take the time to rename all patterns and trims (buttons). Further steps in the workflow will fail if this step is not thoroughly checked (no need to rename internal lines or seam lines). MD does not enforce unique names, but they need to be. Don't rely on alphabetic order to spot duplicate names, MD does not organize alphabetically.

Chose names according to common naming from the textile industry. When taking real pattern design as reference for MD design, it will be easier to speak a common language.



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.jpg). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image1.jpg "image_tooltip")




<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image2.png "image_tooltip")
[  ](https://wiki.jammvisual.com/uploads/images/gallery/2023-10/image-1696350539832.png)

<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image3.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<!-- ![alt_text](images/image3.png "image_tooltip") -->



##### Always prep the model for simulation

Always simulate all garments together, in place, with the “Fitting (Animate)” (simulation quality: 5) option until the garments are stable, before saving. if it does not resolve properly, garment sizes and fitting need to be adjusted. This is the rest state and the starting point of shot based sims. You don't want to hand off a setup for shot simulation that would not be able to resolve mesh penetrations.

Check your model for staining. While the model should be mostly blue, it can be ok to have some red for particularly fitted areas.



<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image4.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image4.png "image_tooltip")



##### Using a convenient avatar for garment fitting

The full character might not be the most convenient avatar to use in MD. A while preserving exact proportions and shape for the body parts in contact with cloth, other parts can be simplified to help during the modeling phase.

The example below shows how patterns can get tangles. A full hand with fingers would have made it even more difficult.

[231006 - Wiki Doc - CFX - Garment Modeling - Convenient Avatar - 01.mp4](https://drive.google.com/file/d/15YqCSZXQPHVCBKVhXgI-UMYC4DSCADuX/view?usp=drive_link)


##### ROM simulation

While it's great to check your garments fitting in place, make sure you run a test shot shot like a **R**ange **O**f **M**otion through MD before you sign-off on a model there is no point designing a piece of cloth if your character won't be able to wear it for a performance. You need to request an up-to-date ROM from rigging and animation in order to get your work approved. The ROM should start in model pose, so you'll always have that to present as a turntable, but it is preferrable to present the whole range of movement so other parties can have an opinion. If it works in a ROM, your shot work will be a matter of import, save file, sim, save file, export, done!


##### Master MD (.zprj) file

Keep a master file of all cloth garments in one place. It is easier to work on a piece by itself in separate file, and the software is much more responsive that way. Just merge the garments back in your master file to check that they behave correctly and that their initial state is considering other garment pieces under or on top, and to make sure their layer ids don't clash. 


##### Layers

MD solver is very efficient at solving mesh penetrations and should be further helped by using "layer" ids under the "simulation properties" tab. I'd recommend organizing cloth pieces by 10s, so that there is still room to organize/offset individual patterns within a cloth piece by 1s. When there is a conflict between cloth pieces, an a garment piece always need to land above all others, use a number accordingly, regardless of 10s group (ex: shirt collar)



<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image5.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image5.png "image_tooltip")



##### Useless patterns

Try to identify patterns that will never be seen and don't contribute to the overall look. Undergarments are a perfect example. Although they do contribute to the overall shape of external cloth, they add a level of complexity you really want to avoid (since we don't have a good multi-pass simulation system in MD). 

Here is an example of what effectively kept for this Raccoon character:

<!-- [231003 - Wiki Doc - CFX - Marvelous Designer - Trimming Garments - 01.mp4](https://drive.google.com/file/d/15m8nZoMfSznfQd9dBm78IJU8e9COdS4W/view?usp=drive_link) -->


##### Utility patterns

In order to have your garments sit where they are supposed to, don't rely on "Tape Measure (Avatar)". This can be useful during the modeling phase, but you lose it as soon as you replace your avatar with another .abc (model update or shot anim). You can instead use "utility" patterns to help you hold your other garments in place. You don't want to export those "Utility" patterns, and it's best to hide them once you know they work as expected.



<p id="gdcalert6" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image6.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert7">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image6.png "image_tooltip")


Since utility patterns are supposed to be invisible, keep them very thin, and pick their fabric physical properties carefully.

There is another example of utility pattern usage in this video:  

<p id="gdcalert7" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Segmenting Sims"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert8">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Segmenting Sims](#heading=h.b22mdxrc13bt)


##### Clever stitches

In order to keep the overall arrangement of the patterns and preserve how they all fit and look together during a performance, you should think about if some patterns can be sewn together to enforce that idea. This shows how a shirt's cuffs were stitches so as to not slip into a sweater's sleeves, and also how the visible part of a shirt was stitched to the collar of a sweater so we'd always have the neck area match the distinctive look of our neckline of the client approved turntable.

<!-- [231004 - Wiki Doc - CFX - Marvelous Designer - Clever Stitches - 01.mp4](https://drive.google.com/file/d/15gal7AZwe_vYlk3Y3MdjSBfuFxDHYUdL/view?usp=drive_link) -->


##### Present your work

Before through the hoops of exporting, doing your post-sim work in Houdini, rendering your turntable/test shot on farm, start by  sharing your work with the team. They may see things you didn't or disregard problems you might be obsessing about.

Tweak the fabric colors so it somewhat mimics the overall color in the lookdev. (Don't use textures, as, in these early stage, it might get confusing what phase we're actually looking at: texture lookdev? cfx?)

Pick the following options (some you want to revert back once you're done screen capturing, especially "Thick Text. Surface")



<p id="gdcalert8" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image7.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert9">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<!-- ![alt_text](images/image7.png "image_tooltip") -->


Choose a camera angle similar to your test-shot/turntable/shot, maximize the 3D viewport real estate and play the cached animation in loop mode, while screen capturing. The playback will likely be slower than real-time, and that's fine, we want to see what is happening. Include the pre-roll, as it shows its own set of cloth deformations. Trim your screen capture video to one loop, retime your screen capture if it is too slow, crop to the area of your character (no UI besides timeline, maybe). Share your mp4 on Slack with your lead.

[231003 - Wiki Doc - CFX - Marvelous Designer Garmenting - Preview - 01.mp4](https://drive.google.com/file/d/15uJ6q8nDW-EHeU8UOuJ-AOpdBgzGhNAL/view?usp=drive_link)


##### UVs

The last thing you need to do before exporting, is making sure your Uvs are taken care of. Uvs are at the heart of the cfx workflow, and should be thought about carefully. Although they will serve as a base for renderable geometry, they <span style="text-decoration:underline;">are not</span> uvs meant for that purpose, but rather a utility attribute used for geometry wrapping. As such, the considerations are a bit different that usual.

The UV tools in MD are clumsy but good enough to for our needs. Here are some important things to consider while laying out the UVs for your garments:



* Which Udim should a garment occupy. Here is an example that worked out nicely in production \


<p id="gdcalert9" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image8.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert10">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image8.png "image_tooltip")

* Patterns should be scaled uniformly, keeping a surface areas consistent within the same piece of cloth / udim tile.
* Leave enough room between patterns. Our goal is not to maximize pixel utilization, therefore paddings should be much larger tan usual. The above screenshot is an example of paddings that revealed themselves to be just a bit too tight.
* Uvs for buttons should occupy minimal space and could overlap, if necessary. they are usually treated separately further down the pipe anyways.


##### Exports:

During the modeling phase, you will need to export 2 files for each iteration:



* Full Res: Save your file and export all usable garment pieces as .abc. Best is to use your Marvelous Mater file name and export under an "Exports" sub-directory.
* Low Res: Save your file under "_MASTERFILENAME__Low" and change your "Particle Distance" to something between 15-25.  Export all usable garment pieces as .abc as "_MASTERFILENAME__Low.abc", and save your MD file. \
This file will be used during modeling as a base for a low resolution rigging mesh, until we have a better tool for auto-retopo to quads in houdini.


##### Tips and gotchas:



* Adding/modifying stitches/seams and seam taping modify the mesh’ topology. 
* Overlapping garments, flaps and darts complicate the post-processing of the model in the asset modeling phase, at this point. (they are not an issue for anything related to sim or post-sim)
* Topstitches and buttonholes are useless to the overall process, and don’t contribute to the model. They are only a visual aid in MD should not be used or be deleted
* Avoid piping (I forgot why 😅)
* When you de-activate a pattern, you almost always want to "Deactivate (Pattern & Sewing)". It can happen that MD does not let you (the option is greyed out). Simply save and restart the app. (it is a bug they can't seem to be able to reproduce on their end)



<p id="gdcalert10" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image9.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert11">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image9.png "image_tooltip")




* make sure all your patterns have similar particle distances (6-8mm). I found that MD is capable of easily taking 6mm without chugging.
* Buttons don't really need to get simulated (Collision checkbox in property editor). You can uncheck the box. You may avoid jittery situation that way, and they will still follow the garment perfectly, but won't affect the wrinkling. (It's usually good enough, unless they're really big)
* Don't use "Internal lines", unless they participate to the shape or sim. They modify the topology. I'm culprit of using them to help space & align buttons, and I couldn't safely get rid of them once the model was signed off, since the garment's topology and point count would change (︶︹︶) 
* Give your patterns enough thickness (preferably as a fabric property). If you don't, cloth that looked fine in Marvelous will start to peek through, once the double sided render  geometry is wrapped back to the sim mesh. Double check visually with the viewport option to check if you're in the correct ball park.
* Lay out your garments in the **2D Pattern Window **so that:
    * the layout of a piece of cloth makes sense in 2D and correlates easily to its 3D counterpart
    * individual patterns are easy to select (for quick rectangular selection of whole pieces)
    * stitches between pattern are easy to spot
    * Here is an example that worked out nicely in production: \


<p id="gdcalert11" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image10.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert12">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image10.png "image_tooltip")



#### Retopologize geometry for rigging

To be filled out by Shao. maya plugin etc...


#### High res render geometry

To be filled out by Shao. Advice tips and tricks for efficiency etc..


### Animation Cleanup & Sim prep.


##### Kick-backs

Reasons to kick back publishes to the animation dpt.:



* Animation was published without a pre-roll (model pose to first frame of animation, generally frames 975-1001)
* The frame range is incorrect or fps of the .abc is wrong. Check with [JVX Read Information](https://wiki.jammvisual.com/books/cg-DdQ/page/cloth#bkmrk-cursorbox)
* Overlooked Euler flips in animation or pre-roll
* Physically impossible poses that will challenge the cfx simulation
* Noticeable penetrations with <span style="text-decoration:underline;">other</span> objects or important self-penetrations (i.e.: hand goes through body)

These examples can't really be recovered from and should be kicked back to animation:

<!-- [231005 - Wiki Doc - CFX - Anim Cleanup - Anim Kick Backs - 01.mp4](https://drive.google.com/file/d/15k9C7IB372a8bgg8nl4HSGGul98MeT4y/view?usp=drive_link) -->

<!-- [231005 - Wiki Doc - CFX - Anim Cleanup - Anim Kick Backs - 02.mp4](https://drive.google.com/file/d/15m4sXInt5bW48y6g6GYn_g94-7v08WoR/view?usp=drive_link) -->


##### Fixes not requiring kick-backs

The pre-roll frames' sole purpose is to help cfx. It should not become a source of much extra work for animators. If there are issues in the pre-roll frame range, some can be recovered from and by fixing them on your end. the pre-roll range (975-100**0**) never gets into the hand of lighters, so you can do whatever suits your needs. Here is an example of what can be done without involving the animation dpt.:

<!-- [231006 - Wiki Doc - CFX - Anim Cleanup - Fixing Major Penetration Issues - 01.mp4](https://drive.google.com/file/d/15e60CtJu6OGUz6vkCrMnuV3ewnYhuFtg/view?usp=drive_link) -->


##### Match model pose in world space (including scale)

You should never assume the first frame of pre-roll is the true model pose. Instead, rework the pre-roll you've been given to suit your needs.

<!-- [231005 - Wiki Doc - CFX - Anim Cleanup - Preroll & Matching Model Pose - 01.mp4](https://drive.google.com/file/d/15jTD4ip7FkuCxWgppD52s7pcADKwBXH-/view?usp=drive_link) -->


##### Body Parts

Identify and label body parts with groups (and colors if you'd like), as some tools rely on it. Here is a list of possible parts (

<p id="gdcalert12" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Joint Detangle"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert13">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Joint Detangle](#heading=h.p8eq6r40rxc6) defaults to this list):


```
head neck torso waist arm_L arm_R foreArm_L foreArm_R hand_L hand_R calf_L calf_R  thigh_L thigh_R foot_L foot_R 
```




<p id="gdcalert13" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Group Mirror"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert14">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Group Mirror](#heading=h.8ghqzc1kjvgc) can help you propagate groups from one side to the other.

<!-- [231006 - Wiki Doc - CFX - Anim Cleanup - Labeling Body Parts - 01.mp4](https://drive.google.com/file/d/15eUOpLDCuRL7nUqmvsVB_10FHseHnQdm/view?usp=drive_link) -->

Mesh penetrations with other objects

Any sort of object that will act as a passive collider in the cloth sim will be exported along with the cleaned up character as a separate file. These colliders may need to be additionally animated in the pre-roll  frame range, and one needs to check for possible geometry penetrations with the character, and prepare allowance for the cloth to gather in-between character and collider.

<!-- [231006 - Wiki Doc - CFX - Anim Cleanup - Penetration other objects - 01.mp4](https://drive.google.com/file/d/15ctfxAFI0pg5zgeC4H09c9g9utXvipNC/view?usp=drive_link) -->


##### Overall Delta Mush and Smoothing

Delta Mush is at the heart of the cfx pre/post-sim process. It gets rid of most of the issues that could arise during simulation. DM and smoothing will make your character look slick like a 🐬. DM and Smooth affect the geometry in a major way and one has to be careful to preserve the performance and silhouette established by the animator. Make sure you pay special attention to ball joint areas like shoulders, elbows and knees, and try to preserve them as much as possible, as these are the ones that usually contribute the most to a character's silhouette.

<!-- [231006 - Wiki Doc - CFX - Anim Cleanup - Overall DM & Smooth - 01.mp4](https://drive.google.com/file/d/15byJSupDjovCnWdA4iHHJGSulDT2hVkW/view?usp=drive_link) -->

Detect mesh penetrations and compression

At this point, you will likely still have self penetrating geometry around joint areas. Some might be obvious mesh penetrations, while some might be mesh pinching that might give you similar trouble during your cloth sim.

In order to properly address these joint areas manually, we want to prepare point groups with 

<p id="gdcalert14" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Detect Penetrations"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert15">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Detect Penetrations](#heading=h.3yhpth9rdd6l) to be detangled and prepare attributes that indicate compressed polygons with 

<p id="gdcalert15" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Compression Analysis"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert16">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Compression Analysis](#heading=h.ic6dul4wkce1) so we can tackle specifically these zones without affecting the surrounding polygons too much.

Combining both might help you keep better temporal consistency, as seen in this screen recording.

<!-- [231006 - Wiki Doc - CFX - Anim Cleanup - Mesh penetrations and compression - 01.mp4](https://drive.google.com/file/d/15buBBrzUuFNeIvyj24YcBQo16f9mhyiF/view?usp=drive_link) -->


##### Detangling Joint Areas

You can use 

<p id="gdcalert16" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Joint Section"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert17">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Joint Section](#heading=h.5kxjhcn7zlsv) and 

<p id="gdcalert17" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Joint Detangle"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert18">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Joint Detangle](#heading=h.p8eq6r40rxc6) for that purpose. The tool's descriptions and videos should explain the process well enough.


##### Recover original Anim mesh

As the last step of geometry processing, you want to make sure you did not affect any visible part of the body. A simple mask and blendshape will help you recover the original mesh from anim in those areas.



<p id="gdcalert18" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image11.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert19">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image11.png "image_tooltip")



##### Customizing the collision geometry

It is not necessary to export the complete body to be used as a passive collider for the sim. It might be needlessly heavy and some parts of the body might even get in the way. Here are a few guidelines:



    * trim the body parts that are not needed for sim if they won't or shouldn't affect the cloth sim
    * use proxy or lower res geo if you think cloth might get caught in them (feet, shoes, hands, head)
    * Approximate fur shapes with proxy geo. 2 way collisions between cloth and fur are probably not needed on most cases



<p id="gdcalert19" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image12.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert20">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image12.png "image_tooltip")



##### Delivering a revised body mesh to Lighting

You will deliver the modified body mesh to lighting. It needs to have the original attributes from the animation publish, and you want to make sure you tidy up your own mess. Additionally, since you are already working with the "rest" state / model pose in your .hip file, add a "rest" attribute describing the model space, since this will likely be fed to an AOV used by Compositing.

This render mesh is not the exact mesh you'll be using as a passive collider for your cloth sim and lives in the same original world-space as the published animation cache.

If asked by lighting, you can delete the polygons that will not be seen on screen, to make sure there won't be body mesh penetrations between cloth and body down the line.

<!-- [231006 - Wiki Doc - CFX - Anim Cleanup - Revised body mesh for lighting - 01.mp4](https://drive.google.com/file/d/15_k7gjKgvjjxBY9ebE536T8BNRiQNwyJ/view?usp=drive_link) -->


### Shot based simulation in Marvelous Designer

If everything above was set up correctly, this is the easiest and quickest part of the whole process.

You should start from your latest master MD file. Import the animation .abc and save your file under your shot folder structure under fx/marvelous. The initial frame should match the model pose you have been working with during modeling. You can run a quick sim in place in stable mode (quality 5) to make 100% the cloth has settled. Then just run the sim for the shot by pressing  "Record" in the timeline.


##### Jittering

If jittering happens, turn up your sim quality to 7 in the timeline, and run a sim in place on the initial frame at 7 (it will use the setting quality 7 as well). Cloth has different behavior at different levels of quality, and it's important not to waste the first frames of the pre-roll recovering from a mismatch in sim quality. In a lot of cases, turning the quality up to 7 minimizes jittering, and there is usually no point going beyond that number (it gets worse most of the time) .

There are fixes we can do post-sim to take care of jittering, like 

<p id="gdcalert20" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Frame Interpolate"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert21">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Frame Interpolate](#heading=h.ejwyoieb4wpz) or 

<p id="gdcalert21" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Frame Average"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert22">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Frame Average](#heading=h.tqxngo45pw66). They do take longer to set up than a perfect sim right off the bat, but what MD can't solve, it can't solve. Have a look at 

<p id="gdcalert22" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Fixing jitters and bad cloth shapes"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert23">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Fixing jitters and bad cloth shapes](#heading=h.h6wom0f6fh1v) to gauge the extent of what is possible as a post-sim process. Of course, it's always better to have it all work nicely straight out of MD.


##### Separating garments sims

It is highly advised to sim all garments in one file at the same time. If such a scenario is not possible, you can start thinking about which garment to sim separately. 

You could decide to sim only the pants first, solidify them, and sim the upper body's garments in a second pass, because the upper body cloth wouldn't resolve penetrations with the pants. This can solve some issues but solidify does not mean "use existing sim/animation" as a passive collider (as I wrongfully expected). MD will re-simulate the pants. It might therefore be more advisable to sim the pants and the upper body in separate files, and deal with the interactions and penetrations afterwards but get nice and solid results on both sims.


##### Segmenting Sims

It can happen that a sim is perfect from frame 975-1025, then suddenly everything starts to behave in an unexpected way. If that happens, let it run to the end and then go to a frame right before the incident. You can start simulating in place and push/pulling the cloth to anticipate the problem and solve a future issue. (Don't change frames, otherwise you lose your edit). Then, while still on that frame, simply hit "Record" again and MD will sim from that frame onwards, using your edits as an initial state. You'll end up with two sim layers in your timeline. Name them according to what they represent. You now have a jump in the cloth animation, though. This can be solved in post-sim by interpolating from a frame before the jump to another frame after the jump with something like 

<p id="gdcalert23" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Frame Interpolate"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert24">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Frame Interpolate](#heading=h.ejwyoieb4wpz) in Houdini, or simply 

<p id="gdcalert24" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Frame Average"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert25">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Frame Average](#heading=h.tqxngo45pw66).

<!-- [231004 - Wiki Doc - CFX - Marvelous Designer - Segmented Sim - 01.mp4](https://drive.google.com/file/d/15nzyCPcB8WzWZ4RS1unu2SLpUdKtcz-I/view?usp=drive_link) -->


##### Sacrificing Garments for the greater good

If one specific garment becomes the source of trouble and seems to be the cause for everything going wrong in the sim, don't sim it. If it is a garment laying underneath the others, it could be point deformed from the model pose in houdini to follow the body movement and exported along the rest  of the animation as a passive animated collider just like the rest of the body. animation can still be reintroduced during post sim with vellum and leaving only the most obvious fabric areas to be simmed while pinning the rest of the problematic points.

The easiest is just to plainly ignore the piece of cloth and deactivate it, knowing you will have to fit it back in post-sim over/under the rest of the other simulated cloth with point-deforms and curated vellum sims. This will be time consuming, though, but might still be the best option in certain cases.


##### Exports

You will need to export 2 files: .abc and .usd

.abc carries the animation and uvs, but disregards the naming of garment pieces (@path, @name)  while usd messes up uvs, does not export animation at this point, but is able to preserve @path and @name

The idea is to get the best of both worlds and the tool 

<p id="gdcalert25" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Attribute Copy By Piece"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert26">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Attribute Copy By Piece](#heading=h.1gluef6btqt0) will help you do that.

Before exporting, set the current frame to the first frame, make sure your viewport is **NOT** in "Thick Textured Surface" mode, hide the patterns you don't want to export or were not simulated, and export .abc and .usd.

Since MD is does not have an option for 2.976fps, I like to call my file the same as the setup file with a "_24fps" suffix if the project is at 23.976fps, to make sure that discrepancy is accounted for after import in a dcc:

RAC_070_maleRaccoon_AllGarments_v002.zprj -> RAC_070_maleRaccoon_AllGarments_v0022_24fps.abc \
                                                                               	       RAC_070_maleRaccoon_AllGarments_v0022_24fps.usd

These are the options I used successfully:



<p id="gdcalert26" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image13.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert27">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image13.png "image_tooltip")
[       ](https://wiki.jammvisual.com/uploads/images/gallery/2023-10/image-1696376854720.png)

<p id="gdcalert27" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image14.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert28">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image14.png "image_tooltip")


Tips and considerations:



* It is common to go back and forth between animation cleanup and cloth sim, as it is not always immediately obvious which parts of a body's mesh will represent an issue during simming, especially when it is the first iteration of a shot (up to 3 times is normal).

 


### Simulation in Vellum

This would be a complete chapter that needs to be documented. It should highlight the benefits of using Vellum over MD, the main differences between the two approaches, how they can complement each other, and when to choose one over the other.

To be filled out.


### Post-Sim Cleanup


#### Ingesting MD caches

Ingesting MD exports in houdini is fairly simply, but a few steps need to be taken care of:



* Retiming the cache from MD's 24fps to 23.976fps (that is, if the Houdini project is at 23.976fps)
* Adopt Houdini's _m_ unit (MD is usually either in _mm_ or _cm_)
* Setting the @path and/or @name to something that suits our naming schema
* Copy @path / @name attributes to the animated mesh using 

<p id="gdcalert28" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Attribute Copy By Piece"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert29">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Attribute Copy By Piece](#heading=h.1gluef6btqt0)
* Delete any unwanted geometry (utility patterns, topstitches, etc...)
* Transform the geometry back to animation space 

<!-- [231007 - Wiki Doc - CFX - Post-Sim Cleanup - Ingesting MD caches - 01.mp4](https://drive.google.com/file/d/15Y_7WzPJ9V3iYQdLcHdQv5so4VMphSUq/view?usp=drive_link) -->


#### Fixing jitters and bad cloth shapes

At this point, the frame range that really matters is the shot's frame range (-1/+1 for correct motion blur). The pre-roll can be ignored.

If the movement of the character does not wander off too far from its model pose you should not have much to fix or even nothing at all. There is no magic global de-jitter/detangle that you can run on all garments that would not introduce penetration or a loss of detail. Garments should be processed individually and fixes tailored to a specific performance and cloth cache version.

Keep in mind that whatever you do post-sim is usually agnostic of collisions and penetrations, that a cloth solver works very hard to resolve. Introducing these new issues are what you 'll need to keep an eye on, at this stage.

Here are the tools that will help you solve most common issues:



* Edit Sop / Soft-transform Sop
* Point-Deform Sop
* Peak Sop
* Blendshape Sop
* Delta-Mush Sop
* 

<p id="gdcalert29" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Post-Sculpt"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert30">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Post-Sculpt](#heading=h.3tvt6gaa0qf5)
* 

<p id="gdcalert30" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Frame Interpolate"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert31">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Frame Interpolate](#heading=h.ejwyoieb4wpz)
* 

<p id="gdcalert31" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Frame Average"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert32">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Frame Average](#heading=h.tqxngo45pw66)
* 

<p id="gdcalert32" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Find Seams"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert33">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Find Seams](#heading=h.dm7ou2i2yj64)

The following videos show some example techniques of how to fix jitter and penetration issues:


##### Garments simulated separately in MD:

Shows how to make two separately simulated sets of garments work together.

<!-- [231007 - Wiki Doc - CFX - Post-Sim Cleanup - Fixing jitters and bad cloth shapes - 01.mp4](https://drive.google.com/file/d/15VhPpSuM8BWy3QeE49cC9vX5oLFzcvcu/view?usp=drive_link) -->


##### Jittery garments

Garments get compressed in MD and start jittering as a result. A few ways to recover from it.

<!-- [231008 - Wiki Doc - CFX - Post-Sim Cleanup - Fixing jitters and bad cloth shapes - 02.mp4](https://drive.google.com/file/d/16RDIetf0TEsDIeY0pQD9Q2qQVsPCUjj6/view?usp=drive_link) -->


##### Introducing wrinkles, stealing folds

One example of how delta mush can be used to "track" a shape onto a garment. In this case, the back of the sweater between the shoulders had a moment towards the end of the shot when it started to feel flat (especially after seeing it in lighting). Delta mush was used to steal a more interesting frame and reintroduce it in this area.

<!-- [231007 - Wiki Doc - CFX - Post-Sim Cleanup - Stealing folds - 01.mp4](https://drive.google.com/file/d/15US8uUiiMiAT2yD96zusc0murTnVxQKB/view?usp=drive_link) -->


#### Point deforming entire garments

Some garments are not part of the simulation in MD. The reason could be that they systematically introduce too much jitter because of too many fabric layers. One should always choose to sim a garment over a prost-process solution, though, if possible. If the garment is indeed a problem for simulation, it can still be point deformed as a post-process to match the body and other simmed garments.

It won't have cloth dynamics, but it might not stand out as static, as all other garments are already nicely folding and wrinkling, and the garment chosen to be point-deformed are usually secondary ones (scarf, tie, belt, sometimes the collar area of a shirt, shirt's cuffs....). 

Here an example of point deforming a tie:

<!-- [231008 - Wiki Doc - CFX - Post-Sim Cleanup - Point deforming entire garments - 01.mp4](https://drive.google.com/file/d/16RCHhouVqetDmCvik6b-ycqtzGsJSsah/view?usp=drive_link) -->


#### Additional Vellum Sims

Some looser garments may require additional animation when point deforming is making the garments feel stiff or not affected by inertia or gravity. 

Here is an example of a lose part of a scarf being simmed in vellum:

<!-- [231008 - Wiki Doc - CFX - Post-Sim Cleanup - Additional Vellum Sims - 01.mp4](https://drive.google.com/file/d/16QwQ8afUvU90_yKY5fqq95ktNjwsMNd-/view?usp=drive_link) -->

Here is another example showing how to extend a good MD simulation further, by using vellum and its convenient constraints:

<!-- [231008 - Wiki Doc - CFX - Post-Sim Cleanup - Additional Vellum Sims - 02.mp4](https://drive.google.com/file/d/16NtZdCwqitxJ_6t0lhhVKMopQ5d8fnId/view?usp=drive_link) -->


#### Checking all garments together for penetrations

The videos above show how the current garment being worked on is always checked in the context of all other garments, both at the triangulated mesh from MD and the thick render mesh. It's important to keep other garments in mind while you wrangle the mesh.

Use a color scheme of vivid colors to tint your different pieces of cloth and better identify penetrations. 

<p id="gdcalert33" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Cursor Box"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert34">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Cursor Box](#heading=h.2sw5vf4q1m4a) or network bookmarks can help you to always keep the final result a click away from the network area you're currently working with.


### Wrapping Render Geometry

Considerations:



* The initial sim frame might not be matching the model's (published MD tri model)  shape 100%: -> fixable
* Topology of the simulated garment might be different from the published MD tri model: -> still usable
* If uvs have changed between the MD model phase and the MD shot sim, our core idea of mesh matching has been broken. While manually repositioning garments to match their original UVs might be possible, it's preferable to track down when and where the discrepancy happened and fix that step of the process, since it might introduce further issues in other shots or pipeline steps.

Wrapping process:



* making sure we have a static tri model that matches the shape of the render model extremely closely. It can be taken from:
    * The initial frame of the sim (if the above steps of the workflow have been applied, this should be our standard workflow)
    * The original published MD Tri model used to retopo and build the render model, if the point count are still identical
    * a massaged version of the initial frame of the MD sim, deformed to match the render model as closely as possible (luckily, there is still a bit of leeway and mismatch that seems to be forgiven)
    * if perfect consistency of the "rest" AOV is needed in comp, then import and published MD tri model is necessary, as its v@P will become the "rest" throughout the project
* Establish the correspondence between model/static pose of render and MD tri model using the vex _xyzdist_ function, and storing a prim id and the barycentric coordinate uv 
* Store deltas according to a reference per face/point coordinate system (using the Poly Frame Sop as our base)
* Find the same prim and uv on the animated MD tri mesh and re-apply the deltas
* Buttons and other hard parts of the mesh should be isolated and wrapped separately as packed to avoid deformation.

In practice, the history of the render model's UVs (we're only talking about the utility uv set meant for this purpose, not the uv set set used by textures) is unknown, and there might be slight difference between the ideal location the a render model's point should wrap to and its actual result, implied by its uvs.  

In practice, it is easier to wrap uv separated patterns/panels to their MD tri counterparts, apply some Delta Mush for shape recovery after wrapping and finally fusing the panels back together.

Here are some code snippets, used in the video `(no code blocks in google personnel accounts)`:

int prim;

vector uv;

xyzdist(1, v@uv2, prim, uv);

matrix xform = primuv(2, 'xform', prim, uv);

i@tgt_prim = prim;

v@tgt_uv = uv;

4@xform_rest = xform;

—---

matrix xform = instance(v@P, v@N, {1,1,1}, {0, 0, 0, 1}, v@up);

4@xform = xform;

—---

matrix xform = primuv(1, 'xform', i@tgt_prim, v@tgt_uv);

v@P = v@P*invert(4@xform_rest) * xform;

<!-- [231008 - Wiki Doc - CFX - Post-Sim Cleanup - Wrapping Render Geometry - 01.mp4](https://drive.google.com/file/d/16POmMGEMYG5srXG6r-CK15vF8hgq2NNI/view?usp=drive_link) -->


### Knitted garments

While this step is not a cfx task per-se, since cfx is responsible for providing a renderable model to the lighting dpt., it is best taken as a final step in the cfx process. While this is beyond the scope of this workflow document, here is a brief description of how it was implemented on the "Vizio Racoons" project. 



<p id="gdcalert34" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image15.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert35">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image15.png "image_tooltip")




<p id="gdcalert35" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image16.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert36">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image16.png "image_tooltip")


<!-- [231008 - Wiki Doc - CFX - Knitted garments - 01.mp4](https://drive.google.com/file/d/16IFFgd3Ck0pIZKfSmJwwc373WN0T80nr/view?usp=drive_link) -->


---


## Tools

These tools were created while doing cfx on Vizio_raccoons (Sept. 2023). They are mainly intended to get animation caches ready for cloth sim and post-sim cleanup. While some hdas are only relevant to cfx type tasks, and should be categorized as such, some others should be moved under their relevant categories. H20 has a new organization under Tab Menu (with sub menus, similar to Labs'), so we could adopt the same type of classification.

They currently live under: Tab Menu/fred, as defined by Interactive/Shelf Tools/Context/Network Pane/Sop/fred


---


### Attribute copy by piece



<p id="gdcalert36" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image17.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert37">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


<!-- ![alt_text](images/image17.png "image_tooltip")
[ ](http://wiki.jammvisual.com/uploads/images/gallery/2023-09/image-1696005828760.png) -->

<p id="gdcalert37" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image18.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert38">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image18.png "image_tooltip")


This tool will copy attributes like @path or @name by piece. It is based on connectivity, (point count), distance between input geometry.

If one exports both .abc (animated, no @path, good UVs) and .usd (static frame, good @path/@name, bad UVs), by using this node, one should get the best of both abc/usd exports.

 _Gotchas_:



    * distance tolerance may need to be adjusted, depending on the units used in Marvelous Designer
    * it is recommended to use a color by attribute using @path on the output to check for success (unsuccessful assignment have no @path and but can be solved with another iteration of the node and some fusing, as seen in the  screenshot below)



<p id="gdcalert38" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image19.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert39">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image19.png "image_tooltip")




* Inputs: **2**
* Cook: **~<span style="text-decoration:underline;">3 sec</span>** for complete cloth garment set on Vizio Raccoons
* Time dependent: if any input is \

    * Input 1 should have a Time Shift Freeze Frame, and attributes should be copied back to source to avoid recook.


---


### Blast by udim



<p id="gdcalert39" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image20.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert40">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image20.png "image_tooltip")


Isolate udim patches. If layout is consistent, it is a convenient way of isolating garments from a complete set, without risking relying on a possibly inconsistent @path attribute.

For example : Raccoon cloth were organized as follows



<p id="gdcalert40" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image21.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert41">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image21.png "image_tooltip")




* Inputs: **1**
* Cook: 10ms for 153K->91K prims


---


### Blast by uv range



<p id="gdcalert41" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image22.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert42">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image22.png "image_tooltip")


<!-- [230929 - Houdini Tools - Blast By Uv Range - 01.mp4](https://drive.google.com/file/d/16DQrNaBikmzhtcwB1EsUXsFFnk_GbCGV/view?usp=drive_link) -->

This will delete geometry within a rectangular patch of uv coordinates. This is useful for geometry with consistent UVs but inconsistent point counts, or when incoming @path is likely to change.



* Inputs: **1**
* Outputs: **2 **- 1: kept 2: deleted
* Cook: .13s on a 92K prims input


---


### Detect penetrations



<p id="gdcalert42" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image23.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert43">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image23.png "image_tooltip")




<p id="gdcalert43" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image24.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert44">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image24.png "image_tooltip")


Boolean based self-intersection check. Creates a point group containing all points found inside itself. This hda will highlight the created points in the viewport.

This node is pretty slow. It's recommended to restrict it to a group of primitives

This hda is most useful when used in combination with **Joint Detangle **(or any de-tangling operation)

_Gotchas_:



* Although the boolean method used is the most robust, it might still fail in certain cases, introducing pop if the detangle group is used in a smoothing process downstream
* Inputs: **1**
* Cook:
    * <span style="text-decoration:underline;">200ms</span> on a group of 15K prims
    * <span style="text-decoration:underline;">1.6sec</span> on 52K prims


---


### Compression analysis



<p id="gdcalert44" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image25.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert45">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image25.png "image_tooltip")


Similar to measure curvature but check the input geometry against the second input (usually A-pose or rest state).

Useful to isolate areas that need to be relaxed.



* Inputs: **1**
* Cook: <span style="text-decoration:underline;">300ms</span> on 52K points on first evaluation, 150ms for any further cook

Issues, limitations:



* add option to display output attributes


---


### Delta mush (nodes)



<p id="gdcalert45" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image26.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert46">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image26.png "image_tooltip")


Implementation of the Delta Mush Sop as nodes. This node should give result virtually identical to the DM node and could act as a swap, parameter values are the same and should give the same result.

Additionally, group types are not limited to points only, and a static rest attribute can be specified for convenience, instead of solely relying on a second input.

A quick reminder of the idea behind the tech: [Delta Mush for Smooth Deformations by R&H](https://vimeo.com/103666815)

Implementation as hda in houdini:



<p id="gdcalert46" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image27.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert47">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image27.png "image_tooltip")


This hda is mainly meant as an explanation of the concept of DM, and can serve as a base for future  shape recovery deformers.



* Inputs: **1 **(2)
* Cook: 88ms on 52K points (twice as slow as Houdini's DM Sop)


---


### Find seams



<p id="gdcalert47" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image28.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert48">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image28.png "image_tooltip")




<p id="gdcalert48" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image29.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert49">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image29.png "image_tooltip")




<p id="gdcalert49" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image30.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert50">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image30.png "image_tooltip")


This will detect garment seams for stitching, and prepare attributes and groups to be used in a "fuse" node.

As detection is based on distance, a reference is required (reference frame or static rest attribute). The default value for frame is $FSTART+1, since it could happen that stitches have not been fully resolved on the first frame of a cloth simulation.

The "fuse" button will create a "fuse" Sop with the fields initialized and linked to the expected corresponding parameters.

This hda allows for seamless back and forth between fused and unfused geometry (in conjunction with vertexsplit by uv), which is common in a cloth-fx workflow.

_Gotchas_: snap distance on fuse node might get fiddly to preserve exact point count through animation



* Inputs: **1**
* Cook: 168ms on 92K prims

Issues, limitations:



* add option to not exclude overlapping garments that would result in non-manifold geometry after fusing (pre-detect non-manifold after fuse inside hda)

 


---


### Follow geo



<p id="gdcalert50" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image31.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert51">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image31.png "image_tooltip")


[230930 - Houdini tools - Follow geo - demo - 01.mp4](https://drive.google.com/file/d/16DQsGw4-PoMUrGF800oaKY-zeyJLb_ZW/view?usp=drive_link)

Centers a given geometry in the viewport. Useful for checking match-move accuracy or avoid having to chase a subject throughout an animation.

**Set Viewport **button:  splits the viewport in as many views as checked cameras. Each camera (apart from **Shot**) is be centered on the "Follow Subject/Group", facing the "Orient/3 Points". View can be further adjusted (mainly rotate) to convenience with "Offset".

**[Shot]** : does not use "Orient"  and simply frames the subject to fill the frame while seeing it from the "Shot Camera" 's perspective (-> pan, tilt, zoom)

**Other: **uses an arbitrary user defined camera at a reference frame and tries to keep the framing and orientation on the subject (probably most useful with **[Shot]**)

This tool is meant as a standalone tool and does not do affect data in any way. It is pass through but is not meant to be part of a data flow.



* Inputs: 1 or 0 with node reference
* Cook: 16ms on 52K prims / much slower if **Smooth Jitter** is checked (it goes faster as you play the animation, as it uses Cache internally, not re-evaluate previous frames)

Issues, limitations:



* **Other** should be re-adjustable in viewport with the lock-viewport option and not rely  on external camera with ref frame
* **This node has an Object Network inside that ca evaluates regardless of where where we are in houdini. If you feel your network is cooking regardless of its dependency graph, this node might be the cause**
* Hide "Use Orientation" (since the python expression is working)?
* Has some serious flipping issues, since it's trying to keep Y-up
* set number of outputs to 0 ?


---


### Frame Average



<p id="gdcalert51" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image32.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert52">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image32.png "image_tooltip")


<!-- [230930 - Houdini Tools - Frame Average - Demo - 01.mp4](https://drive.google.com/file/d/167lKbjWV1wjyFaa9WyANz2FHsYrpiimK/view?usp=drive_link) -->

Useful for getting rid of mesh jittering.

Since sudden moves in mesh animation will be averaged out, **Blend** will help switching the effect on an off to help preserve those moments.

_Gotchas_: since the geometry is affected, it may introduce new mesh penetrations with surrounding garments that will need to be resolved.



* Inputs: 1
* Cook: (upstream graph cook time x **Number of frames)**

Issues, limitations:



    * This node could be enhanced by using delta mush in a smart way and resulting in better shape preservation


---


### Frame Interpolate



<p id="gdcalert52" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image33.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert53">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image33.png "image_tooltip")


<!-- [230930 - Houdini Tools - Frame Interpolate - Demo - 01.mp4](https://drive.google.com/file/d/165f68VEnUGKx4F4QaUQZws6dwhDDXrs7/view?usp=drive_link) -->

Used  to compensate for sudden changes in shape or "skip over" time segment that have a lot of jitter but interpolating between two boundary frames. If the mesh get unrealistically distorted due to linear interpolation, Delta Mush can help recover the original shape in a 2 step DM process (**Coarse:** recover large features, **Fine**: fix smaller jaggedness)



* Inputs: 1
* Cook:
    * 400ms for 12K points in mask attribute
    * add upstream graph cook time x **Number of frames **when using **Frame average**


---


### Group Boundary

 

<p id="gdcalert53" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image34.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert54">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image34.png "image_tooltip")


<!-- [230930 - Houdini Tools - Group Boundary - Demo - 01.mp4](https://drive.google.com/file/d/164e7qD7ZwuwpUQsqwkJHOA8PHd9lRBH8/view?usp=drive_link) -->

Creates a point/prim/edge group containing the boundaries/border/fringe/contour of the input group.

Issues, limitations:



* Only works for one group at a time
* One needs to select a pre-existing group, can't select primitives/points directly
* Inputs: 1
* Cook:38ms for a 7.5K input group in a 91K prims mesh with **Expand**=5


---


### Group from mask



<p id="gdcalert54" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image35.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert55">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image35.png "image_tooltip")


More of a convenience tool to quickly create a group from a float attribute based on a threshold. Handy for seeing attribute and created point group at the same time without having to look for visualizers and select groups from the viewport just to see the result.



* Inputs: 1
* Cook: 2ms for 45K points


---


### Mask from group



<p id="gdcalert55" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image36.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert56">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image36.png "image_tooltip")


<!-- [230930 - Houdini Tools - Mask from group - demo - 01.mp4](https://drive.google.com/file/d/15zweJd1gSUDc7NG65MsxPPpN27pQgzqk/view?usp=drive_link) -->

Creates a float attribute (usually used as mask) from a group. This node has 2 falloff option : **Inner** and **Outer **that can be further refined with remap options. Since distance is calculated <span style="text-decoration:underline;">along</span> the geometry , a reference is required to ensure temporal consistency.

Together with _Group From Mask,_ a user shouldn't have to worry too much about having to convert back and forth, depending on a node's requirements.



* Inputs: 1
* Cook: 4ms for 45K points


---


### Mask expand



<p id="gdcalert56" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image37.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert57">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image37.png "image_tooltip")


<!-- [230930 - Houdini Tools - Mask expand - demo - 01.mp4](https://drive.google.com/file/d/162eOUSbzoFQDb_w4m3SqPsjO_bdVipiN/view?usp=drive_link) -->

There are 2 methods: **Expand**, **Smooth/Remap**

**Expand** always meets the idea, but is pretty slow, while is certain cases a **smooth** of the attribute with a **remap** can get the job done just as well and is much faster.



* Inputs: 1
* Cook:
    * 120ms for 45K points for **Iterations**=4
    * <span style="text-decoration:underline;">600ms </span>for 45K points for **Iterations**=20

Issues, limitations:



* VEX "neighbours" is slow, should only be computed once and stored as an array, further nested iterations should happen in OpenCL
* accumulation is based on "max", so having a shrink mode or negative iterations could probably work by accumulating according to "min"
* adding an option of a reference rest/frame would make the cooking much faster but input attributes are usually time dependent. -> Useful?
* There are likely some better ways of having decimals instead of iterations. Necessary?


---


### Group mirror



<p id="gdcalert57" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image38.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert58">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image38.png "image_tooltip")


<!-- [230930 - Houdini Tools - Group Mirror - demo - 01.mp4](https://drive.google.com/file/d/164QRCnvXGKZiNGIGILAmU2WeXd7sBuAh/view?usp=drive_link) -->

This tool will try to replicate groups created for one side of a geometry to the other side and rename them according to "L"-> "R"

A **rest** attribute or a static **Frame** can be chosen to use as symmetry reference.

If the model is not symmetrical but has** Symmetrical Topology**, by selecting an edge (or a few edges if the geometry is discontinued) on the "centerline", it will attempt to find a solution (it will do "punch through" edge loops automatically)

Displaying **Mirrored Groups** helps identify if the symmetry was successful



* Inputs: 1
* Cook:40ms for 42K prims on first cook (seems slower than that...) 

Issues, limitations:



* Graceful error handling:
    * when there is no group selected
    * when no symmetry is found
* in** Symmetrical Topology** mode, indicate failing T-junctions with red dot and give a warning, so a user can add edges to the selection
* can't use wildcards in group, one has to add the groups one by one
* colored display only works for primitive groups
* optimize and compile
* could be extended to mirror attribute values
* does not properly mirror groups that span across the "centerline"  should offer a choice of
    * max/min for unique groups for non replicates groups
    * split mirror if one wants new groups


---


### Joint section



<p id="gdcalert58" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image39.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert59">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image39.png "image_tooltip")


<!-- [231001 - Houdini Tools - Joint Section - demo - 01.mp4](https://drive.google.com/file/d/15voHe_fmMS8uBSfzWw3eY-tVmY1vNTSs/view?usp=drive_link) -->

**Group**: a selection of a few prims  spanning across two groups (found). It is best to select 2 consecutive polygons spanning across 2 "body parts" group, opposite from an area that needs to be detangled.

**Body Part List**: list of groups that will be looked up when. If the prims in **Group **were found in any groups in that list, they will be listed above in **Found Groups**: grpA - grpB

The "section" is oriented, and there is a triple edge indicating it. The section carries an  "__sectionmask" attribute that can be used in **Joint Detangle** to isolate a direction, as shown in the video.

This tool is best used with the display flag on input geometry or downstream connected **Joint Detangle. **It is a core component of animation pre-sim cleanup.



* Inputs: 1
* Cook:70-100ms

Issues, limitations:



* hda is still created with its old name: joint follow. If the hda get move, it should be renamed to joint_section, it still gets created as joint_follow, because of its namespace
* get rid of kinefx viewport UI, useless and misleading in the context of this node

 


---


### Joint Detangle



<p id="gdcalert59" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image40.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert60">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image40.png "image_tooltip")


<!-- [231001 - Houdini Tools - Joint Detangle - demo - 01.mp4](https://drive.google.com/file/d/15vRIsTveydTX_IPvbgOmXfKMCPFN9-EK/view?usp=drive_link) -->

Along with 

<p id="gdcalert60" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: undefined internal link (link text: "Joint Section"). Did you generate a TOC with blue links? </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert61">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

[Joint Section](#heading=h.5kxjhcn7zlsv), this tool is a core component of animation pre-sim cleanup.

This node acts as a step-by-step process, summarizing the common tricks used to detangle geometry for cfx. The order and layout of the parameters is meant to reflect the order of these steps, as shown in the demo video.



* Inputs: 2 (3)
* Cook:<span style="text-decoration:underline;">300ms</span> for 52K points

Issues, limitations:



* Delta mush has a bug with the cached group on its second input. While changing parameters, groups get affected internally, and DM through an error, hitting **Debug** twice or toggling **Pin Border Points** will force DM to refresh. The above screenshot shows which parameters need a refresh.


---


### Post Sculpt



<p id="gdcalert61" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image41.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert62">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image41.png "image_tooltip")


<!-- [231001 - Houdini Tools - Post Sculpt - demo - 01.mp4](https://drive.google.com/file/d/15vL54hZtL1TXFj9F6qKwcF5n6qRoOQaD/view?usp=drive_link)

[231001 - Houdini Tools - Post Sculpt - demo - 02.mp4](https://drive.google.com/file/d/15scYMSa94cASerpmfRaXwb1k5KowPjJC/view?usp=drive_link) -->

This tool is  useful for both anim pre-sim cleanup and post-sim cloth cleanup.

Compared to a standard **Edit**, it will try to preserve the edit regardless of the input orientation changes in animation (as best seen in the second demo video above), based on the sculpt done at the **Sculpt Frame**.

It's recommended to first do the edit on a given frame until satisfied, and then move those edits inside the post sculpt, so as not to lose the context (template flags).

Additional M**ask** and **Group** can be created for further processing of the affected areas downstream.



* Inputs: 1 (2)
* Cook: <span style="text-decoration:underline;">100ms</span> for an edit of 1.8K points on a 52K point model

Issues, limitations:



* Instead of using delta mush to recover distorted shapes, it would be preferable to use DM as the principle to introduce the deformation in the first place instead of vertex frame correspondence, and that way get much better temporal consistency, or a mix of both techniques


---


### Marvelous Alembic Rop



<p id="gdcalert62" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image42.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert63">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image42.png "image_tooltip")


Marvelous Designer does not have a choice for 23.976fps and 24fps is the closest. MD imports alembic which is time based, so fps matter.

This node will take a frame based cache (fps agnostic) written in the current scene at 23.976fps and cache it to .abc in a 24fps timeline. It prevents one from converting a scene from one fps to another back and forth, for the sole purpose of suiting MD.



* Inputs: 1
* Cook: &lt;1min for a 36Mb .abc of 30K prims over 135 frames

Issues, limitations:



* The tool should not rely on JVX Rop, as the output is solely destined to Marvelous. It also makes the process slower and cumbersome due to JVX Rop's need for re-evaluation.
* The tools keeps a .hip of the conversion file for sake of debugging. Since it never failed once during Vizio, we should  cleanup that file after a successful .abc
* manage input cache and output alembic file as true file objects in TOPs for better task tracking if possible.


---


### Relax (slide)



<p id="gdcalert63" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image43.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert64">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image43.png "image_tooltip")


<p id="gdcalert64" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image44.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert65">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image44.png "image_tooltip")


This is performing a smooth while keeping points on the geometry. Since it can use a second input as the adhesion surface it becomes useful for conforming a model onto another or have cloth fit snugly to a body while relaxing the topology.



* Inputs: 1
* Cook: <span style="text-decoration:underline;">400ms</span> to adhere 4K points onto 52K prims

Issues, limitations:



* The tool is pretty slow and not suitable for animated inputs
* compiling the feedback loop makes it worse
* the whole thing should be moved to openCL


---


### JVX Read Information



<p id="gdcalert65" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image45.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert66">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image45.png "image_tooltip")


Convenience tool to check for name, version, frame range and date of a jvx published cache (geometry or camera).

It can serve as a quick check to see if a version is old, or if the .abc has been exported at the correct fps (look for weird fr. range and decimals)



<p id="gdcalert66" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image46.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert67">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image46.png "image_tooltip")


<!-- [231005 - Houdini Tools - JVX Read Info - demo - 01.mp4](https://drive.google.com/file/d/15jpCdtT3sWBi3gJbqTk4OCy4X1CIBqaF/view?usp=drive_link)  -->


### CursorBox

<!-- [231001 - Houdini Tools - CursorBox - demo - 01.mp4](https://drive.google.com/file/d/15tId06POc9iyM9tWnYt1Ftocf3fPUbS4/view?usp=drive_link) -->

<!-- [231001 - Houdini Tools - CursorBox - demo - 02.mp4](https://drive.google.com/file/d/15tv6AiLM641YqdQfODouAU7GtKl-VVli/view?usp=drive_link) -->

This is a shelf tool that is best assigned to a keyboard shortcut. It is meant to be a sort of toolbox one carries around a network, summoning it by hitting a shortcut. It becomes useful when networks become cumbersome to navigate even with bookmarks, and when jumping around or zooming in/out and panning gets tiring.

The demo videos show its usage for quick display toggling, before and after situations, applying a recurrent process as tests...

Issues, limitations: 



* when dropped manually into a network box, it will have to be manually taken out, otherwise it will stretch that netbox to wherever it is summoned.
* add preferences for default netbox color