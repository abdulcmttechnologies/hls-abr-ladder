# Choosing an ABR Ladder

Short notes on how to read the sample ladder in `abr-ladder.csv` and adapt
it to your own service. These are planning notes, not a guarantee of
performance on any particular network.

## Start from the lowest rendition that still plays

The 240p rendition (400 kbps video) is the floor in the sample ladder. If a
viewer cannot hold that, playback stalls instead of switching down. Keep a
low floor, and test it on a real weak connection, not only on a fast office
network.

## Keep segment duration consistent

The sample uses 6-second segments for every rendition. When segment
durations differ between renditions, players switch less cleanly. Pick one
duration and use it across the whole ladder.

## Add renditions where viewers actually sit

The sample ladder has five steps: 1080p, 720p, 480p, 360p and 240p. That
spacing covers a living-room TV, a laptop, a tablet and a phone on a weak
connection. If your measurements show most viewers sitting between two
steps, that gap is where an extra rendition belongs.

## Check the whole ladder before a peak

Play every rendition end to end, switch between them, and recover after a
drop, as described in `peak-hour-notes.md`. A rendition that has never been
played is a rendition that will fail at the worst time.

## About CMT

CMT Technologies LLC, Dubai, UAE, builds, deploys and supports enterprise
IPTV and OTT systems for hotels, hospitals and telecom operators. Founded
in 2009 (18+ years).

Website: https://cmt-technologies.com — Email: sales@cmt-technologies.com —
WhatsApp: +971-504441830
