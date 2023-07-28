---

## 05/22/2023

**Goal**: Start to go through and understand the work done by Matt in the previous projects and install all necessary dependency's and software

- Managed to get older chat GPT-3 software working with Matt's old code fairly well, found some issues that will prevent us from training the model the same way that he managed
- Started to work on getting through the game files and started setting up necessary files and software for the Oculus

**Issues**: A lot of the methods and functions that where previously used have been made obsolete and no longer function, unity is not showing game-files properly

---

## 05/23/2023

**Goal**: Finish going through older code and start working on better understanding the unity side of this project

- Mostly understand the old code at this point and what it was working to achieve, given how little of the original I will need I think it might be best to start from scratch on that aspect.
- Finally managed to upload game files to my quest and attempted to run the game, game does not run unfortunately, however on the bright side I can now upload to my quest.
-Started to learn more unity  

**Issues**: Game does not work in its current state, might be best to build it from scratch. Building the game will probably take a significant portion of time

---

## 05/24/2023

**Goal**: Continue work on unity side of code and start to look for 3D photogrammetry software that can help with the process

- Meshroom looks like the photogrammetry software I will go with for the time being, I can export the results to blender and then to unity to get a pretty good looking play space, the more photos the better
- Continued to research into unity and started to build smaller test games
-looked into file conversion software for the HEIC files that my phone produces

**Issues**: Meshroom is painfully slow at processing the 3D mesh maps, might be something best left to process overnight instead of waiting for each mesh to finish, learning unity is a tad bit slow at the time being but progress it being made. Converting HEIC files from my IPhone is a little bit of a pain but I think I have a good work around

---

## 05/25/2023

**Goal**: Work on building unity code and integrating custom scripts within unity, work on integrating 3D scans into unity game

- Got a very light version of the VR game running on the headset, very basic however it does work.
- Managed to integrate a 3D object into the VR game, hopefully a full scale room model can be done next.
- Worked on general unity skills

**Issues**: Still working on getting the 3D meshing to look good, probably need to take an even greater amount of pictures in order to get a better fidelity, going to attempt a rudimentary room scan tomorrow.

---

## 05/26/2023

**Goal**: Further work in unity and getting room scale 3D scan into Unity

- Built upon previous days work and started adding basic game components to the unity game
- Got a crude 3D room scale scan into the unity game
- Worked on general unity skills

**Issues**: 3D scans still don't look the best and I'm having some issues getting textures to look the same between unity and blender.

---

## 05/30/2023

**Goal**: Start getting Unity to talk with Open AI.

- Looked into methods of integrating python scripts into Unity, doesn't seem to have the full functionality as hoped
- Looked into importing Open AI into C# but it seems the library's wont work at the moment
- Successfully experimented with socket between python and C#, may just have a Python server run on a local machine and have the Oculus socket questions through it.

**Issues**: In order to socket between the Oculus and the python script I would need them on the same network or at least have the laptop portforwarded, I think windows will let me do that but further investigation is needed

---

## 05/31/2023

**Goal**: Start getting Unity to talk with Open AI, Continue working on socketing

- Fully integrated OpenAI into C# to the degree required with socket
- Continued work with Unity and developing Unity skills
- Got a version of ChatGPT to work through unity inputs, sockets through a built in C# script in the game to a python OpenAI script and then sends it back to the game to be displayed

**Issues**: While I have it working through keyboard inputs I don't have it through speech as is the final goal, tomorrow will be spent researching how best to achieve that goal.
---

## 06/01/2023

**Goal**: Get unity to work with text to speech and start working on getting AI on the Oculus

- Got a model of the AI game onto the headset however it is having difficultly reaching out to the data receiver server
- Text to Speech research shows that oculus has some methods for implementing such functions

**Issues**: Can't connect to the data receiver as hoped, will try to setup a server through ssh, need to figure out keyboard inputs on the Oculus quest
---

## 06/02/2023

**Goal**: Get unity to work with text to speech and start working on getting AI on the Oculus, work with SSH to send data to the Oculus

- Setup a basic program to allow testing of Data Receiver over the network
- Found the needed program for text to speech working on figuring out how to work with it at the moment.

**Issues**: Can't make any python imports via ssh at the current time likely need permissions to do so. Text to Speech research has been admittedly slow
---

## 06/05/2023

**Goal**: Get unity to work with text to speech and start working on Speech to Text

- Got TTS to work in Unity using the Oculus SDK Package
- Started work on getting Speech to Text to work for answer input

**Issues**: Still can't make any python imports via ssh, hopefully Speech to Text will go better than Text to Speech did.
---

## 06/06/2023

**Goal**: Get STT working through sockets, send answers back to unity

- Got Speech_Recognition to work in python with the socketed unity data
- Successfully asked a question through speech and got a spoken response back.

**Issues**: Need to make it so program can be asked more than one question before being restarted
---

## 06/07/2023

