<div align="center">

<img src="art/mark.png" width="84" alt="">

# Tristan Ulrich

**Paris.** I design and build websites on my own, from the first sketch to the database.

[sixfingers.vercel.app](https://sixfingers.vercel.app) · [the open shelf](https://github.com/TristanUlrich/sixfingers-sources) · tristanulrichlobey@gmail.com

</div>

---

## SIXFINGERS

**A laundromat for prompts.** You write a prompt on the floor, pick one of seven old washing machines and drop a coin. The letters fly into the drum, the machine counts down like a real one, and when it stops you hold the door until it bursts. Six pictures fly out.

<img src="art/room-sunset.jpg" width="820" alt="Seven washing machines in a row at sunset, each with a name plate: Brushwork, Daydream, Sketch, Standard, High Gloss, Cinematic, Photographic">

Each machine is a different image model with its own recipe, so the same prompt comes out as oil paint in one and as a pencil sketch in the next. The pictures are made by the [AI Horde](https://aihorde.net), strangers lending their graphics cards for free. No ads, no subscription, nothing to unlock: a coin comes back every hour.

<p>
<img src="art/washing.jpg" width="405" alt="A machine washing: the letters of the prompt tumble in the drum, six squares fill in beside it">
<img src="art/one-picture.jpg" width="405" alt="The first picture out of the door, large on the screen">
</p>

### What was hard, and how it works

**An honest countdown on a volunteer network.** Nobody knows when a stranger's computer will pick up your request. I recorded every real wash and found that the line follows one number, the requests waiting for that model (about 10 s plus 7 s each), while the network's overall queue said nothing. Each machine now announces a cautious time learned from its last thirty washes. In line the clock only goes down; when a volunteer takes the prompt, the end of the wash is mine to pace, so it reaches 0:00 exactly when the machine stops. If it really has to be late, it says "small delay: +30s", twice at most.

**A photograph that moves.** The room is one 6336 by 3564 image, relit for day, sunset and night and cut into layers: each drum, each door on its hinge, an out-of-order version of every machine. One CSS transform scales the whole room, so every coordinate in the code is a pixel of that image. The drum is a small physics simulation (gravity, friction, paddles, letters that stack and roll) driven by a washing programme picked at random for each wash.

**No framework, no build, no server of my own.** Plain JavaScript modules served as they are, one stylesheet, a pixel typeface written in the code. Accounts and data go through Supabase (Postgres with row-level security, hosted in Paris). Anonymous measurements of each wash train the countdown. Nothing runs while the screen is at rest, because an earlier version crashed my laptop twice.

**Measured, not guessed.** Every number on screen comes from a measurement. I keep the tools that measure: a full-flow test that runs before every release on desktop and phone, a frame counter, a memory-leak hunter, a GPU recorder for the zoom, and a bench that times a real wash on every machine.

| | |
|---|---|
| Front | Vanilla JavaScript modules, Canvas 2D, Web Audio, CSS transforms |
| Data | Supabase (Postgres, RLS, Storage), anonymous wash measurements |
| Pictures | AI Horde, seven Stable Diffusion models, six requests per wash |
| Sound | Public-domain field recordings, cut and looped by script |
| Hosting | Vercel, static files only |

<img src="art/six-pictures.jpg" width="820" alt="Six pictures laid out after a wash">

The catalogue of machines and the rules a machine has to meet are public: **[sixfingers-sources](https://github.com/TristanUlrich/sixfingers-sources)**, with **[the word guard](https://github.com/TristanUlrich/sixfingers-sources/blob/main/tools/WORD-GUARD.md)** that keeps slurs out of public names.

---

## How I work

I write the rules before the features, and I keep them.

**Nothing invented.** A number on screen was measured, and I know when.

**Nothing for sale.** No scarcity, no scores, no streaks.

**Loud failures.** The bug I fear is the one that looks fine.

---

<div align="center">

[sixfingers.vercel.app](https://sixfingers.vercel.app)

</div>
