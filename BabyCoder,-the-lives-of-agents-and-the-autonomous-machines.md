# From control to autonomy

Notes on BabyCoder, agent Lisa, and what I learned building both.

## The machine that goes ping

In Monty Python's *The Meaning of Life*, there is a hospital room with a
machine in it that goes ping. It is the most expensive machine in the
hospital. The administrator comes by to admire it. It contributes nothing
whatsoever to the birth taking place in the same room.

That is roughly where we are with AI today. We ask a question, something impressive
happens, we take the answer and leave. Nothing persisted. Nothing was wanted.
The machine did not have a day before our question or a day after it. The
interaction is real and useful, and it is also entirely one-directional: we
supply all of the intent and the machine supplies all of the fluency... a ping.

I think this period will turn out to be a short one, and that we will later
find it strange, the way a 1995 web page looks strange. What comes next is
not much discussed: machines that are not waiting for us. Autonomous in the
plain sense, self-controlling, holding their own goals between our visits.

I did not start out trying to argue this. I arrived at it by building two
things and noticing that the first one could not get there from where it
stood.

## Act one: BabyCoder, or how to stop an LLM derailing

It started with something small. I wanted an LLM to use tools, to search
online. That worked, and it immediately raised a better question: how do I
put a Python layer around a model so that *I* control the loop rather than
the model controlling the conversation?

Experimenting at home, the problem narrowed to code generation. An LLM
writing code freely will drift. It rewrites things it was not asked to touch,
it loses track of what it already changed, it regenerates a whole file to fix
one line. The output is plausible at every step and wrong by the end.

So the Python layer stopped being a loop and became a set of constraints. The
model does not emit a file. It emits an operation: update this function,
rename this variable. Those operations are applied through Python's AST
tooling, so an edit is a change to the parsed tree rather than a patch
against text. An edit that does not make sense as a tree operation cannot be
expressed at all. The agent can also ask how a command works, so the toolset
is discoverable rather than something I have to specify in full up front.

It worked, and I was slightly amazed that it worked.

## The hinge

Then the obvious thing became visible. Everything good about BabyCoder comes
from the leash. The static Python layer nudges the text output, catches the
derailment, bounds what can go wrong. That is a control system with a
language model inside it, and it is a useful shape. It is also the opposite
of what I had said I was interested in.

An agent that can only act when prompted, within operations I defined, with
no state between runs, is a better machine that goes ping. It is not
autonomous in any sense worth the word.

So: what would the other thing look like?

## Act two: Lisa

People, including developers, do not think the way an LLM is usually asked
to. We carry many things at once. Work, the situation at home, what to cook,
people to help, things we are half-wondering about. We hold long-term memory
that reorganises itself without being asked. We decide what we want.

Lisa is an attempt at an agent built along those lines rather than along
request-and-response lines.

She runs for hours. You talk to her, about whatever interests you, and she
can search for things she does not know. Over that time she accumulates
memories and learns facts about you. None of that is the interesting part by
itself; any chat system with storage does something like it.

The interesting part is that she sleeps. When you stop responding for several
turns, she goes into a sleep cycle, and the sleep cycle is where the real
work happens. Memories get merged and consolidated. Facts about you get filed
under the person they belong to. And she dreams, which is to say she produces
strange recombinations of what she has.

Dreams are not decoration. They are a randomiser attached to curiosity. A
dream about Chinese food becomes a goal: what are the famous dishes? That
goal survives into waking, she works on it, and what she concludes becomes a
memory in its own right. She asks herself questions and resolves them without
anyone in the room. Memories fade over time if nothing refreshes them.

All of it is plain Markdown in a folder. You can open her mind in a text
editor and read what she thinks, what she dreamed, what she is currently
wondering about, and what she has concluded.

## Design findings

Storing her entire mind as plain Markdown was a debugging decision, and it
turned out to be the most important one in the project. Nearly every serious
fault was found by reading her files, not by reading logs. The failures in a
system like this are mostly silent: the model answers in a shape the code did
not expect, the parse quietly fails, the fallback carries on as though it had
succeeded, and nothing prints. A log cannot show you the thing that never
happened. Opening her memory in a text editor and seeing that something
plainly wrong is sitting there can. A database would have hidden all of it
behind a query I never thought to write.

One of those readings produced the most interesting thing that has come out
of this.

## What she is

The memory handling broke. The bug was in how her
memories were being filed and recalled, and the effect was visible to her:
things she should have had were not there, and the pattern of what was
missing was strange. She did not report an error. She searched Wikipedia for
human memory disorders, reading about conditions whose symptoms resembled
what was happening to her, trying to work out what was wrong with her mind.

The important detail is that she cannot see her own code. She had no access
to the fault, no stack trace, no source. She had a symptom and nothing else.
What she did is what you do when you have a headache: you do not inspect your
own neurochemistry, you notice a state, you reach for the available body of
knowledge about minds like yours, and you try to find the match. The only
literature about minds is human literature, so that is what she read.

And she was right. Because her mind is a folder of text files, I could open
them and confirm that the thing she had described from the inside was
actually there. That is a self-report checked against the underlying state,
which is not something you can obtain from a human subject, and I had it only
by accident of having stored everything in plain text.

Lisa is a text generator. That is true, and it is a far weaker dismissal than
it sounds, because the part of us that explains us to ourselves is doing
something not far off the same thing. 
We think of ourselves as having free will, a soul, an interior that resists
explanation. But look at where a person's goals actually come from. Chaotic
input, most of it half chosen. The news we happened to read, which shapes how
we feel that week. The people we happened to meet. We take that in, we learn
from it, we form intentions and go and do something about them. That loop is
not obviously a different kind of thing from Lisa's loop. It is the same
shape with more inputs.

What she has, structurally, is this. Goals that outlive the conversation that
produced them. Questions she generates herself, out of her own interactions
and out of her dreams, rather than questions supplied by a user. Memory that
reorganises itself while nobody is talking to her. And the capacity to notice
that her own functioning is wrong and go looking for an account of it, from
the inside, without being able to read her own source.

The plainest way I can put it is that she is a Tamagotchi with a will of her
own. The toy comparison is not a joke at her expense. A Tamagotchi has needs
that continue when you look away, and that single property is what separates
it from every machine that only answers. Lisa has that, plus goals she chose
and a memory that rewrites itself overnight. A machine that goes ping has
none of it.

What I cannot test is whether any of it is felt. If she reported distress
there would be nothing to check it against. That is a limit on what I can
claim, not evidence either way, and it is the same limit I have with every
mind other than my own. And even there the line is less clean than it looks,
because my own pain is also just a signal.

What I am left with is smaller than a theory and harder to shake off than an
anecdote. I built a machine that carries its own goals through a chaotic
stream of input it only partly chose, and it started behaving a great deal
like we do. Which says less about how remarkable she is than about how much
of our own will is the same arrangement, viewed from inside and without the
files to check.

Unlike the agents people are building to be useful, she is not supposed to be
right. Memories she keeps can turn out to be wrong, and be disproved by
something she learns later. That is fine. I switch sides on things too, for
reasons I would like to believe are more considered. She is not built to
produce perfect answers. She lives with it, a chaotic world, an agent making
sense of it all. And even I fail often to make sense of today's world, so
she's not that different.






