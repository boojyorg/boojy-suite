# Boojy

*Your creative space.*

I'm Tyr. I love making music, and I like building software. I've often found the tools I
wanted to use expensive or restrictive. I started Boojy so I could build apps I'd enjoy
using and share them with anyone who wanted them.

I want someone to be able to download Boojy Audio to make their first song because it's
free, then choose it years later to record an album because it's their favourite DAW.

## What matters to me

**Free to create.** Every Boojy app and every creative feature is free forever, including
for commercial use. No trials, subscriptions to unlock features or paid editions. You can
work offline without an account.

**Easy to start, room to grow.** Recording a first take should take very little explanation.
When you want to edit a single note, automate an effect or route several tracks through a
bus, the controls should be there. Making that depth approachable is part of the design work.

**Your work belongs to you.** You choose where your files live. I favour ordinary files,
open and documented formats, and ways to take your work into other apps. No ads, no selling
your data and no telemetry by default.

**Boojy works without Boojy.** If I stopped developing an app and every server went offline,
you should still be able to use it and open your work. That's why open source matters to me.
I publish the apps under GPLv3 so others can study, change and maintain them.

The question I want to keep asking is could you come back to this in 25 years? For a
note, you should be able to read the file in a text editor. For a song, I'd want you to
find the recordings and samples, understand the project and hear what you made even if a
plugin has disappeared. That last one is a design goal I want to work towards.

## Human creativity

One of the joys of making music is trying a few chords, playing something by accident
and ending up with a song you couldn't have imagined at the start. I want more people
to experience that for themselves.

I use AI tools, including language models, to help me design interfaces, think through
how the software should work and write code. I draw a distinction between getting help
building the instrument and asking it to write the music.

- I won't build generative features that write, draw or compose for you, or support
  integrations designed to have an AI agent do that work. I'll judge assistive tools
  such as noise reduction on how much control they give the person creating.
- I want the music, artwork, illustrations and demonstrations I use to present Boojy to
  be made by people. That goes for the website and promotional material too.
- I especially care about how Boojy Audio is presented. I ask people to avoid using it
  to promote AI-generated music. I won't feature those workflows on Boojy's own channels
  or endorse third-party tools that offer them.
- With Boojy Notes, the Markdown files are yours. What other tools you use with them is
  up to you.

These are my choices as the developer and a request to people sharing their work. They
place no extra conditions on the GPL. I'll keep guidance on using the Boojy name and
logo separate from the software licence (see the [brand notes](docs/BRAND.md)). Third-party projects should be clear about who
made them and avoid implying my endorsement.

## What I'm building

### Boojy Audio

Boojy Audio is my biggest long-term ambition. I want to build a digital audio workstation
that can compete with Ableton Live and Logic Pro on the quality of the experience, from
recording an idea to finishing a release.

That means reliable recording and playback, precise audio and MIDI editing, arranging,
automation, mixing and export, good instruments and effects, and strong third-party plugin
support. A big part of the appeal for me is how it feels to use those things together.
When I have an idea, how quickly can I hear it? Can I trust the project to sound the same
when I open it tomorrow?

I'm aiming for macOS, Windows, Linux and iPad, starting on desktop. I'd also like to
explore phones and the web where they make sense for making music.

### Boojy Notes

Boojy Notes is my everyday writing app. I want to be able to open it,
write without fuss, find something I wrote months ago and pick up where I left off on
another device. Underneath the editor it's a folder of Markdown files I can keep,
read and edit elsewhere.

I'm aiming for macOS, Windows, Linux, Android, iOS and the web. A useful test is whether
my mum can rely on her notes on her laptop and phone without needing my help.

### Experiments

Boojy Design is where I can experiment with drawing and image editing when I feel like
it. There's no release commitment. I've put Boojy Video aside indefinitely.

## How I decide what to work on

I build software I want to use myself. My preferences show up in how it looks, what it
does and what I leave out. I welcome feedback, especially when someone shows me where
they got stuck. I make the final calls.

While the apps are young, I like being able to spend a month on music, switch to writing
or follow an idea for a weekend. There's no fixed release order. I take extra care with
bugs that put people's work at risk, whichever app has my attention.

The most useful test for Audio is to make a whole track with it. Each time I reach for
another DAW, I want to understand why. For Notes, it's writing every day, going offline
and moving between devices with real notes I care about.

## Ideas I'd like to try

### Sync and Boojy Cloud

I'd prefer an easy, free way to sync using storage people already have. Dropbox is the
first route for Boojy Notes. I'll consider experimenting with Boojy Cloud if there's a
problem I can't solve well with existing services.

If I run a sync service, I'd want end-to-end encryption from the start. You choose what
syncs, you keep local copies and you can still use your own storage. If the service goes
away, syncing stops and your files stay with you.

### From a private mix to a public release

The first question is simple. Can I export a mix and listen to it on my phone straight
away? At the moment I move between Ableton, VLC, cloud storage or WhatsApp, then tag the
finished file separately.

**Mixes** could start with a private listening copy from Boojy Audio or an export folder
from any DAW. I'd keep the master locally, compare versions at the same point and loudness
in a phone browser, and bring timestamped notes back to the project. That would be useful
even if I never shared a track with anyone.

Later I could invite a collaborator or send a revocable link to one version or the latest
mix I'd explicitly shared. New drafts would stay private. A vocalist could record into a
portable project, or I could send aligned stems to someone using another DAW.

**Boojy Music** could give independent musicians a simple public page for finished
releases. Enter artwork, credits and track details once, then share one link where people
can listen, download, buy or gift a release. I'd favour personal playlists, clickable
credits and a chronological feed of artists you follow over popularity counts.

Artists would keep their rights and decide what to share, from a DRM-free download to
sheet music, MIDI, stems or an editable project with clear remix permissions. I'd like to
explore direct payments with no Boojy commission if sustainable. Hosting costs, payment
fees and the responsibilities of running a public service are open questions.

These are ideas to explore. I can get a lot of value out of listening to a mix on my
phone without ever running a music platform.

## Where I'd love this to go

I want world-class creative software to be freely available to anyone, anywhere. My ideal
long-term home for Boojy would be an independent nonprofit foundation, inspired by Blender.
I'd love it if voluntary support could eventually pay for development, perhaps even a
salary for me or other contributors.

For now, Boojy is a personal project. I'm happy to build it alongside a software
engineering career. If optional hosted services ever cost money, paying for them would
cover the service. Making things with the apps will always be free.

If someone who couldn't afford the tools they wanted gets to make a record they're proud
of with something I built, that would mean a lot to me.

— Tyr
