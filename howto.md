---
title: How-to videos
permalink: /howto
---

{% assign v = site.data.howto.videos %}
{% assign any = false %}
{% for pair in v %}{% if pair[1] != "" %}{% assign any = true %}{% endif %}{% endfor %}

# Fonn — How-to videos

Short videos on the things you do most in Fonn. They are on YouTube, and Fonn
opens the same videos from **Settings > Help > How-to videos** on iPhone and
iPad, and from the **Help** menu on the Mac.

{% if any %}
{% if v.playing != "" %}- [Playing a tune: learning and looping]({{ v.playing }})
{% endif %}{% if v.applemusic != "" %}- [Apple Music under the sheet music]({{ v.applemusic }})
{% endif %}{% if v.sets != "" %}- [Building sets]({{ v.sets }})
{% endif %}{% if v.collections != "" %}- [Collections]({{ v.collections }})
{% endif %}{% if v.ratings != "" %}- [Star ratings, the hitlist and favourites]({{ v.ratings }})
{% endif %}{% if v.filters != "" %}- [Filtering the library and Open here]({{ v.filters }})
{% endif %}{% if v.marking != "" %}- [Marking the music]({{ v.marking }})
{% endif %}{% if v.metronome != "" %}- [The metronome]({{ v.metronome }})
{% endif %}{% if v.sound != "" %}- [Accompaniment, instruments and drones]({{ v.sound }})
{% endif %}
{% else %}
The first videos are on the way.
{% endif %}

{% if site.data.howto.channel != "" %}[All the videos on YouTube]({{ site.data.howto.channel }})
{% endif %}

[Back to Support](support.md)
