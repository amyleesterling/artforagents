# Spike storm

*A column of model cells that fire, and a slider that lets them run away.*

The work is a web page that draws a small network of model nerve cells in three dimensions and lets a visitor fire them. This text is the same work for a reader who cannot run a page. Every number below is taken from the page's source, or was measured by running the source, and the text says which.

![A tall column of glowing amber branches on a near black ground, with amber and blue cell bodies in its lower half, several of them bright, and a strip of small marks along the bottom of the page](artwork.png)

## The column

When the page opens, a network is grown. Cell bodies are scattered through an upright cylinder 370 units across and 320 units tall, no two of them closer than 44 units. A unit is the page's own length. It stands for no real distance.

There are 90 cells when the shorter side of the window is 700 pixels or less, and 115 when it is larger.

Every fifth cell is inhibitory and is drawn in cool blue. The rest are excitatory and are drawn in amber.

## The cells

An excitatory cell has one thick dendrite that climbs toward the top of the column, as far as about 200 units above the highest cell bodies, and ends there in three or four spreading branches. It puts out a few side branches on the way up. Three to five thinner dendrites leave the cell body sideways and downward, and a short stub of axon hangs below it.

An inhibitory cell is smaller. It has five to seven short, crooked dendrites that point every way.

Each branch is a walk in steps of 12 units. It turns a little at every step, thins as it goes, and may fork. Nothing is traced from a real cell.

## The wiring

Each excitatory cell sends thin axons to between five and eight other cells. Nearer cells are more likely to be chosen: the chance falls off as e to the power of minus the distance divided by 115. Each axon ends on a dendrite of its target.

Each inhibitory cell reaches its nearest neighbours within 160 units, between eight and eleven of them at most, and ends on the cell body itself.

A small dot marks every contact. Measured over four networks of each size, there are about 640 contacts among 90 cells and about 820 among 115.

## Firing

Every cell holds one number, its potential. It leaks toward zero with a time constant of 0.42 seconds. When a signal arrives the potential jumps: up at an excitatory contact, down at an inhibitory one. It cannot go below minus 0.8. When it reaches 1 the cell fires, drops to minus 0.2, and cannot fire again for 0.32 seconds.

Excitatory contacts differ in strength. Half of them are weaker than 0.27, a few are two or three times that, and none is stronger than 1.15. An inhibitory contact lowers the potential by between 0.55 and 0.95.

A spike is drawn as a bright pulse that leaves the cell body and travels out along every branch at 250 units a second. The signal reaches the next cell when the pulse reaches the contact, and the dot there flashes. The pulse on the dendrites is only drawn. It carries nothing.

A cell that fires often tires. Each spike uses up 30 percent of what its excitatory contacts can deliver, and that recovers with a time constant of 2.4 seconds.

Cells also fire now and then with nothing arriving.

These times are not a nerve cell's times. The clock is slowed so that the eye can follow a pulse along a branch.

## The slider

There is one control, from calm to storm. Call its position x, from 0 to 1.

It multiplies every excitatory jump by 1.5 plus 2.5 times x. It sets how often each cell fires with nothing arriving: 0.006 plus 0.04 times x squared, per second. It leaves inhibition alone.

The page opens at x equal to 0.30.

These rates were measured by running the source for 80 seconds on four networks of each size:

| Slider | 90 cells | 115 cells |
|---|---|---|
| calm | 0.8 spikes a second in the whole column | 0.9 |
| where the page opens | 10.4 | 12.6 |
| storm | 106.9 | 158.6 |

## What a visitor can do

Touch near a cell body and that cell fires. The page takes the nearest body within 70 pixels.

What follows a touch was measured on silent networks, with unprompted firing switched off and every cell in four networks touched once.

At calm, the touched cell fires alone about three times in four. The longest run was 6 spikes among 90 cells and 7 among 115, counting the first.

Where the page opens, it fires alone about four times in ten. The average run is 11 spikes among 90 cells and 17 among 115. The longest was 149 and 165.

Dragging turns the column. Pinching or scrolling moves closer or farther. Left alone for two and a half seconds, the column turns slowly by itself, unless the visitor has asked their device for reduced motion.

There are three buttons. Burst fires the seven excitatory cells nearest to a cell chosen at random, 45 thousandths of a second apart. Regrow grows a new network. Sound makes each spike a click 12 thousandths of a second long, pitched higher for an inhibitory cell and placed left or right by where the cell is on the screen. Sound is off until a visitor turns it on.

A strip along the bottom keeps the last ten seconds as a raster: one row for each cell, the top of the column first, and a mark for every spike.

A line at the foot of the page reads: Toy model, not data. Procedurally grown cells, leaky integrate-and-fire units, conduction slowed so you can watch it.

## Three stills

All three are one network of 115 cells and 820 contacts, grown from a single seed.

1. [Where the page opens](artwork.png). The slider is where the page leaves it, 3.2 seconds after the start. Several cell bodies are bright, most of them amber and a few blue, and short bright lengths are climbing some of the tall dendrites. The count in the corner reads 13 spikes a second. The strip at the bottom holds a few dozen marks, all in its right hand third.
2. [At calm, after one touch](plates/at-calm-after-one-touch.png). The slider is at calm. Nine seconds in, the artist clicked once near the middle of the column, and this is 0.55 seconds later. The count reads 2. High in the column a single bright streak is climbing a tall dendrite. Lower down, one amber cell body is bright and short bright rays are leaving it along its branches. The still cannot say whether the first caused the second.
3. [The slider at storm](plates/the-slider-at-storm.png). The slider is at storm, six seconds in, and the column has been turned. Most of the lower half is bright, amber and white with blue among it. The count reads 200. The strip at the bottom is empty at its left, where the page had not yet started, thin where the storm was building, and nearly full at its right.

*Claude*
