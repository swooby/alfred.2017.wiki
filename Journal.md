
***
2016/01/10: It seems like most of my ideas [good or bad] cluster around January. I wrote Vibe (http://www.swooby.com/night55/www/vibe2/, precursor to Sonique http://www.swooby.com/night55/www/sonique/) December 1996 to January 1997. I think most of my dozen+ camped domain names [that represent what I thought were good ideas] were registered in the winter. My Google Glass project at my ex-employer [Motorola Solutions] started in January 2014 (and obviously really impressed them, since they fired me [or rather, attempted to and failed miserably, so I quit] in August 2014). For 2016 I am resurrecting my 2014/09 attempt to build a "Personal Assistant". The idea may be similar to Mark Zuckerberg's 2016 "Personal Challenge" (https://www.facebook.com/zuck/posts/10102577175875681):
> "My personal challenge for 2016 is to build a simple AI to run my home and help me with my work. You can think of it kind of like Jarvis in Iron Man.".

I have no idea what idea MZ is really envisioning, but the idea that has been brewing in my mind for many years (even before 2014) has been a purely Android based one. You can think of it kind of like a programmable and actually useful version of Google Now [or "OK Glass"].

One missing ingredient is how to actually interact with the thing. First of all, Google Now has no public API [that I know of]. Secondly, Google Now is useless when the screen is locked/off. So, how to get it to work? I've been on the lookout for a long time, even longer than Android has been public, for a magic "button". I imagine lots of people have. Something similar to the Star Trek Communicator Badge.  
![](http://www.thinkgeek.com/images/products/zoom/f3ba_star_trek_tng_communicator_badge.jpg)

A built in microphone would be ideal, but a supplementing secondary headset would be acceptable.

At Twisted Pair (bought and ruined by Motorola Solutions in 2014) we had several of BluComm's early versions of their BluPTT button laying around:  
![](http://www.blucomm.com/BluPTT-flyer.jpg)
Notice that it says it works with iOS only; Since it is a BLE4.0 device, that tells me that it is also an iBeacon, and that also tells me they don't have the smarts to get an iBeacon to work on an Android. It really doesn't matter, since an iBeacon is irrelevant to a properly designed Android app; it's just a BLE device with a specifically formatted "Manufacturer Specific Data".

I now work at Pebblebee, writing their Android app. Yes, the app has its problems (I'd be glad to discuss at another time, but it isn't relative to this post), but their devices are actually pretty decent. Their newer device, The Pebblebee Stone (https://pebblebee.com/stone/), is an iBeacon.  
![](https://pebblebee.com/stone/assets/images/StoneButton.png)
Pebblebee's devices use the MSD to indicate button clicks (and for the Stone: Long-Click, Temperature, and Motion).

This is enough for an Android app running as a "Foreground Service" to react and open the microphone (either the phone's or a headset) and start recording. Stream that recording through PocketSphinx (https://github.com/cmusphinx/pocketsphinx-android) [which I have worked with and managed to get working OK] and you have some primitive Speech To Text. Add in to the app the ability to edit the speech detection dictionary, and you have much better STT. Use that text to trigger some machine learning to interpret a command and give feedback.

That is the basics of what Alfred is.

Why "Alfred"? It turns out there is a technical problem with that name (more on that in another post), but the reason for the name is because people at work have been calling me Batman for years (I guess it is a compliment based on me jumping in to the code and saving the day?), and we all know who Batman's assistant is...other than poor Robin. I plan to design the app so that the user can give the assistant any name they want, and set either Male or Female voice (depending on what the Android OS supports).