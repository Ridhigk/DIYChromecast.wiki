Stream YouTube Videos Without The Ads

Introduction

This article is a guide to building your own Chromecast-like device using off-the-shelf hardware, open source software and some code to tie it all together. The finished product will play YouTube videos of your choice without those pesky advertisements that YouTube often throws your way.

<p>
The Hardware
Raspberry Pi → $35 computer with an output to an HDMI (similar to Chromecast) : Also allows playback of full HD quality videos through its built-in video decompression chip
</p>

The Software
Youtube_dl → Python open source library : This can identify the source URL of the YouTube videos that you want to watch
YouTube videos normally have a URL that looks something like this; https://www.youtube.com/watch?v=w6JFRi0Qm_s
However, this isn’t actually where the video is stored. Youtube_dl takes this URL and uses it to identify the true storage location of the video
OMXPlayer → Video player that comes with the Raspberry Pi : It can be invoked through the command line
Internet URLs that have video can be provided, and it streams and plays them
NodeJS → Web application framework that allows web development using the Javascript language
SocketIO is a library under NodeJS that allows the real time sending of between applications
The Architecture & How It Works

![Architecture](https://code-backup-bala.s3.amazonaws.com/DIYChromeCast.png)