**Goal**: Work on uploading DataAudioReciever.py working in the anaconda environment 

- Successfully uploaded all needed files and libraries after setting up a new environment using python 3.7 instead of 3.11
- The program now runs however I believe the ports are giving issues.
- Started tinkering more with 3D mapping rooms, some success so far.

**Issues**: Unable to send request to the program at the moment with unity giving this error: SocketException: No connection could be made because the target machine actively refused it. Processing time of 3D mapped still takes quite a while.

---

## 06/08/2023

**Goal**: Continue working with the 3D mapping the was started yesterday, work on socketing a .wav file to unity instead of sending over a string

- 3D mapped the engineering room with a lot better success than last time, going to attempt another one
- Ports were configured to allow me to connect unity to the script

**Issues**: Socketing the .wav file has given me a lot of issues so far, still trying a couple of methods, will work more on this tomorrow as well as improving the in game mechanics.

---

## 06/09/2023

**Goal**: Get .wav file to send to unity, better in-game mechanics, do more 3D mapping

- Successfully got the .wav file over to unity, crashing issue has popped up however every time this is done
- 3D mapping is looking a lot better but still more room for improvement based upon what we learned with the last map (Add distinguishing marks to room before scan, take lots of picture 200+ is preferable)

**Issues**: Unity is hard crashing every time I run my script now and I'm not 100% sure why.

---

## 06/12/2023

**Goal**: Fix the hard crashing issue in unity and get STT implementation fully implemented 

- Rewrote the sending and receiving C# file and added two addition files for actually playing the audio once its received. 
- 2nd 3D map of engineering room finished, looks really well might have to consider doing the last touch ups in blender however I'm going to wait until I'm further in the game for that.
- STT Finally works in a demonstrable capacity.

**Issues**: Haven't gotten to test on the oculus or with the new language model yet, will be a goal for tomorrow.

---

## 06/13/2023

**Goal**: Start working on porting game over to oculus and make game more interactive

-Got new version of the game to work on the oculus along with a few interactive elements.
-Cleaned up some of the code a bit to allow for multi-threading and hopefully eliminate some of the lag issues.

**Issues**: Can't use the AI yet as I haven't fully figured out ports yet, The 3D mesh badly lags the game whenever in scene. Game freezes a little when the script is run.

---

## 06/14/2023

**Goal**: Get game working in VR fully, integrate Lipsync

- Can now remote from my laptop to the headset, headset can now make request to the python script.
- The game is now fully implemented in VR as well as on the computer, can be tested in both environments.
- Implemented a rudimentary Lipsync script into the game so the model actually appears to be talking when audio is being played
- Fixed numerous issues with the python script that would cause crashing if blank audio was sent along with if the AI response was blank

**Issues**: Still having that freezing issue while the game is processing questions, game while mechanically mostly complete is really bare on the visual end.
---

## 06/15/2023

**Goal**: Work on the visual end of the unity so it looks better.

- Added some different scenes along with visual effects.
- Learned how to load in different scenes in order to make transitions better game spaces.

**Issues**: Still having aforementioned freezing issue.
---

## 06/16/2023

**Goal**: Work on integrating with Alex's API to get more accurate results

- Successfully got the VR chatbot to work on the dataset for more accurate answers 
- Worked on tuning the socket request with some limited success

**Issues**: Loading times have gotten even worse while waiting for the response to get back, I think I'll spend most of next week addressing that
---

## 06/20/2023

**Goal**: Fix freezing issue and work on game in general

- Freezing issues have been eliminated 
- Worked on making the game a little more interactive

**Issues**: Game is still a little barebones
---

## 06/21/2023

**Goal**: Work on making game feel a little more full, try out google cloud compute

- Not sure if I'm going to be able to make the project work on the google cloud compute engine as is, may need a linux vm setup in it
- Worked on making the game a little more interactive

**Issues**: Still hosting the python script locally for the time being
---

## 06/22/2023

**Goal**: Continue on working on the game, start work on presentation materials

- Added some more interactive elements to the game
- Strategized with Alex about our upcoming presentation 

**Issues**: Doing a live demo is going to be tough and possibly error prone, at the very least I'm going to want a video a backup.
---

## 06/23/2023

**Goal**: Make game more user friendly, work on general improvements

- Made it so the game gives you a little more instruction than assuming the player already knows the controls
- Experimented with using controller free hand tracking 

**Issues**: No note worthy issues today, might start asking other SCARP students who haven't scene the project yet to give some input
---

## 06/26/2023

**Goal**: Make the game more Etown Orientated 

- Changed the model to a blue jay instead of unity-Chan, can switch between rather easily
- Added a preliminary Computer Science Lounge room to the game.

**Issues**: Still unsure if I want to do I live demonstration or prerecord something to present this Friday.
---

## 06/27/2023

**Goal**: Upload game to google cloud VM

