1. HTTP Live Streaming (HLS)
   The HLS streaming protocol was developed by Apple and is most suitable for those who wish to stream to mobile devices with less buffering time or with an HTML5 video player. Highly compatible, HTTP Live Streaming is considered a universal protocol and uses HTTP to transmit media streams over the Internet.
HTTP Live Streaming (HLS) is a protocol that leverages HTTP to deliver media files in small chunks to reduce buffering and lower latency. HLS responds to changes in transfer speeds and adjusts the quality of the streamed media accordingly, enabling the stream to continue at a lower video quality even if transfer speeds drop. It can increase the quality once transfer speeds have recovered.
Apple developed HLS streaming as a replacement for its QuickTime streaming server. Before the HLS protocol, streaming media over the internet entailed user diagram protocols (UDP) and proprietary services like QuickTime or Adobe Flash. But QuickTime and UDPs are easily susceptible to firewalls and have limited error-checking capabilities. And Flash required a plugin to be installed and contained design flaws that compromised its security. HLS circumvented these issues because its straightforward design works natively over HTTP.

How Does HTTP Live Streaming (HLS) Work?
HLS breaks media files into smaller chunks so that a client device can easily stream them. The client can then continuously play these chunks and append new ones to deliver a high-quality, uninterrupted stream. HLS streaming requires a server, distribution technology, and a receiving device to operate. The HLS protocol leverages a variable bitrate to increase or decrease the bitrate of a stream (if encoded in such a way) to accommodate the best fit for available screen resolution and network conditions.

Technical Overview of An HTTP Live Stream
The HLS protocol divides MP4 video content into 6-10 second chunks with the .ts file extension (MPEG2 Transport Stream). Then, an HTTP server stores those streams and delivers these short clips to viewers on their devices. The HLS stream will play video encoded with the H.264 or HEVC/H.265 codecs. The HTTP server also creates an M3U8 playlist file to index the video chunks, so the file will still exist even when broadcasting live with a single quality option.

Streaming to Mobile Devices
HLS mobile streaming supports all portable devices, including phones, tablets, and other streaming media players. When it comes to streaming to mobile devices and tablets, HLS streaming is a top choice. Given that mobile devices now make up the majority of internet and streaming traffic, any video streaming solution you use must be compatible with mobile devices.

When Not To Use HTTP Live Streaming
HLS streaming has one disadvantage –its latency is relatively higher than other video streaming protocols. If you are looking to host a live broadcast or watch a live stream, HLS might not be the right protocol for you. HLS viewers can experience delays of up to 30 seconds or more in some cases. The majority of live streams can handle that kind of delay without causing any sort of user dissatisfaction. Still, it can be an issue when streaming something like a live sporting event or major news update.


Great follow-up 👍 Let’s break it down step by step:

---

## 🔹 Why H.264 (AVC) and H.265 (HEVC)?

When we talk about **encoding formats/codecs**, we mean the way raw video is **compressed** into smaller files without losing too much quality.

* **Raw video** is *huge* (uncompressed video from a camera can be gigabytes for just a few minutes).
* **Codecs like H.264/H.265** shrink the video size while keeping it watchable and streamable over the internet.

### ✅ H.264 (AVC – Advanced Video Coding)

* **Most widely supported**: Works on nearly all browsers, devices, and players.
* **Good balance** between compression efficiency and compatibility.
* Used in most **YouTube, Netflix, and video conferencing** apps.

### ✅ H.265 (HEVC – High-Efficiency Video Coding)

* **Next-generation codec**, \~40–50% smaller file size than H.264 for the same quality.
* Great for **4K / UHD streaming**, reduces bandwidth costs.
* Not yet universally supported (e.g., some browsers don’t support HEVC without hardware acceleration/licensing).

👉 In short:

* H.264 = safe choice, universal.
* H.265 = better compression, future-facing, but limited support.

That’s why most HLS setups provide H.264 streams by default, with H.265 as an option.

---

## 🔹 What is a Playlist in HLS?

In HLS, the **playlist** is a `.m3u8` file (a type of **M3U playlist**, extended for HLS).

Think of it as the **table of contents** for your video stream:

* It tells the player **which `.ts` (Transport Stream) chunks to download and play, in what order**.
* It can also reference **multiple quality levels** for adaptive streaming.

### Example `.m3u8` playlist (simple case)

```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:10
#EXT-X-MEDIA-SEQUENCE:0
#EXTINF:10,
stream0.ts
#EXTINF:10,
stream1.ts
#EXTINF:10,
stream2.ts
```

* `#EXTM3U` → declares it's an extended M3U playlist.
* `#EXTINF:10,` → duration (10s chunk).
* `stream0.ts` → actual video file (MPEG-TS format).

The player reads this file, downloads each `.ts` in sequence, and plays them smoothly as a continuous video.

---

## 🔹 Live Streaming Twist

For **live streams**:

* The `.m3u8` file keeps **updating** with new `.ts` chunks as they are generated.
* Old chunks may be dropped (like a sliding window).
* The player keeps polling the `.m3u8` to find new chunks and play them → this is how "live" video works in HLS.

---

✅ So to summarize:

* We encode in **H.264 or H.265** because they’re efficient, widely supported codecs for internet delivery.
* The **playlist (`.m3u8`)** is a text file that **indexes and orders video chunks** so the player knows what to play, and it updates in real time for live broadcasts.

---

Would you like me to also show you what a **multi-quality (adaptive bitrate) playlist** looks like, where a single `.m3u8` can reference multiple resolutions (240p, 480p, 720p, 1080p)? That’s what Netflix/YouTube use.
