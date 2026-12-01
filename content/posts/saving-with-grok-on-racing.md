---
title: 'Saving with Grok on Racing'
date: '2026-12-01T14:17:53+01:00'
tags: [developing with grok, racing]
categories: []
---

One of my passions since childhood has been racing. I always wanted to be a racing driver when I grew up.

Unfortunately, racing is expensive and the closest I can get to it is simracing. I've always preferred playing
racing games since the nineties and I've been focusing on the racing sims since 2010, starting with a spring-loaded
steering wheel and two close-to-no-travel pedals and a laptop monitor. Today I'm lucky enough to enjoy the spoils
of a direct drive wheel, a loadcell brake pedal, a dedicated aluminium rig, VR and all that jazz.

Yet during all of this time the cost of other things keeps rising in the sim racing world. From the basic iRacing
subscription to paid setups and overlays. I don't believe the setup makes a ton of difference unless you are
hunting for the last couple of tenths per lap. Usually consistency and the way you handle the car have a much
larger impact on your overall race pace.

## Overlays not for me but for thee

I wouldn't need overlays for myself. I found that I enjoy the racing most when I don't have any artificial
display in my virtual reality and I can fully immerse myself in the virtual representation of the car and its systems.
I even went so far that I don't use the virtual mirror nor the left/right spotter or radar and I rely solely on the
real mirrors and sound cues.

Yet I used to pay for overlays. I'm streaming my races, not necessarily for live viewers but as an archive for myself.
Although I had one live comment, once. :D It's nice to study the behavior based on the recording that
gives me more than just a replay file as unlike monitor users I can freely look around and that makes a difference
to know if I could have seen something I didn't or not.

**The overlays I used to pay for**

{{< yt gfixmkHtKbA "The overlays I used to pay for" >}}

There are several apps that offer overlays but to get all the info I wanted for my stream/recording with at least
some formatting I had only a paid option available until...

## I realized I have Grok and I can let it build the overlays

So I tasked Grok to create overlays for me. I started with the baseline design language (colors, fonts, ...),
modules that I would like to have. Then I asked it to study how they've been implemented in TV broadcasts, other
overlay apps and also to try to create a new spin on how to represent certain data.

In the end through multiple iterations we diverted away from any of those designs and created new ones.
The most difficult part was to get the behavior right as there's a ton of variables, time differences etc.

The first iteration looked closer to classic overlays that I used to pay for but then I got an idea on how to
improve the layout. There was a way to cover less of the important parts of the view. The view I'm getting from iRacing
is in a 2:1 ratio and I used to cut off a piece of the side to fill the 16:9 ratio of the video. No overlays
before allowed me to style them in a way to utilize the letter box bars if I were to show the full width of the capture.

**First iteration of custom overlays**

{{< yt zo0mU1KhhyE "First iteration of custom overlays" >}}

But having custom overlays allowed me to do exactly that. Compute and style the overlays in a way that I can use
the full width of the capture, reduce the amount taken by the overlays and hide the letterboxing at once.
The top part now provides session info, while the bottom part provides all the necessary car info.

**Current version at the time of writing**

{{< yt qTa1GvlE64E "Current version at the time of writing" >}}

## Setups builder

I've heard some people now create skills to help build the setups for the cars. It's one direction I'd like
to explore as I don't always get access to a good setup so I tend to reuse the same setup for multiple similar
tracks. This works fine but there's always an outlier or two during the season where for one reason or another
the regular setup just doesn't work right.

## Race engineer

My last idea I'd like to explore is a full race engineer driven by an agent. Currently, I've been running CrewChief
for some time. I have also tried DRE (Digital race engineer) but it's full of features I'm not interested in
and the one race I tried it with was Daytona 500 which got ruined by it because it wouldn't refuel to a full tank for some weird reason.

What I need from such a tool:
- pit service control - to set the needed amount of fuel and check/uncheck tyres
- race overview - when people I race pit / have an issue / push so I could adjust my pace
- voice control - I never managed to get it working with CrewChief with any settings

Most of these are covered by CrewChief yet I couldn't get the voice control working. If I had, it would need specific commands not free speech.
Sometimes people I race can have a poor start but then pit early and attempt an undercut. CrewChief can't recognize that and cannot
tell me to pit to prevent an undercut attempt.

I wonder if I can make that happen.
