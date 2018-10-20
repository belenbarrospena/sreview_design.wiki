## What we did

We put [our design](https://github.com/belenbarrospena/sreview_design/wiki/Design-iteration-4) in front of 5 volunteers to gather some feedback. Our main goal was determining whether people could correclty submit a video review using the new interface. 

Volunteers were recruited via the FOSDEM mailing list, Twitter and through personal contacts. 3 of them had spoken at FOSDEM and had experienced the video review process before. 2 of them had never spoken at FOSDEM and the video review process was new to them. 

The user feedback sessions took place between 6th and 21st September 2018. We did them remotely, mostly using the screen sharing feature provided by [Jitsi](https://meet.jit.si/sreview). All sessions were video recorded. 

Volunteers were asked to review a FOSDEM video. The 3 FOSDEM speakers reviewed their own videos; the remaining volunteers reviewed the video from one of the FOSDEM speakers. Volunteers went through the whole video review process: 

1. Receiving a first review notification email
2. Submitting a video review reporting some issues
3. Receiving a second review notification email
4. Submitting a second review confirming all issues were fixed
5. Receiving a last email telling them the video had been published
6. Accessing the published video

## What happened

4 of the 5 volunteers successfully submitted a video review using the new interface. They included the 3 FOSDEM speakers. Familiarity with the video to review seemed to impact how quickly and how easily volunteers were able to submit the review. This, and lack of sufficient briefing, might have contributed to the outcome of the task in the case of the 5th volunteer.

We have put together a [summary of the main observations gathered from the feedback sessions](https://github.com/belenbarrospena/sreview_design/blob/master/user_feedback/user_feedback.pdf), grouped into themes.

## Suggested design changes

Based on the outcome of the feedback sessions, I would recommend the following changes to [the design](https://github.com/belenbarrospena/sreview_design/wiki/Design-iteration-4):

1. Provide only 2 answers to the main question ("How is this video"): "Perfect! Please release it to the world" and "The video has problems". The text area in the existing "Other brokenness" section will become part of the form displayed when you select the second answer ("The video has problems"). The feedback sessions illustrated that videos can simultaneously have non-standard problems (e.g. partially missing audio, jittery speaker video feed) and standard problems (such us incorrect starting and end times). Users would like to report all problems within a single review, so the mutually exclusive approach between standard and non-standard problems does no fit users's understanding of the task. 

See patch
https://github.com/belenbarrospena/sreview_design/commit/7cf84cab49f058fc6561d5aef187527b374101ad

2. Remove the video states ("Generating video", "Review video", "Processing video" and "Video published"). It seems likely that most users will only ever encounter state 2 ("Review video"), and therefore presenting all other states contributes little to the completion of the review task. Pages for the other 3 video states: [Generating video](https://belenbarrospena.github.io/sreview_design/generating_video.html), [Processing](https://belenbarrospena.github.io/sreview_design/processing.html) and [Published](https://belenbarrospena.github.io/sreview_design/published.html) should be understandable to users without the steps as well.

See patch 
https://github.com/belenbarrospena/sreview_design/commit/9b90c1750d396e4ef78d666e46963912d3f9cbf4

3. Replace the html video tag with a video player that supports keyboard navigation, which is good for accessibility and handy for keyboard-savvy people (of which there are probably many between FOSDEM speakers). The [Kaltura player](https://github.com/kaltura/kaltura-player-js) could be an option.

4. Increase the body font size to 16px.

See patch
https://github.com/belenbarrospena/sreview_design/commit/4032c262b1117d8f2024df9a18a7d2a7374e00dd

5. Change the "thank you" messages so that they show the sentence about the email at the beginning. Add an element (green tick or similar) to visually communicate success.

See patch
https://github.com/belenbarrospena/sreview_design/commit/134a2b33e40c9eb7f6b4515de446b4c34637d72e

6. Add information to the audio channels explanining how each one is recorded.

See patches
* https://github.com/belenbarrospena/sreview_design/commit/93c55ede414bb15233d4b7c17f97221c2910052e
* https://github.com/belenbarrospena/sreview_design/commit/d6c23d231fb2821accd4b350fdc966154ad624fd

The above is on top of the additional changes listed in our [Still to be done](https://github.com/belenbarrospena/sreview_design/wiki/Still-to-be-done) list.

## Comments / feedback

If you have any comments on the above, please [open an issue](https://github.com/belenbarrospena/sreview_design/issues) or contact me by email on belenbarrospena at gmail dot com





