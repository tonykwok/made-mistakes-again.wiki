_EDIT in mid 2019: apparently I’m pretty high up there in the Google rankings for “bt 601 vs 709″, so, hi everyone! This whole thing is… still weird and arcane but hopefully this post (which really is more of a rant than anything else) does a decent job of explaining the basics of the issue. I might make a more proper article one day._
-

We’re in 2016 yet our computers insist on shipping with atrocious default video decoding settings. The first cardinal sin, which is immediately noticeable, is having a 16-235 range instead of 0-255. Blacks become grey, and pure white is slightly dim. VLC has had this problem for a while — it’s fixed now, but I would still recommend using [MPC-HC](https://mpc-hc.org/) instead. nVidia’s drivers also happen to be set to 16-235 by default. It’s thankfully easy to fix.
image

However, there is another issue which is the bane of my existence and which very few people have paid attention to because it’s hard to notice.

[BT.601](https://en.wikipedia.org/wiki/Rec._601) is a standard from 1982 which, among other things, defines how RGB color primaries get turned into the YCbCr channels used by modern codecs. [BT.709](https://en.wikipedia.org/wiki/Rec._709) is a standard from 1990 which does the same thing, but the transfer coefficients are slightly different. And unlike its older counterpart, it was not thought of with standard definition in mind, but HD television.

Here’s the problem: a lot of consumer-grade software is either not aware of the difference between the two, or encodes and/or decodes with the wrong one. There are also assumptions being made; video tends to be decoded as 709 if it’s above 720 pixels in height, and 601 if below, regardless of the coefficients it was actually originally encoded with.

I’ve always just kinda dealt with it even if it annoyed me, but today it got reaaaaal bad. I usually encode videos using Adobe Media Encoder, which does a proper job (AFAIK) at using the proper transfer coefficients and whatnot. But unfortunately, a recent update broke some part of it and I had to fallback on a freeware x264 GUI. Check THIS out:

![bt601_vs_bt709_1](https://user-images.githubusercontent.com/1168857/197662561-305937c8-7f8f-43db-a498-ea8ec2400db2.jpg)

Look at the red pieces of armor. They are all nice and saturated, a good deep red. That’s the original RGB footage, in a nice losslessly compressed AVI.

On the original H264 encode, you’ll see the red is a bit more dim. A bit more orange. This is the telltale sign of 601 vs. 709 gone wild — reds becoming orange. The encoder used the 601 (SD) coefficients, but then the decoder uses the 709 (HD) ones because it auto-detects a video above 720 pixels in resolution.

Well, it’s still acceptable. It kind of sucks if you really really REALLY care about color, but there’s definitely worse than this (like the 16-235 range thing).

But then, a second re-encode (by Valve, for live broadcast) of my video DOES IT AGAIN. In fact, it may be doing it twice!

What was originally a nice shade of red becomes disgustingly brown.

I hate this.

A good summary of the many forms this mess can take:

![bt601_vs_bt709_2](https://user-images.githubusercontent.com/1168857/197662632-bc1713f1-e808-434e-8569-e969c82fe8c6.jpg)

And guess what: there’s gonna be [BT.2020 for UHD content](https://en.wikipedia.org/wiki/Rec._2020).

Anyway, generally speaking:

* **Red too orange, green too dark? 601 is being decoded as 709.**
    
* **Red too dark, green too yellowish? 709 is being decoded as 601.**

What can you do about this?

Figure a way for your video pipeline to properly handle both.

Adobe Media Encoder may not be as bitrate-efficient as your run-of-the-mill x264+GUI combo, but it does all the righti things and writes all the right metadata to make a fully compliant file. And I would argue in this day and age, when you’re encoding to send a file to YouTube, it doesn’t really matter if you’re picking a less bitrate-efficient encoder because if you care about quality to begin with, you’ll be sending a file as high bitrate as possible (probably reaching above 0.4 bits per pixel).

In fact, I just double-checked as I was writing this post: Adobe Media Encoder is the only software I know of which actually encodes video with its proper YCbCR transfer coefficients. GOOD GRIEF.

EDIT, 2019: However, it does not dither. So I use MeGUI with a couple of AviSynth plugins now. I’ll make a better writeup one day.

AND FOR THE LOVE OF GOD, PLEASE WATCH YOUR LEVELS.

Thanks.

***

Retrieved from https://blog.maxofs2d.net/post/148346073513/bt601-vs-bt709