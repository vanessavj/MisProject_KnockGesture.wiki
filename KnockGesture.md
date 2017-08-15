Jannis

# KnockGesture

## Motivation

As described in our criticism section of our *Thumprint* summary, we did not want to use knock patterns as a security related part of our system. Also, we wanted the user to only need one hand and not tap on the touchscreen, especially not with sharp objects. Thus, we decided to build a system, that uses knock patterns as gestures for, e.g. a musicplayer. As a proof of concept, we implemented a small app *KnockGesture*, that already has three gestures stored and enables the user to store own gestures. When the user presses the "Execute Gesture" Button, he can enter a pattern, which *KnockGesture* will then map to one of the stored gestures.

Due to the fact that the user is asked to tap on the back of his phone instead of the screen, the taps might not make any (noticeable) noise because many users have a leather case (or something similar) on their phone. Hence, we can not use any data recorded by the microphone but only from the accelerometer. 

## Implementation

For development, a Samsung Galaxy S6 was used. Certain numbers like the size of the subarrays in this paragraph might vary on different devices.

We decided to use the data of the phones accelerometer in order to detect knocks. Our first approach was to split the recorded data into 11 subarrays of size 32 and run a FFT on each of the resulting subarrays. The number of entries in each subarray had to be a power of 2 and 32 was the lower bound of resulting data we could use. If we increased the number of elements in a subarray to 64 or 128, we would have less resulting subarrays, which would lead to fewer possible knock patterns as described below.

When each of the subarrays, filled with the recorded magnitudes of the sensors, had been fourrier transformed, we checked if a certain threshold was exceeded and if so, marked the according subarray as knock. In theory this would lead to 2048 different possible knock patterns. If we used a subarraysize of 64, we would only have 6 subarrays, resulting in theoretically 64 different patterns. 

Afterwards, we compare the resulting pattern to every stored pattern and the one with the best similarity score would be chosen as corresponding pattern. If the entered pattern was too dissimilar to any of the stored patterns, the user would be informed appropriately. In the following we will shortly describe the final similarity function used by *KnockGesture*:

### Similarity Function
 
The similarity function used by Knockgesture has three major components. One is the weighted hammingweight of the XOR of the input and the compared pattern. The second is a parameter, that punishes knocks with pauses in between them. With this parameter we can solve the later on described problem of doubleknocks to a satisfying degree. The third parameter is the hammingweight of the pattern, which punishes patterns that have a lot of knocks, which would otherwise be benefited by the second component, because they tend to have consecutive knocks without pauses in between them. The lower the score a combination of pattern and input receive from this function, the more similar the are.

A simplified version of this function canbe found below, wher sig(x) is the punishing function described for the second parameter.

```
k = 2 * hammingweight(xor)
p = abs(sig(pattern) - sig(input))
h = 0.75 * hammingweight of pattern
return k * p + h
```


During the implementation, we could observe, that our knock detection worked better if we did not use a FFT on the data, but searched for peaks in each subarray of the raw magnitude data.

The overall pipeline of *KnockGesture* could hence be summarized as followed:

![pipeline](https://github.com/vanessavj/MisProject_KnockGesture/blob/master/pipeline.png)

Credits:

+ http://www.flaticon.com/authors/yannick
+ http://www.freepik.com

[Here](https://drive.google.com/file/d/0ByXCw_InIoMNa2JwOWk2REgwTWs/view) you can watch a short demo of the running app.

## Encountered Problems

One of the main problem that we also tried to solve in the above similarity function are what we call "double knocks". These appear when a user inserts two consecutive knocks in a short period of time. Each subarray is filled with the accelerometers' data from approximately one third of a second. When a user enters two knocks in a third of a second, they might fall into the same or two neighboring subarrays. If the user enters the pattern just slightly slower, they might even fall into two subarrays that are not neighboring. This can lead to a different amount of knocks detected, which is why we should not punish patterns with a different amount of knocks than the input too severely. Especially not when the input or the pattern has knocks in two (or more) consecutive subarrays. Another problem with the timing of the users taps is, that the user might not start the pattern on the exact same time every time he enters it. This problem was solved by recording the data only from the first knock onwards. Sadly, this solution has the disadvantage, that the number of differentiable patterns is reduced even more, than it already is due to double knocks.

Another problem of KnockGesture is its high energy consumption. Since the accelerometer always has to run, it drains the battery quite fast. One possible solution might be to only listen for knock gestures under certain condition, like when the user has pulled down the drop-down menu that most android smartphones have.

To support different devices, *KnockGesture* had to deal with different accelerometers, who have different update rates. Thus, different acceletometers recorded a different amount of samples during 3 seconds, when using DELAY_FASTEST. To solve this problem, we decided to lock the app the first three seconds after it was startet, to meassure how many samples the device will provide. A safety margin is added to that number, since the number of samples recorded by the same accelerometer might vary a little bit.

Also worth mentioning is, that the user has to get used to this kind of gesture control. On one hand, the patterns can be better recognized, if the user taps on a certain region of the smartphones' back and on the other hand, the user should not tap too hard because he might knock the smartphone out of his hand.

## Future Work

In the future, one could conduct a study which gestures are the easiest to learn and still distinguishable and integrate a knock pattern based gesture control into android. Also, certain aspects of our algorithm could be optimized and solutions for problems like double knocks or a delay in the users input could be searched for.