- Got the program to work over google cloud meaning the headset only needs internet access instead of being hooked up to a specific computer

**Issues**: Connection can be a little spotty at times, trying to figure out why that is
---

## 06/28/2023

**Goal**: Work on presentation with Alex and Fix VR connection issues

- Fixed the connection issues, appeared to be an issue caused by manually uploading files to Oculus instead of through unity
- Worked on presentation for this Friday

**Issues**: While the delay is expected between sending the question and receiving an answer it is taking upwards of around 20s when using the Cloud VM
---

## 06/28/2023

**Goal**: Work on presentation with Alex and Fix VR connection issues

- Fixed the connection issues, appeared to be an issue caused by manually uploading files to Oculus instead of through unity
- Worked on presentation for this Friday

**Issues**: While the delay is expected between sending the question and receiving an answer it is taking upwards of around 20s when using the Cloud VM
---

## 06/29/2023

**Goal**: Practice and make adjustments to presentation as needed

- Practiced the presentation with Alex
- Made some adjustments as necessary 

**Issues**: Nothing of note
---

## 07/05/2023

**Goal**: Work on game improvements

- Made it so the the player can now adjust what ports and i.p. address is accessed in game for the EtownChat Bot, this will hopefully in the future allow people to run the code on completely different machines without the need to edit game code.
- Made some adjustments as necessary 

**Issues**: Nothing of note

---

## 07/06/2023

**Goal**: Work on game improvements and paper

- Code now automatically gets your ipv4 address and tells you it instead of having to manually input it
- Started work in the introduction portion of the paper 

**Issues**: Paper writing is slow and we are unable to finish the entirety of it
---

## 07/07/2023

**Goal**: Work on registration for landmark and general paper

- Registered for presentations
- Continued working on what I could for the final paper

**Issues**: Paper writing is slow and we are unable to finish the entirety of it
---


## 07/10/2023

**Goal**: General Optimizations 

- Helped work out kinks in the Chatbot training
- Started preliminary documentation for game

**Issues**: Nothing of note
---


## 07/11/2023

**Goal**: General Optimizations 

- Helped work out kinks in the Chatbot training
- Started preliminary documentation for game, added some user friendly features

**Issues**: Nothing of note
---

## 07/12/2023

**Goal**: Testing of the VR headset outside of the normal environment 

- Tried out the VR headset in a different location than normal
- Tested out VR with Python 3.11, major improvements to performance. Cut about 11 seconds off of processing time down to 4 seconds total

**Issues**: Nothing of note
---

## 07/13/2023

**Goal**: Work on presentation for Dr. Batista 

- Worked with Alex to come up with a plan for toms presentation

**Issues**: Nothing of note
---

## 07/14/2023

**Goal**: Present for Dr. Batista 

- Presented for Dr. Batista's students

**Issues**: Nothing of note
---

## 07/17/2023

**Goal**: Stability testing on game and working presentation for landmark 

- Worked on final presentation for landmark, mostly recycling old one.
- Did some stability testing on the VR in different conditions.

**Issues**: Nothing of note
---

## 07/18/2023

**Goal**: Work on and practice presentation 

- Worked on and practiced the presentation 

**Issues**: Nothing of note
---

## 07/19/2023

**Goal**: Work on and practice presentation 

- Worked on and practiced the presentation 
- Record new video for Landmark

**Issues**: Nothing of note
---

## 07/20/2023

**Goal**: Landmark Day

- Presented our final presentation for SCARP

**Issues**: Nothing of note
---

## 07/24/2023

**Goal**: Work on our final paper

- Worked on our final paper

**Issues**: Nothing of note
---

## 07/25/2023

**Goal**: Work on our final paper and update GitHub with final code

- Worked on our final paper
- Attempted to update the GitHub

**Issues**: GitHub is having issues updating since I tried to upload a file over 100mb, even after deleting said file GitHub will no longer allow me to push anything without an error
---

## 07/26/2023

**Goal**: Work on our final paper and update GitHub with final code

- Worked on our final paper
- Started new local repo in order to fix the issue that I was having yesterday 

**Issues**: Nothing of note
---

## 07/27/2023

**Goal**: Work on our final paper

- Worked on our final paper

**Issues**: Nothing of note
---

## 07/28/2023

**Goal**: Make final revisions to paper and submit

- Made some final last minute changes to our paper
- Submitted the paper
- Made sure E164 was clear of all our stuff

**Issues**: Nothing of note
---




## References:
1. [NLPTalk](https://github.com/MattGroho/NLPTalk)
2. -[Meshroom Tutorials](https://medium.com/realities-io/getting-started-with-photogrammetry-d0a6ee40cb72)
   -[-](https://medium.com/realities-io/getting-started-with-photogrammetry-part-2-f957c9e8d61d)
   -[-](https://www.kodeco.com/9559662-using-meshroom-to-insert-real-life-objects-in-unity)
---

