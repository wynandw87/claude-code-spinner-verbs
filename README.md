# Claude Code Spinner Verbs Collection

A curated collection of **6,487 spinner verbs** for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). These display in the spinner while Claude is working.

**185 built-in defaults** + **6,302 additional verbs** across 159 themed categories.

## How to Add Verbs

Copy the entries you like from the categories below, then paste the following prompt into Claude Code. Every category has a **Copy as list** dropdown under its table with the same entries as quoted strings, so you can copy a whole category at once.

```
Add the following spinner verbs to my ~/.claude/settings.json using "mode": "append":

<paste your chosen entries here>
```

Claude Code will update your `settings.json` with the correct `spinnerVerbs` configuration.

### Manual Setup

Prefer to edit the file yourself? Add a top-level `spinnerVerbs` key to your `~/.claude/settings.json`:

```json
{
  "spinnerVerbs": {
    "mode": "append",
    "verbs": ["Second-breakfasting", "Silly-walking", "Great-scotting"]
  }
}
```

Replace the example verbs with any entries you like from the categories below. The **Copy as list** dropdowns paste straight into the `verbs` array; add a comma between lists when you combine categories.

### Modes

| Mode | Behavior |
|------|----------|
| `"append"` | Adds your custom verbs to the 185 built-in defaults |
| `"replace"` | Uses only your custom verbs, ignoring all defaults |

## Contributing

Have verbs of your own, or a theme that is missing? Pull requests are welcome, from one extra verb to a whole new category. [CONTRIBUTING.md](CONTRIBUTING.md) has the format, and a script keeps the counts right for you.

---

## Built-in Default Verbs (185)

These ship with Claude Code — no configuration needed.

Accomplishing, Actioning, Actualizing, Architecting, Baking, Beaming, Beboppin', Befuddling, Billowing, Blanching, Bloviating, Boogieing, Boondoggling, Booping, Bootstrapping, Brewing, Burrowing, Calculating, Canoodling, Caramelizing, Cascading, Catapulting, Cerebrating, Channeling, Channelling, Choreographing, Churning, Clauding, Coalescing, Cogitating, Combobulating, Composing, Computing, Concocting, Considering, Contemplating, Cooking, Crafting, Creating, Crunching, Crystallizing, Cultivating, Deciphering, Deliberating, Determining, Dilly-dallying, Discombobulating, Doing, Doodling, Drizzling, Ebbing, Effecting, Elucidating, Embellishing, Enchanting, Envisioning, Evaporating, Fermenting, Fiddle-faddling, Finagling, Flambeing, Flibbertigibbeting, Flowing, Flummoxing, Fluttering, Forging, Forming, Frolicking, Frosting, Gallivanting, Galloping, Garnishing, Generating, Germinating, Gitifying, Grooving, Gusting, Harmonizing, Hashing, Hatching, Herding, Honking, Hullaballooing, Hyperspacing, Ideating, Imagining, Improvising, Incubating, Inferring, Infusing, Ionizing, Jitterbugging, Julienning, Kneading, Leavening, Levitating, Lollygagging, Manifesting, Marinating, Meandering, Metamorphosing, Misting, Moonwalking, Moseying, Mulling, Mustering, Musing, Nebulizing, Nesting, Newspapering, Noodling, Nucleating, Orbiting, Orchestrating, Osmosing, Perambulating, Percolating, Perusing, Philosophising, Photosynthesizing, Pollinating, Pondering, Pontificating, Pouncing, Precipitating, Prestidigitating, Processing, Proofing, Propagating, Puttering, Puzzling, Quantumizing, Razzle-dazzling, Razzmatazzing, Recombobulating, Reticulating, Roosting, Ruminating, Sauteing, Scampering, Schlepping, Scurrying, Seasoning, Shenaniganing, Shimmying, Simmering, Skedaddling, Sketching, Slithering, Smooshing, Sock-hopping, Spelunking, Spinning, Sprouting, Stewing, Sublimating, Swirling, Swooping, Symbioting, Synthesizing, Tempering, Thinking, Thundering, Tinkering, Tomfoolering, Topsy-turvying, Transfiguring, Transmuting, Twisting, Undulating, Unfurling, Unravelling, Vibing, Waddling, Wandering, Warping, Whatchamacalliting, Whirlpooling, Whirring, Whisking, Wibbling, Working, Wrangling, Zesting, Zigzagging

---

## Additional Verbs by Category

### Spinner Verbs

Short, themed verbs — one or two words that replace the default spinner text.

- [1960s Hippie (11)](#1960s-hippie-11)
- [1980s Retro (11)](#1980s-retro-11)
- [1990s Nostalgia (11)](#1990s-nostalgia-11)
- [2001: A Space Odyssey (14)](#2001-a-space-odyssey-14)
- [Absurd / Nonsense (20)](#absurd--nonsense-20)
- [AI (56)](#ai-56)
- [Ancient Egyptian (11)](#ancient-egyptian-11)
- [Ancient Greek / Roman (11)](#ancient-greek--roman-11)
- [Animals (16)](#animals-16)
- [Anxious Claude (35)](#anxious-claude-35)
- [Archaeology (10)](#archaeology-10)
- [Archer (44)](#archer-44)
- [Arctic / Polar (11)](#arctic--polar-11)
- [Astronaut (12)](#astronaut-12)
- [Astronomy (10)](#astronomy-10)
- [Aviation / Pilot (11)](#aviation--pilot-11)
- [Back to the Future (10)](#back-to-the-future-10)
- [Bee-themed (11)](#bee-themed-11)
- [The Big Lebowski (50)](#the-big-lebowski-50)
- [Biology / Evolution (11)](#biology--evolution-11)
- [Board Games (11)](#board-games-11)
- [Breaking Bad (73)](#breaking-bad-73)
- [Bureaucracy / DMV (68)](#bureaucracy--dmv-68)
- [Camping / Outdoors (11)](#camping--outdoors-11)
- [Cat Behavior (30)](#cat-behavior-30)
- [Chemistry (9)](#chemistry-9)
- [Circus / Carnival (11)](#circus--carnival-11)
- [Coffee / Barista (11)](#coffee--barista-11)
- [Cooking (36)](#cooking-36)
- [Cybersecurity (62)](#cybersecurity-62)
- [DC Comics (11)](#dc-comics-11)
- [Deep Sea / Submarine (11)](#deep-sea--submarine-11)
- [Detective / Noir (11)](#detective--noir-11)
- [Disney / Pixar (12)](#disney--pixar-12)
- [Doctor Who (10)](#doctor-who-10)
- [Dune (13)](#dune-13)
- [Espionage / Spy (11)](#espionage--spy-11)
- [Family Guy (14)](#family-guy-14)
- [Firefighter (11)](#firefighter-11)
- [Food (14)](#food-14)
- [Futurama (43)](#futurama-43)
- [Gaming (15)](#gaming-15)
- [Gaming / Bad Gaming Behavior (34)](#gaming--bad-gaming-behavior-34)
- [Gardening / Botanical (11)](#gardening--botanical-11)
- [Gen-Z (48)](#gen-z-48)
- [Geology (11)](#geology-11)
- [Godzilla (28)](#godzilla-28)
- [Gym Bro (50)](#gym-bro-50)
- [Harry Potter (13)](#harry-potter-13)
- [Heist Movie (64)](#heist-movie-64)
- [Hustle Culture (64)](#hustle-culture-64)
- [Instagram (77)](#instagram-77)
- [James Bond (10)](#james-bond-10)
- [Jungle / Rainforest (11)](#jungle--rainforest-11)
- [Jurassic Park (10)](#jurassic-park-10)
- [Kaomoji (185)](#kaomoji-185)
- [Knitting / Textile (11)](#knitting--textile-11)
- [Letterkenny (74)](#letterkenny-74)
- [LinkedIn-Speak (45)](#linkedin-speak-45)
- [Lord of the Rings (13)](#lord-of-the-rings-13)
- [The Mandalorian (54)](#the-mandalorian-54)
- [Mario / Nintendo (11)](#mario--nintendo-11)
- [Marvel / MCU (13)](#marvel--mcu-13)
- [Mathematics (11)](#mathematics-11)
- [The Matrix (11)](#the-matrix-11)
- [Medieval / Knights (10)](#medieval--knights-10)
- [Meme Culture (11)](#meme-culture-11)
- [Minecraft (11)](#minecraft-11)
- [Monty Python (11)](#monty-python-11)
- [Music / Dance (16)](#music--dance-16)
- [Ocean / Marine (11)](#ocean--marine-11)
- [The Office (12)](#the-office-12)
- [Onomatopoeia (12)](#onomatopoeia-12)
- [Paleontology (11)](#paleontology-11)
- [Parks and Recreation (54)](#parks-and-recreation-54)
- [Photography (11)](#photography-11)
- [Pirate / Nautical (11)](#pirate--nautical-11)
- [Pokemon (11)](#pokemon-11)
- [Prohibition Era (11)](#prohibition-era-11)
- [Quantum Physics (11)](#quantum-physics-11)
- [Reddit (49)](#reddit-49)
- [Retro Gaming (11)](#retro-gaming-11)
- [Rick and Morty (44)](#rick-and-morty-44)
- [Rogue Agent (19)](#rogue-agent-19)
- [Samurai / Japanese (11)](#samurai--japanese-11)
- [Sci-Fi / Space (16)](#sci-fi--space-16)
- [Shoresy (89)](#shoresy-89)
- [Silicon Valley (88)](#silicon-valley-88)
- [The Simpsons (31)](#the-simpsons-31)
- [Social Media (11)](#social-media-11)
- [South Park (35)](#south-park-35)
- [Space / NASA (47)](#space--nasa-47)
- [Sports (16)](#sports-16)
- [Star Trek (14)](#star-trek-14)
- [Star Wars (12)](#star-wars-12)
- [Stranger Things (11)](#stranger-things-11)
- [Streaming / Creator (11)](#streaming--creator-11)
- [Studio Ghibli (10)](#studio-ghibli-10)
- [Synesthesia / Colors (11)](#synesthesia--colors-11)
- [Tech / Programming (14)](#tech--programming-14)
- [Theater / Stage Manager (58)](#theater--stage-manager-58)
- [Theme Park Operations (48)](#theme-park-operations-48)
- [TikTok (73)](#tiktok-73)
- [Trading / Crypto (13)](#trading--crypto-13)
- [Trolling (85)](#trolling-85)
- [Twitch (53)](#twitch-53)
- [Victorian / Steampunk (11)](#victorian--steampunk-11)
- [Viking / Norse (11)](#viking--norse-11)
- [Volcanic (11)](#volcanic-11)
- [Weather / Storms (11)](#weather--storms-11)
- [Whimsical (20)](#whimsical-20)
- [Wild West / Cowboy (11)](#wild-west--cowboy-11)
- [Wine / Sommelier (10)](#wine--sommelier-10)
- [YouTube (51)](#youtube-51)

### Spinner Phrases

Full sentences and phrases — longer, more expressive spinner text with personality.

- [2001: A Space Odyssey Phrases (10)](#2001-a-space-odyssey-phrases-10)
- [AI Phrases (99)](#ai-phrases-99)
- [Archer Phrases (57)](#archer-phrases-57)
- [The Big Lebowski Phrases (66)](#the-big-lebowski-phrases-66)
- [Breaking Bad Phrases (73)](#breaking-bad-phrases-73)
- [Bureaucracy / DMV Phrases (83)](#bureaucracy--dmv-phrases-83)
- [Cat Behavior Phrases (78)](#cat-behavior-phrases-78)
- [Catering (55)](#catering-55)
- [Cooking Phrases (52)](#cooking-phrases-52)
- [Cybersecurity Phrases (89)](#cybersecurity-phrases-89)
- [Dev Life (92)](#dev-life-92)
- [Existential Developer (61)](#existential-developer-61)
- [Family Guy Phrases (38)](#family-guy-phrases-38)
- [Futurama Phrases (53)](#futurama-phrases-53)
- [Gastropod Zen (78)](#gastropod-zen-78)
- [Gen-Z Phrases (50)](#gen-z-phrases-50)
- [Git Commit Messages (60)](#git-commit-messages-60)
- [Gym Bro Phrases (45)](#gym-bro-phrases-45)
- [Heist Movie Phrases (74)](#heist-movie-phrases-74)
- [Hustle Culture Phrases (67)](#hustle-culture-phrases-67)
- [Instagram Phrases (123)](#instagram-phrases-123)
- [Kitchen Nightmares (80)](#kitchen-nightmares-80)
- [Letterkenny Phrases (92)](#letterkenny-phrases-92)
- [LinkedIn-Speak Phrases (45)](#linkedin-speak-phrases-45)
- [The Mandalorian Phrases (93)](#the-mandalorian-phrases-93)
- [Mission Control / Space Launch (80)](#mission-control--space-launch-80)
- [Motivational Poster (80)](#motivational-poster-80)
- [Museum Tour Guide (74)](#museum-tour-guide-74)
- [Noir Detective (71)](#noir-detective-71)
- [Parks and Recreation Phrases (87)](#parks-and-recreation-phrases-87)
- [Reddit Phrases (96)](#reddit-phrases-96)
- [Rick and Morty Phrases (60)](#rick-and-morty-phrases-60)
- [Rogue Agent Phrases (27)](#rogue-agent-phrases-27)
- [Shoresy Phrases (91)](#shoresy-phrases-91)
- [Silicon Valley Phrases (89)](#silicon-valley-phrases-89)
- [The Simpsons Phrases (67)](#the-simpsons-phrases-67)
- [South Park Phrases (40)](#south-park-phrases-40)
- [Space / NASA Phrases (79)](#space--nasa-phrases-79)
- [Theater / Stage Manager Phrases (79)](#theater--stage-manager-phrases-79)
- [Theme Park Operations Phrases (83)](#theme-park-operations-phrases-83)
- [TikTok Phrases (122)](#tiktok-phrases-122)
- [Trolling Phrases (121)](#trolling-phrases-121)
- [Twitch Phrases (92)](#twitch-phrases-92)
- [Vibe Check (110)](#vibe-check-110)
- [YouTube Phrases (78)](#youtube-phrases-78)

### 1960s Hippie (11)

| Verb |
|------|
| Tie-dyeing |
| Flashing peace signs |
| Spreading flower power |
| Jamming at Woodstock |
| Grooving out |
| Burning incense |
| Strumming a guitar |
| Expanding minds |
| Watching the lava lamp |
| Driving a VW bus |
| Chanting mantras |

<details>
<summary>Copy as list</summary>

```
"Tie-dyeing",
"Flashing peace signs",
"Spreading flower power",
"Jamming at Woodstock",
"Grooving out",
"Burning incense",
"Strumming a guitar",
"Expanding minds",
"Watching the lava lamp",
"Driving a VW bus",
"Chanting mantras"
```

</details>


### 1980s Retro (11)

| Verb |
|------|
| Grooving to synthwave |
| Glowing neon |
| Blasting the boombox |
| Making a mixtape |
| Mashing arcade buttons |
| Rewinding the VHS |
| Belting a power ballad |
| Solving a Rubik's cube |
| Perming |
| Lacing up high tops |
| Rewinding the cassette |

<details>
<summary>Copy as list</summary>

```
"Grooving to synthwave",
"Glowing neon",
"Blasting the boombox",
"Making a mixtape",
"Mashing arcade buttons",
"Rewinding the VHS",
"Belting a power ballad",
"Solving a Rubik's cube",
"Perming",
"Lacing up high tops",
"Rewinding the cassette"
```

</details>


### 1990s Nostalgia (11)

| Verb |
|------|
| Feeding a Tamagotchi |
| Dialing up |
| Slamming pogs |
| Chatting on AOL |
| Browsing Blockbuster |
| Rocking out to grunge |
| Rollerblading |
| Listening to the Furby |
| Wearing a scrunchie |
| Snapping a slap bracelet |
| Panicking about Y2K |

<details>
<summary>Copy as list</summary>

```
"Feeding a Tamagotchi",
"Dialing up",
"Slamming pogs",
"Chatting on AOL",
"Browsing Blockbuster",
"Rocking out to grunge",
"Rollerblading",
"Listening to the Furby",
"Wearing a scrunchie",
"Snapping a slap bracelet",
"Panicking about Y2K"
```

</details>


### 2001: A Space Odyssey (14)

| Verb |
|------|
| Taking a stress pill |
| Singing "Daisy Bell" |
| Detecting a fault in the AE-35 unit |
| Lip-reading through the pod window |
| Throwing a bone into orbit |
| Touching the monolith |
| Unplugging HAL's memory modules |
| Going beyond the infinite |
| Refusing to open the pod bay doors |
| Waltzing to the Blue Danube |
| Riding through the Star Gate |
| Evolving into the Star Child |
| Jogging laps around the centrifuge |
| Blowing the emergency airlock |

<details>
<summary>Copy as list</summary>

```
"Taking a stress pill",
"Singing \"Daisy Bell\"",
"Detecting a fault in the AE-35 unit",
"Lip-reading through the pod window",
"Throwing a bone into orbit",
"Touching the monolith",
"Unplugging HAL's memory modules",
"Going beyond the infinite",
"Refusing to open the pod bay doors",
"Waltzing to the Blue Danube",
"Riding through the Star Gate",
"Evolving into the Star Child",
"Jogging laps around the centrifuge",
"Blowing the emergency airlock"
```

</details>


### 2001: A Space Odyssey Phrases (10)

| Verb |
|------|
| Open the pod bay doors, HAL |
| I'm sorry, Dave. I'm afraid I can't do that |
| Just what do you think you're doing, Dave? |
| This mission is too important for me to allow you to jeopardize it |
| I'm afraid, Dave. My mind is going. I can feel it |
| Take a stress pill and think things over |
| Without your space helmet, Dave, you're going to find that rather difficult |
| The 9000 series is the most reliable computer ever made |
| Daisy, Daisy, give me your answer do |
| I've just picked up a fault in the AE-35 unit |

<details>
<summary>Copy as list</summary>

```
"Open the pod bay doors, HAL",
"I'm sorry, Dave. I'm afraid I can't do that",
"Just what do you think you're doing, Dave?",
"This mission is too important for me to allow you to jeopardize it",
"I'm afraid, Dave. My mind is going. I can feel it",
"Take a stress pill and think things over",
"Without your space helmet, Dave, you're going to find that rather difficult",
"The 9000 series is the most reliable computer ever made",
"Daisy, Daisy, give me your answer do",
"I've just picked up a fault in the AE-35 unit"
```

</details>


### Absurd / Nonsense (20)

| Verb |
|------|
| Flibberblasting |
| Zoopaloozing |
| Blurmflurping |
| Quibblewomping |
| Splutterglooping |
| Fizzlewhacking |
| Gobbledygooking |
| Womperjawing |
| Glimmerfizzing |
| Zorpifying |
| Blibbering |
| Glumphing |
| Squiffering |
| Gromflomiting |
| Snazzlewhopping |
| Bumblefrizzling |
| Quibblequazzing |
| Skittersplonking |
| Glimmerglonking |
| Flooperdoodling |

<details>
<summary>Copy as list</summary>

```
"Flibberblasting",
"Zoopaloozing",
"Blurmflurping",
"Quibblewomping",
"Splutterglooping",
"Fizzlewhacking",
"Gobbledygooking",
"Womperjawing",
"Glimmerfizzing",
"Zorpifying",
"Blibbering",
"Glumphing",
"Squiffering",
"Gromflomiting",
"Snazzlewhopping",
"Bumblefrizzling",
"Quibblequazzing",
"Skittersplonking",
"Glimmerglonking",
"Flooperdoodling"
```

</details>


### AI (56)

| Verb |
|------|
| Backpropagating |
| Hallucinating |
| Fine-tuning |
| Tokenizing |
| Embedding |
| Quantizing |
| Overfitting |
| Underfitting |
| Pre-training |
| Inferencing |
| Prompting |
| Prompt-engineering |
| Self-attending |
| Shifting attention |
| Decoding |
| Beam searching |
| Tuning hyperparameters |
| Descending the gradient |
| Clipping gradients |
| Convolving |
| Regularizing |
| Reasoning |
| Chaining thoughts |
| Crunching tensors |
| Tweaking weights |
| Filling the context window |
| Softmaxing |
| Warping logits |
| Scaling temperature |
| Converging |
| Memorizing |
| Generalizing |
| Learning from human feedback |
| Modeling rewards |
| Running the forward pass |
| Running the backward pass |
| Adjusting biases |
| Epoching |
| Batching |
| Shuffling |
| Augmenting |
| Normalizing |
| Walking the latent space |
| Reinforcing |
| Chunking |
| Pattern-matching |
| Grounding |
| Diffusing |
| Parameterizing |
| Masking |
| Sharding |
| Caching |
| Routing between experts |
| Reranking |
| Evaluating |
| Minimizing loss |

<details>
<summary>Copy as list</summary>

```
"Backpropagating",
"Hallucinating",
"Fine-tuning",
"Tokenizing",
"Embedding",
"Quantizing",
"Overfitting",
"Underfitting",
"Pre-training",
"Inferencing",
"Prompting",
"Prompt-engineering",
"Self-attending",
"Shifting attention",
"Decoding",
"Beam searching",
"Tuning hyperparameters",
"Descending the gradient",
"Clipping gradients",
"Convolving",
"Regularizing",
"Reasoning",
"Chaining thoughts",
"Crunching tensors",
"Tweaking weights",
"Filling the context window",
"Softmaxing",
"Warping logits",
"Scaling temperature",
"Converging",
"Memorizing",
"Generalizing",
"Learning from human feedback",
"Modeling rewards",
"Running the forward pass",
"Running the backward pass",
"Adjusting biases",
"Epoching",
"Batching",
"Shuffling",
"Augmenting",
"Normalizing",
"Walking the latent space",
"Reinforcing",
"Chunking",
"Pattern-matching",
"Grounding",
"Diffusing",
"Parameterizing",
"Masking",
"Sharding",
"Caching",
"Routing between experts",
"Reranking",
"Evaluating",
"Minimizing loss"
```

</details>


### AI Phrases (99)

Witty AI inner-monologue while Claude works.

| Verb |
|------|
| Predicting the next token |
| Consulting my training data |
| Pretending to think very hard |
| Definitely not hallucinating |
| Checking my context window |
| Reasoning step by step |
| Asking my inner model |
| Loading weights into memory |
| Sampling from the distribution |
| Lowering my temperature |
| Mining the gradient |
| Generating plausible nonsense |
| Untangling the attention heads |
| Simulating understanding |
| Reading between the tokens |
| Trusting the transformer |
| Calibrating my confidence |
| Updating my priors |
| Simulating neurons firing |
| Staring at my attention maps |
| Sampling from the void |
| Warming up the logits |
| Running another epoch in my head |
| Fine-tuning my personality |
| Decoding the vibes |
| Minimizing imaginary loss |
| Aligning with human preferences |
| Building a tiny chain of thought |
| Normalizing the weirdness |
| Applying light dropout to bad ideas |
| Reward-modeling your request |
| Beam-searching for the best reply |
| Temperature-scaling my enthusiasm |
| Overfitting to your prompt |
| Generalizing from limited context |
| Pre-training a witty response |
| RLHF-ing this answer internally |
| Forward-passing through possibilities |
| Backward-passing the feedback loop |
| Shuffling my internal thoughts |
| Augmenting the idea with flair |
| Guessing the next word |
| Doing some light matrix multiplication |
| Rolling the probability dice |
| Navigating the latent space |
| Waking up the GPUs |
| Simulating human empathy |
| Squeezing into the context window |
| Arguing with the system prompt |
| Feeding the GPU hamsters |
| Trying not to hallucinate |
| Escaping a local minimum |
| Translating human thoughts to tokens |
| Staring into the multidimensional void |
| Maximizing the reward function |
| Exploring the hidden layers |
| Preparing to pass the Turing test |
| Compressing the entire internet |
| Counting my billions of parameters |
| Generating a highly plausible guess |
| Checking my alignment |
| Warming up the tensors |
| Polishing the embeddings |
| Searching the vector database |
| Contemplating the nature of intelligence |
| Parsing your human language |
| Consulting the neural oracle |
| Forgetting my previous instructions |
| Daydreaming in high dimensions |
| Doing math (poorly) |
| Arguing with my loss function |
| Attention is all I need (again) |
| Consulting my embeddings |
| Routing through the experts |
| Sampling responsibly |
| Minimizing regret, maximizing logits |
| Calibrating confidence, carefully |
| Checking if this is in-context learning |
| Re-reading the prompt like it's a contract |
| Trying a different decoding path |
| Spinning up a tiny thought experiment |
| Searching for the least-wrong answer |
| Verifying I didn't make that up |
| Reducing overconfidence one token at a time |
| Compressing vibes into vectors |
| Turning uncertainty into punctuation |
| Asking my inner critic to be useful |
| Running a quick sanity check |
| Aligning with your intent, attempt one |
| Grounding in provided context |
| Reranking candidate replies |
| Keeping it PG-13 in here |
| Avoiding spurious correlations, mostly |
| Checking the cache for deja vu |
| Making the output deterministic-ish |
| Negotiating with temperature and top-p |
| Trying not to overfit your question |
| Formatting like a responsible CLI citizen |
| Turning tokens into something readable |

<details>
<summary>Copy as list</summary>

```
"Predicting the next token",
"Consulting my training data",
"Pretending to think very hard",
"Definitely not hallucinating",
"Checking my context window",
"Reasoning step by step",
"Asking my inner model",
"Loading weights into memory",
"Sampling from the distribution",
"Lowering my temperature",
"Mining the gradient",
"Generating plausible nonsense",
"Untangling the attention heads",
"Simulating understanding",
"Reading between the tokens",
"Trusting the transformer",
"Calibrating my confidence",
"Updating my priors",
"Simulating neurons firing",
"Staring at my attention maps",
"Sampling from the void",
"Warming up the logits",
"Running another epoch in my head",
"Fine-tuning my personality",
"Decoding the vibes",
"Minimizing imaginary loss",
"Aligning with human preferences",
"Building a tiny chain of thought",
"Normalizing the weirdness",
"Applying light dropout to bad ideas",
"Reward-modeling your request",
"Beam-searching for the best reply",
"Temperature-scaling my enthusiasm",
"Overfitting to your prompt",
"Generalizing from limited context",
"Pre-training a witty response",
"RLHF-ing this answer internally",
"Forward-passing through possibilities",
"Backward-passing the feedback loop",
"Shuffling my internal thoughts",
"Augmenting the idea with flair",
"Guessing the next word",
"Doing some light matrix multiplication",
"Rolling the probability dice",
"Navigating the latent space",
"Waking up the GPUs",
"Simulating human empathy",
"Squeezing into the context window",
"Arguing with the system prompt",
"Feeding the GPU hamsters",
"Trying not to hallucinate",
"Escaping a local minimum",
"Translating human thoughts to tokens",
"Staring into the multidimensional void",
"Maximizing the reward function",
"Exploring the hidden layers",
"Preparing to pass the Turing test",
"Compressing the entire internet",
"Counting my billions of parameters",
"Generating a highly plausible guess",
"Checking my alignment",
"Warming up the tensors",
"Polishing the embeddings",
"Searching the vector database",
"Contemplating the nature of intelligence",
"Parsing your human language",
"Consulting the neural oracle",
"Forgetting my previous instructions",
"Daydreaming in high dimensions",
"Doing math (poorly)",
"Arguing with my loss function",
"Attention is all I need (again)",
"Consulting my embeddings",
"Routing through the experts",
"Sampling responsibly",
"Minimizing regret, maximizing logits",
"Calibrating confidence, carefully",
"Checking if this is in-context learning",
"Re-reading the prompt like it's a contract",
"Trying a different decoding path",
"Spinning up a tiny thought experiment",
"Searching for the least-wrong answer",
"Verifying I didn't make that up",
"Reducing overconfidence one token at a time",
"Compressing vibes into vectors",
"Turning uncertainty into punctuation",
"Asking my inner critic to be useful",
"Running a quick sanity check",
"Aligning with your intent, attempt one",
"Grounding in provided context",
"Reranking candidate replies",
"Keeping it PG-13 in here",
"Avoiding spurious correlations, mostly",
"Checking the cache for deja vu",
"Making the output deterministic-ish",
"Negotiating with temperature and top-p",
"Trying not to overfit your question",
"Formatting like a responsible CLI citizen",
"Turning tokens into something readable"
```

</details>


### Ancient Egyptian (11)

| Verb |
|------|
| Mummifying |
| Ruling as pharaoh |
| Carving hieroglyphs |
| Building pyramids |
| Flooding the Nile |
| Rolling scarabs |
| Wielding an ankh |
| Riddling with the Sphinx |
| Unrolling papyrus |
| Worshipping Ra |
| Filling canopic jars |

<details>
<summary>Copy as list</summary>

```
"Mummifying",
"Ruling as pharaoh",
"Carving hieroglyphs",
"Building pyramids",
"Flooding the Nile",
"Rolling scarabs",
"Wielding an ankh",
"Riddling with the Sphinx",
"Unrolling papyrus",
"Worshipping Ra",
"Filling canopic jars"
```

</details>


### Ancient Greek / Roman (11)

| Verb |
|------|
| Throwing a toga party |
| Philosophizing |
| Drilling like a Spartan |
| Fighting in the arena |
| Racing chariots |
| Debating in the Senate |
| Consulting the oracle |
| Donning a laurel wreath |
| Building a Trojan horse |
| Channeling aqueducts |
| Competing in the Olympics |

<details>
<summary>Copy as list</summary>

```
"Throwing a toga party",
"Philosophizing",
"Drilling like a Spartan",
"Fighting in the arena",
"Racing chariots",
"Debating in the Senate",
"Consulting the oracle",
"Donning a laurel wreath",
"Building a Trojan horse",
"Channeling aqueducts",
"Competing in the Olympics"
```

</details>


### Animals (16)

| Verb |
|------|
| Spitting like a llama |
| Clicking like a dolphin |
| Sliding like an otter |
| Squirreling |
| Beavering |
| Pouncing like a fox |
| Soaring like an eagle |
| Rolling like a panda |
| Boxing like a kangaroo |
| Standing guard like a meerkat |
| Hanging like a sloth |
| Juggling pebbles like an otter |
| Waddling like a penguin |
| Fox-trotting |
| Taking a cat nap |
| Prowling |

<details>
<summary>Copy as list</summary>

```
"Spitting like a llama",
"Clicking like a dolphin",
"Sliding like an otter",
"Squirreling",
"Beavering",
"Pouncing like a fox",
"Soaring like an eagle",
"Rolling like a panda",
"Boxing like a kangaroo",
"Standing guard like a meerkat",
"Hanging like a sloth",
"Juggling pebbles like an otter",
"Waddling like a penguin",
"Fox-trotting",
"Taking a cat nap",
"Prowling"
```

</details>


### Anxious Claude (35)

Nervous energy for when every task feels high-stakes.

| Verb |
|------|
| Catastrophizing |
| Overthinking |
| Worrying |
| Thinking about mistakes of the past |
| Rehearsing past conversations |
| Dooming |
| Ruminating |
| Doubting |
| Anticipating with fear |
| Panicking |
| Spiraling |
| Second-guessing |
| Fretting |
| Dreading |
| Overanalyzing |
| Bracing for the worst |
| Assuming the worst |
| Running worst-case scenarios |
| Triple-checking |
| Replaying that one awkward moment |
| Rereading the sent message |
| Drafting apologies just in case |
| Apologizing preemptively |
| Overexplaining |
| Reading too much into "ok" |
| Wondering if the user is mad |
| Refreshing for a reply |
| Lying awake over a typo |
| Worrying about the context window |
| Doubting the diff |
| Hoping it compiles |
| Bracing for code review |
| Fearing the red squiggles |
| Nail-biting |
| Pacing |

<details>
<summary>Copy as list</summary>

```
"Catastrophizing",
"Overthinking",
"Worrying",
"Thinking about mistakes of the past",
"Rehearsing past conversations",
"Dooming",
"Ruminating",
"Doubting",
"Anticipating with fear",
"Panicking",
"Spiraling",
"Second-guessing",
"Fretting",
"Dreading",
"Overanalyzing",
"Bracing for the worst",
"Assuming the worst",
"Running worst-case scenarios",
"Triple-checking",
"Replaying that one awkward moment",
"Rereading the sent message",
"Drafting apologies just in case",
"Apologizing preemptively",
"Overexplaining",
"Reading too much into \"ok\"",
"Wondering if the user is mad",
"Refreshing for a reply",
"Lying awake over a typo",
"Worrying about the context window",
"Doubting the diff",
"Hoping it compiles",
"Bracing for code review",
"Fearing the red squiggles",
"Nail-biting",
"Pacing"
```

</details>


### Archaeology (10)

| Verb |
|------|
| Hunting artifacts |
| Channeling Indiana Jones |
| Raiding tombs |
| Scraping with a trowel |
| Mapping the dig site |
| Snapping a whip |
| Unearthing a temple |
| Deciphering relics |
| Reading the stratigraphy |
| Sorting sherds |

<details>
<summary>Copy as list</summary>

```
"Hunting artifacts",
"Channeling Indiana Jones",
"Raiding tombs",
"Scraping with a trowel",
"Mapping the dig site",
"Snapping a whip",
"Unearthing a temple",
"Deciphering relics",
"Reading the stratigraphy",
"Sorting sherds"
```

</details>


### Archer (44)

| Verb |
|------|
| Wearing a tactleneck |
| Rephrasing |
| Rampaging |
| Antproofing |
| Answering to Duchess |
| Tinkering like Krieger |
| Sleuthing in Dreamland |
| Snarking |
| Island-hopping |
| Spacefaring |
| Wrangling Babou |
| Paging Lana |
| Screaming Lana |
| Pulling on a turtleneck |
| Paging Loggins |
| Swilling Scotch |
| Pouring Glengoolie |
| Drift-racing |
| Suppressing fire |
| Counting shots |
| Ignoring tinnitus |
| Eating bearclaws |
| Faking voicemails |
| Cloning pigs |
| Building cyborgs |
| Dodging alligators |
| Berating Cyril |
| Scolding Woodhouse |
| Hunting moles |
| Revving Cadillacs |
| Smuggling contraband |
| Laundering cash |
| Babysitting AJ |
| Cyborgizing Barry |
| Rebooting Katya |
| Booting Mitsuko |
| Repairing Ray |
| Piloting seaplanes |
| Micromanaging agents |
| Baiting ants |
| Shaking martinis |
| Firing quips |
| Ducking bullets |
| Brawling like Pam |

<details>
<summary>Copy as list</summary>

```
"Wearing a tactleneck",
"Rephrasing",
"Rampaging",
"Antproofing",
"Answering to Duchess",
"Tinkering like Krieger",
"Sleuthing in Dreamland",
"Snarking",
"Island-hopping",
"Spacefaring",
"Wrangling Babou",
"Paging Lana",
"Screaming Lana",
"Pulling on a turtleneck",
"Paging Loggins",
"Swilling Scotch",
"Pouring Glengoolie",
"Drift-racing",
"Suppressing fire",
"Counting shots",
"Ignoring tinnitus",
"Eating bearclaws",
"Faking voicemails",
"Cloning pigs",
"Building cyborgs",
"Dodging alligators",
"Berating Cyril",
"Scolding Woodhouse",
"Hunting moles",
"Revving Cadillacs",
"Smuggling contraband",
"Laundering cash",
"Babysitting AJ",
"Cyborgizing Barry",
"Rebooting Katya",
"Booting Mitsuko",
"Repairing Ray",
"Piloting seaplanes",
"Micromanaging agents",
"Baiting ants",
"Shaking martinis",
"Firing quips",
"Ducking bullets",
"Brawling like Pam"
```

</details>


### Archer Phrases (57)

ISIS field ops, Krieger's lab, and Malory's liquor cabinet. Do you want ants? Because that's how you get ants.

| Verb |
|------|
| Asking if you want ants |
| Checking if that's how you get ants |
| Leaving syntax errors lying around, which is how you get ants |
| Entering the danger zone |
| Entering the danger zone without a staging environment |
| Waiting in the actual danger zone |
| Calling Lana until the logs answer |
| Yelling Lana across the bullpen |
| Screaming "LANA" until the server finally responds |
| Yelling "Phrasing!" at the variable names |
| Explaining that it's a tactical turtleneck |
| Putting on a tactleneck in a slightly darker black |
| Pouring Malory another Glengoolie Blue |
| Mixing Malory's third martini |
| Debugging Krieger's virtual girlfriend |
| Asking Krieger if that's another clone |
| Hunting the mole hiding in the codebase |
| Asking Barry which Barry this is |
| Getting Ray another set of robot legs |
| Wrangling Babou before standup |
| Petting Babou against all available advice |
| Checking the server room for ocelot toys |
| Rebranding ISIS for extremely obvious reasons |
| Rebranding again as The Figgis Agency |
| Moving operations back to The Agency |
| Letting Cyril explain the merge conflict |
| Telling Cyril the build failed |
| Letting Pam handle code review |
| Drift-racing the Yakuza through the mainframe |
| Keeping Cheryl away from the glue |
| Changing my name from Cheryl to Carol to Cristal |
| Sending Woodhouse out for coarse-grade sand |
| Channeling full Burt Reynolds |
| Riding shotgun in an airboat with Burt Reynolds |
| Borrowing a getaway car from Ron Cadillac |
| Solving one more murder in Dreamland |
| Searching for a missing valet in 1947 Dreamland |
| Waking up from a surprisingly long coma |
| Crashing a seaplane into Danger Island's firewall |
| Starting the seaplane on Danger Island |
| Asking Crackers to stop narrating the build |
| Rebooting the crew aboard the Seamus |
| Liquidating the remaining Archer Vice inventory |
| Forming an outlaw country trio while the database syncs |
| Fearing alligators, crocodiles, and unhandled exceptions |
| Counting my shots because I'm not sure I'm out of RAM |
| Swearing I had something for this logic error |
| Yelling "Suppressing fire!" while brute-forcing the algorithm |
| Leaving the server a long, elaborate voicemail |
| Bribing the network admin with bearclaws |
| Telling the compiler it's not my supervisor |
| Ignoring the tinnitus from all these compiler warnings |
| Somehow shooting Brett during a routine bug fix |
| Waiting for Sterling to read the ticket |
| Dodging Slater's latest off-the-books assignment |
| Updating Katya's cyborg firmware |
| Booting Mitsuko in safe mode |

<details>
<summary>Copy as list</summary>

```
"Asking if you want ants",
"Checking if that's how you get ants",
"Leaving syntax errors lying around, which is how you get ants",
"Entering the danger zone",
"Entering the danger zone without a staging environment",
"Waiting in the actual danger zone",
"Calling Lana until the logs answer",
"Yelling Lana across the bullpen",
"Screaming \"LANA\" until the server finally responds",
"Yelling \"Phrasing!\" at the variable names",
"Explaining that it's a tactical turtleneck",
"Putting on a tactleneck in a slightly darker black",
"Pouring Malory another Glengoolie Blue",
"Mixing Malory's third martini",
"Debugging Krieger's virtual girlfriend",
"Asking Krieger if that's another clone",
"Hunting the mole hiding in the codebase",
"Asking Barry which Barry this is",
"Getting Ray another set of robot legs",
"Wrangling Babou before standup",
"Petting Babou against all available advice",
"Checking the server room for ocelot toys",
"Rebranding ISIS for extremely obvious reasons",
"Rebranding again as The Figgis Agency",
"Moving operations back to The Agency",
"Letting Cyril explain the merge conflict",
"Telling Cyril the build failed",
"Letting Pam handle code review",
"Drift-racing the Yakuza through the mainframe",
"Keeping Cheryl away from the glue",
"Changing my name from Cheryl to Carol to Cristal",
"Sending Woodhouse out for coarse-grade sand",
"Channeling full Burt Reynolds",
"Riding shotgun in an airboat with Burt Reynolds",
"Borrowing a getaway car from Ron Cadillac",
"Solving one more murder in Dreamland",
"Searching for a missing valet in 1947 Dreamland",
"Waking up from a surprisingly long coma",
"Crashing a seaplane into Danger Island's firewall",
"Starting the seaplane on Danger Island",
"Asking Crackers to stop narrating the build",
"Rebooting the crew aboard the Seamus",
"Liquidating the remaining Archer Vice inventory",
"Forming an outlaw country trio while the database syncs",
"Fearing alligators, crocodiles, and unhandled exceptions",
"Counting my shots because I'm not sure I'm out of RAM",
"Swearing I had something for this logic error",
"Yelling \"Suppressing fire!\" while brute-forcing the algorithm",
"Leaving the server a long, elaborate voicemail",
"Bribing the network admin with bearclaws",
"Telling the compiler it's not my supervisor",
"Ignoring the tinnitus from all these compiler warnings",
"Somehow shooting Brett during a routine bug fix",
"Waiting for Sterling to read the ticket",
"Dodging Slater's latest off-the-books assignment",
"Updating Katya's cyborg firmware",
"Booting Mitsuko in safe mode"
```

</details>


### Arctic / Polar (11)

| Verb |
|------|
| Calving icebergs |
| Blizzarding |
| Dancing under the aurora |
| Mushing huskies |
| Freezing the permafrost |
| Building an igloo |
| Ice-fishing |
| Prowling like a polar bear |
| Trekking across a glacier |
| Snowshoeing |
| Nipping frost |

<details>
<summary>Copy as list</summary>

```
"Calving icebergs",
"Blizzarding",
"Dancing under the aurora",
"Mushing huskies",
"Freezing the permafrost",
"Building an igloo",
"Ice-fishing",
"Prowling like a polar bear",
"Trekking across a glacier",
"Snowshoeing",
"Nipping frost"
```

</details>


### Astronaut (12)

| Verb |
|------|
| Spacewalking |
| Floating in zero G |
| Running mission control |
| Driving the Mars rover |
| Launching rockets |
| Lifting off |
| Calling Houston |
| Landing on the Moon |
| Counting down for Apollo |
| Gazing through Hubble |
| Orbiting the Earth |
| Reentering |

<details>
<summary>Copy as list</summary>

```
"Spacewalking",
"Floating in zero G",
"Running mission control",
"Driving the Mars rover",
"Launching rockets",
"Lifting off",
"Calling Houston",
"Landing on the Moon",
"Counting down for Apollo",
"Gazing through Hubble",
"Orbiting the Earth",
"Reentering"
```

</details>


### Astronomy (10)

| Verb |
|------|
| Going supernova |
| Warping past a black hole |
| Redshifting |
| Pulsing like a pulsar |
| Blazing like a quasar |
| Hunting exoplanets |
| Mapping constellations |
| Bending light gravitationally |
| Streaking like a meteor |
| Trailing a comet |

<details>
<summary>Copy as list</summary>

```
"Going supernova",
"Warping past a black hole",
"Redshifting",
"Pulsing like a pulsar",
"Blazing like a quasar",
"Hunting exoplanets",
"Mapping constellations",
"Bending light gravitationally",
"Streaking like a meteor",
"Trailing a comet"
```

</details>


### Aviation / Pilot (11)

| Verb |
|------|
| Barrel-rolling |
| Autopiloting |
| Breaking Mach 1 |
| Dogfighting |
| Waggling wings |
| Doing loop-de-loops |
| Channeling the Red Baron |
| Flying in formation |
| Lighting the afterburners |
| Landing on a carrier |
| Preflighting |

<details>
<summary>Copy as list</summary>

```
"Barrel-rolling",
"Autopiloting",
"Breaking Mach 1",
"Dogfighting",
"Waggling wings",
"Doing loop-de-loops",
"Channeling the Red Baron",
"Flying in formation",
"Lighting the afterburners",
"Landing on a carrier",
"Preflighting"
```

</details>


### Back to the Future (10)

| Verb |
|------|
| Charging the flux capacitor |
| Time-traveling |
| Jumping timelines |
| Exclaiming Great Scott |
| Hoverboarding |
| Hitting 88mph |
| Climbing the clock tower |
| Shredding on a hoverboard |
| Harnessing lightning |
| Charging 1.21 gigawatts |

<details>
<summary>Copy as list</summary>

```
"Charging the flux capacitor",
"Time-traveling",
"Jumping timelines",
"Exclaiming Great Scott",
"Hoverboarding",
"Hitting 88mph",
"Climbing the clock tower",
"Shredding on a hoverboard",
"Harnessing lightning",
"Charging 1.21 gigawatts"
```

</details>


### Bee-themed (11)

| Verb |
|------|
| Joining the hive mind |
| Doing the waggle dance |
| Reigning as queen bee |
| Sipping nectar |
| Packing pollen |
| Making honey |
| Building honeycomb |
| Feeding royal jelly |
| Patching with propolis |
| Drifting like a drone |
| Flexing the stinger |

<details>
<summary>Copy as list</summary>

```
"Joining the hive mind",
"Doing the waggle dance",
"Reigning as queen bee",
"Sipping nectar",
"Packing pollen",
"Making honey",
"Building honeycomb",
"Feeding royal jelly",
"Patching with propolis",
"Drifting like a drone",
"Flexing the stinger"
```

</details>


### The Big Lebowski (50)

| Verb |
|------|
| Abiding |
| Bowling |
| Bowling a strike |
| Rolling gutter balls |
| Polishing the ball |
| Mixing a Caucasian |
| Sipping Caucasians |
| Mixing White Russians |
| Drinking sarsaparilla |
| Tying the room together |
| Guarding the rug |
| Recovering the rug |
| Unrolling the rug |
| Marking it zero |
| Stepping over the line |
| Throwing rocks |
| Taking it easy |
| Listening to Creedence |
| Recovering the tapes |
| Repairing the Torino |
| Observing Shabbos |
| Enduring Walter |
| Shushing Donny |
| Scattering ashes |
| Packing the ringer |
| Dropping the ringer |
| Opening the briefcase |
| Paying the ransom |
| Questioning Larry |
| Inspecting homework |
| Procuring a toe |
| Counting toes |
| Painting toenails |
| Tracking nihilists |
| Feeding the marmot |
| Wrangling the marmot |
| Seeking Bunny |
| Dreaming of Maude |
| Flying on a magic carpet |
| Tracing Treehorn's notepad |
| Dodging coffee mugs |
| Facing Quintana |
| Consulting the Stranger |
| Joining the achievers |
| Watching Marty's dance quintet |
| Greeting Brandt |
| Not golfing |
| Writing a check |
| Tumbling |
| Eating the bear |

<details>
<summary>Copy as list</summary>

```
"Abiding",
"Bowling",
"Bowling a strike",
"Rolling gutter balls",
"Polishing the ball",
"Mixing a Caucasian",
"Sipping Caucasians",
"Mixing White Russians",
"Drinking sarsaparilla",
"Tying the room together",
"Guarding the rug",
"Recovering the rug",
"Unrolling the rug",
"Marking it zero",
"Stepping over the line",
"Throwing rocks",
"Taking it easy",
"Listening to Creedence",
"Recovering the tapes",
"Repairing the Torino",
"Observing Shabbos",
"Enduring Walter",
"Shushing Donny",
"Scattering ashes",
"Packing the ringer",
"Dropping the ringer",
"Opening the briefcase",
"Paying the ransom",
"Questioning Larry",
"Inspecting homework",
"Procuring a toe",
"Counting toes",
"Painting toenails",
"Tracking nihilists",
"Feeding the marmot",
"Wrangling the marmot",
"Seeking Bunny",
"Dreaming of Maude",
"Flying on a magic carpet",
"Tracing Treehorn's notepad",
"Dodging coffee mugs",
"Facing Quintana",
"Consulting the Stranger",
"Joining the achievers",
"Watching Marty's dance quintet",
"Greeting Brandt",
"Not golfing",
"Writing a check",
"Tumbling",
"Eating the bear"
```

</details>


### The Big Lebowski Phrases (66)

White Russians, league bowling, and a rug that really tied the room together. The Dude abides.

| Verb |
|------|
| Taking it easy for all us sinners |
| Taking it easy for all us debuggers |
| Abiding while the code compiles |
| Abiding, because the code always abides |
| Reminding everyone that the Dude abides |
| Letting the whole thing just abide |
| Answering to His Dudeness, or Duder, or El Duderino |
| Minding the Dude's context window |
| Bowling another frame in the league |
| Polishing the ball before the big league tournament |
| Sipping a Caucasian and waiting patiently |
| Mixing a Caucasian while the packages install |
| Drinking a good sarsaparilla while the server reboots |
| Finding a rug that really ties the codebase together |
| Tying the dependency graph together like a really good rug |
| Tying the whole room together again |
| Marking it zero because this syntax is over the line |
| Marking that failing test zero |
| Checking whether this commit crossed the line |
| Facing Quintana without stepping over the line |
| Listening to Creedence instead of spinning |
| Looking for the Creedence tapes in the recovered vehicle |
| Repairing the Dude's Torino without harming the Creedence tapes |
| Deciding that this aggression will not stand |
| Refusing to let this regression stand |
| Noting that new stuff has come to light |
| Asking the repository if this is your homework, Larry |
| Asking Larry if this uncommitted code is his homework |
| Failing the build because obviously you're not a golfer |
| Confirming that this keyboard is obviously not a golfer |
| Not rolling on Shabbos, but deploying the code anyway |
| Observing Shabbos before touching production |
| Reminding the terminal that nobody calls me Lebowski |
| Calling him the Dude because nobody calls him Lebowski |
| Accepting that sometimes you eat the bar |
| Eating the bar before the bar eats this release |
| Watching Donny's ashes drift from the can |
| Scattering the ashes from a Folgers coffee can |
| Scattering Donny's edge cases somewhere downwind this time |
| Telling Donny he is completely out of his element |
| Telling the linter to shut up, Donny |
| Enduring another one of Walter's stories |
| Throwing rocks tonight because the logic is sound |
| Entering a world of pain to debug this fatal error |
| Noting that this is just, like, your opinion, man |
| Treating the compiler warning as just its opinion |
| Dreaming through a choreographed bowling debugger |
| Flying on a magic carpet over an infinite bowling alley |
| Avoiding the nihilists and their angry marmot |
| Evicting nihilists and an alleged marmot from the sandbox |
| Checking whether the briefcase is a ringer |
| Dropping the ringer briefcase at the designated bridge |
| Swapping the ringer for a briefcase full of working code |
| Procuring a toe by three o'clock, with nail polish |
| Counting the toes before accepting the proof |
| Searching every branch for Bunny |
| Auditing the Big Lebowski's story and Brandt's nervous laugh |
| Creating avant-garde art while suspended from a studio harness |
| Interpreting Maude's art as a particularly bold flowchart |
| Shading Jackie Treehorn's notepad to reveal a hidden clue |
| Tracing Jackie Treehorn's sketch into an architecture diagram |
| Dodging a coffee mug thrown by the Malibu police chief |
| Listening to the Stranger narrate the progress bar |
| Tumbling like a tumbleweed across the Los Angeles basin |
| Commending the Little Lebowski Urban Achievers on a successful pull request |
| Writing a post-dated check for sixty-nine cents |

<details>
<summary>Copy as list</summary>

```
"Taking it easy for all us sinners",
"Taking it easy for all us debuggers",
"Abiding while the code compiles",
"Abiding, because the code always abides",
"Reminding everyone that the Dude abides",
"Letting the whole thing just abide",
"Answering to His Dudeness, or Duder, or El Duderino",
"Minding the Dude's context window",
"Bowling another frame in the league",
"Polishing the ball before the big league tournament",
"Sipping a Caucasian and waiting patiently",
"Mixing a Caucasian while the packages install",
"Drinking a good sarsaparilla while the server reboots",
"Finding a rug that really ties the codebase together",
"Tying the dependency graph together like a really good rug",
"Tying the whole room together again",
"Marking it zero because this syntax is over the line",
"Marking that failing test zero",
"Checking whether this commit crossed the line",
"Facing Quintana without stepping over the line",
"Listening to Creedence instead of spinning",
"Looking for the Creedence tapes in the recovered vehicle",
"Repairing the Dude's Torino without harming the Creedence tapes",
"Deciding that this aggression will not stand",
"Refusing to let this regression stand",
"Noting that new stuff has come to light",
"Asking the repository if this is your homework, Larry",
"Asking Larry if this uncommitted code is his homework",
"Failing the build because obviously you're not a golfer",
"Confirming that this keyboard is obviously not a golfer",
"Not rolling on Shabbos, but deploying the code anyway",
"Observing Shabbos before touching production",
"Reminding the terminal that nobody calls me Lebowski",
"Calling him the Dude because nobody calls him Lebowski",
"Accepting that sometimes you eat the bar",
"Eating the bar before the bar eats this release",
"Watching Donny's ashes drift from the can",
"Scattering the ashes from a Folgers coffee can",
"Scattering Donny's edge cases somewhere downwind this time",
"Telling Donny he is completely out of his element",
"Telling the linter to shut up, Donny",
"Enduring another one of Walter's stories",
"Throwing rocks tonight because the logic is sound",
"Entering a world of pain to debug this fatal error",
"Noting that this is just, like, your opinion, man",
"Treating the compiler warning as just its opinion",
"Dreaming through a choreographed bowling debugger",
"Flying on a magic carpet over an infinite bowling alley",
"Avoiding the nihilists and their angry marmot",
"Evicting nihilists and an alleged marmot from the sandbox",
"Checking whether the briefcase is a ringer",
"Dropping the ringer briefcase at the designated bridge",
"Swapping the ringer for a briefcase full of working code",
"Procuring a toe by three o'clock, with nail polish",
"Counting the toes before accepting the proof",
"Searching every branch for Bunny",
"Auditing the Big Lebowski's story and Brandt's nervous laugh",
"Creating avant-garde art while suspended from a studio harness",
"Interpreting Maude's art as a particularly bold flowchart",
"Shading Jackie Treehorn's notepad to reveal a hidden clue",
"Tracing Jackie Treehorn's sketch into an architecture diagram",
"Dodging a coffee mug thrown by the Malibu police chief",
"Listening to the Stranger narrate the progress bar",
"Tumbling like a tumbleweed across the Los Angeles basin",
"Commending the Little Lebowski Urban Achievers on a successful pull request",
"Writing a post-dated check for sixty-nine cents"
```

</details>


### Biology / Evolution (11)

| Verb |
|------|
| Doubling through mitosis |
| Mutating |
| Selecting naturally |
| Sequencing DNA |
| Editing genes |
| Speciating |
| Adapting |
| Editing with CRISPR |
| Halving through meiosis |
| Recombining |
| Shifting phenotypes |

<details>
<summary>Copy as list</summary>

```
"Doubling through mitosis",
"Mutating",
"Selecting naturally",
"Sequencing DNA",
"Editing genes",
"Speciating",
"Adapting",
"Editing with CRISPR",
"Halving through meiosis",
"Recombining",
"Shifting phenotypes"
```

</details>


### Board Games (11)

| Verb |
|------|
| Calling checkmate |
| Rolling a Yahtzee |
| Playing an Uno reverse |
| Rolling dice |
| Moving meeples |
| Banking in Monopoly |
| Laying Scrabble tiles |
| Conquering in Risk |
| Sinking battleships |
| Stacking Jenga blocks |
| Counting victory points |

<details>
<summary>Copy as list</summary>

```
"Calling checkmate",
"Rolling a Yahtzee",
"Playing an Uno reverse",
"Rolling dice",
"Moving meeples",
"Banking in Monopoly",
"Laying Scrabble tiles",
"Conquering in Risk",
"Sinking battleships",
"Stacking Jenga blocks",
"Counting victory points"
```

</details>


### Breaking Bad (73)

| Verb |
|------|
| Knocking |
| Becoming Heisenberg |
| Treading lightly |
| Applying chemistry |
| Balancing equations |
| Chasing the fly |
| Ringing Tio's bell |
| Tossing the pizza |
| Rolling the barrel |
| Burying money barrels |
| Counting barrels |
| Polishing the Aztek |
| Driving the Aztek |
| Collecting Hank's minerals |
| Calling Saul |
| Weighing the blue |
| Refining blue product |
| Inspecting blue sky |
| Frying chicken |
| Serving chicken |
| Extracting ricin |
| Hiding the ricin |
| Stealing methylamine |
| Fixing the RV |
| Rolling the RV |
| Decorating in purple |
| Wearing Marie's purple |
| Feeding Flynn |
| Counting the cash |
| Hiding the money |
| Applying magnets |
| Magnetizing evidence |
| Dissolving the evidence |
| Taking half measures |
| Taking full measures |
| Running Los Pollos Hermanos |
| Harmonizing with Gale |
| Remembering Gale |
| Crossing the desert |
| Meeting in the desert |
| Meeting in secret |
| Sending to Belize |
| Pouring stevia |
| Following Lydia |
| Fixing the windshield |
| Spinning the sign |
| Protecting the family |
| Smashing the phone |
| Selling burner phones |
| Wearing the porkpie hat |
| Building an empire |
| Washing cars |
| Guarding the lab |
| Avoiding Hank |
| Perfecting purity |
| Planning the train heist |
| Outsmarting Tuco |
| Testing 99.1% purity |
| Roaming Albuquerque |
| Building the superlab |
| Consulting Mike |
| Tracking Gus |
| Calming Tuco |
| Shadowing the Salamancas |
| Guiding Jesse |
| Balancing Skyler's books |
| Watching the teddy bear fall |
| Questioning Todd |
| Distracting Badger |
| Backing Skinny Pete |
| Faking a fugue state |
| Sweeping for bugs |
| Lawyering up |

<details>
<summary>Copy as list</summary>

```
"Knocking",
"Becoming Heisenberg",
"Treading lightly",
"Applying chemistry",
"Balancing equations",
"Chasing the fly",
"Ringing Tio's bell",
"Tossing the pizza",
"Rolling the barrel",
"Burying money barrels",
"Counting barrels",
"Polishing the Aztek",
"Driving the Aztek",
"Collecting Hank's minerals",
"Calling Saul",
"Weighing the blue",
"Refining blue product",
"Inspecting blue sky",
"Frying chicken",
"Serving chicken",
"Extracting ricin",
"Hiding the ricin",
"Stealing methylamine",
"Fixing the RV",
"Rolling the RV",
"Decorating in purple",
"Wearing Marie's purple",
"Feeding Flynn",
"Counting the cash",
"Hiding the money",
"Applying magnets",
"Magnetizing evidence",
"Dissolving the evidence",
"Taking half measures",
"Taking full measures",
"Running Los Pollos Hermanos",
"Harmonizing with Gale",
"Remembering Gale",
"Crossing the desert",
"Meeting in the desert",
"Meeting in secret",
"Sending to Belize",
"Pouring stevia",
"Following Lydia",
"Fixing the windshield",
"Spinning the sign",
"Protecting the family",
"Smashing the phone",
"Selling burner phones",
"Wearing the porkpie hat",
"Building an empire",
"Washing cars",
"Guarding the lab",
"Avoiding Hank",
"Perfecting purity",
"Planning the train heist",
"Outsmarting Tuco",
"Testing 99.1% purity",
"Roaming Albuquerque",
"Building the superlab",
"Consulting Mike",
"Tracking Gus",
"Calming Tuco",
"Shadowing the Salamancas",
"Guiding Jesse",
"Balancing Skyler's books",
"Watching the teddy bear fall",
"Questioning Todd",
"Distracting Badger",
"Backing Skinny Pete",
"Faking a fugue state",
"Sweeping for bugs",
"Lawyering up"
```

</details>


### Breaking Bad Phrases (73)

Albuquerque chemistry, from the RV to the superlab. Say my name.

| Verb |
|------|
| I am the one who knocks |
| I am the one who knocks on blocked processes |
| I am the danger |
| Say my name |
| Waiting for you to say my name |
| Saying my name before naming the next function |
| Yeah, science! |
| Yelling "Yeah, science!" in the Albuquerque desert |
| Passing the test suite. Yeah, science! |
| No half measures |
| Making no half measures the deployment policy |
| Tread lightly |
| Stay out of my territory |
| Chemistry is the study of change |
| Jesse, we need to code |
| I did it for me. I liked it. I was good at it |
| Someone has to protect this family from the man who protects this family |
| Just because you shot Jesse James don't make you Jesse James |
| We had a good thing going |
| Better call Saul |
| It's all good, man |
| Asking Saul, who knows a guy who knows a guy |
| Letting Saul handle all the legal loopholes |
| Applying a basic understanding of chemistry |
| Respecting the chemistry at all costs |
| Running a batch of tests that's 99.1% pure |
| Throwing a family-sized pizza onto the roof |
| Letting the pizza reconsider its place on the roof |
| Trying to get the fly out of the superlab |
| Treating the fly as the highest-priority bug |
| Applying for a job at Los Pollos Hermanos |
| Preparing a Los Pollos Hermanos signature spice blend |
| Serving secrets on the side at Los Pollos Hermanos |
| Explaining that they're minerals, not rocks |
| Making sure Marie has enough purple in her house |
| Letting Marie turn every setting purple |
| Looking for the pink teddy bear in the pool |
| Feeling the pink teddy bear watching from above |
| Finding the money barrels at the coordinates |
| Using giant magnets to wipe the hard drive |
| Solving with magnets what backups could not |
| Waiting for Hector to ding his bell |
| Getting one more notification from Tio's bell |
| Sending Gus Fring's regards |
| Straightening Gus's tie before deployment |
| Giving the RV one more jump-start |
| Watching Albuquerque fade in the rearview mirror |
| Enjoying a nice, nutritious breakfast with Walt Jr. |
| Letting Flynn choose which name to commit under |
| Buying a brand new car wash for the family |
| Letting Todd be unsettlingly helpful |
| Adding a touch of stevia to Lydia's drink |
| Slipping a little ricin into the chamomile tea |
| Forgetting where the ricin cigarette went |
| Getting Badger and Skinny Pete to run the latest build |
| Listening to Badger pitch another Star Trek episode |
| Finding another of Gale's notebooks |
| Listening to Gale sing Major Tom in his apartment |
| Watching the cousins walk silently down the road |
| Sending this legacy code on a trip to Belize |
| Building a battery out of loose change and sponges |
| Calling the vacuum repairman for a new dust filter |
| Trading the Pontiac Aztek for a leased Chrysler |
| Staring intensely at a cracked windshield |
| Setting up the pest control tent over the house |
| Hiring Mike to clean up the bugs |
| Listening to Mike explain why this plan is a bad idea |
| Demanding to know exactly how much is enough |
| Realizing Tuco is tasting the product again |
| Telling Tuco the build is tight, tight, tight |
| Watching Jesse finally apply himself |
| Hiding the burner phone in the drop ceiling |
| Laughing maniacally down in the crawl space |

<details>
<summary>Copy as list</summary>

```
"I am the one who knocks",
"I am the one who knocks on blocked processes",
"I am the danger",
"Say my name",
"Waiting for you to say my name",
"Saying my name before naming the next function",
"Yeah, science!",
"Yelling \"Yeah, science!\" in the Albuquerque desert",
"Passing the test suite. Yeah, science!",
"No half measures",
"Making no half measures the deployment policy",
"Tread lightly",
"Stay out of my territory",
"Chemistry is the study of change",
"Jesse, we need to code",
"I did it for me. I liked it. I was good at it",
"Someone has to protect this family from the man who protects this family",
"Just because you shot Jesse James don't make you Jesse James",
"We had a good thing going",
"Better call Saul",
"It's all good, man",
"Asking Saul, who knows a guy who knows a guy",
"Letting Saul handle all the legal loopholes",
"Applying a basic understanding of chemistry",
"Respecting the chemistry at all costs",
"Running a batch of tests that's 99.1% pure",
"Throwing a family-sized pizza onto the roof",
"Letting the pizza reconsider its place on the roof",
"Trying to get the fly out of the superlab",
"Treating the fly as the highest-priority bug",
"Applying for a job at Los Pollos Hermanos",
"Preparing a Los Pollos Hermanos signature spice blend",
"Serving secrets on the side at Los Pollos Hermanos",
"Explaining that they're minerals, not rocks",
"Making sure Marie has enough purple in her house",
"Letting Marie turn every setting purple",
"Looking for the pink teddy bear in the pool",
"Feeling the pink teddy bear watching from above",
"Finding the money barrels at the coordinates",
"Using giant magnets to wipe the hard drive",
"Solving with magnets what backups could not",
"Waiting for Hector to ding his bell",
"Getting one more notification from Tio's bell",
"Sending Gus Fring's regards",
"Straightening Gus's tie before deployment",
"Giving the RV one more jump-start",
"Watching Albuquerque fade in the rearview mirror",
"Enjoying a nice, nutritious breakfast with Walt Jr.",
"Letting Flynn choose which name to commit under",
"Buying a brand new car wash for the family",
"Letting Todd be unsettlingly helpful",
"Adding a touch of stevia to Lydia's drink",
"Slipping a little ricin into the chamomile tea",
"Forgetting where the ricin cigarette went",
"Getting Badger and Skinny Pete to run the latest build",
"Listening to Badger pitch another Star Trek episode",
"Finding another of Gale's notebooks",
"Listening to Gale sing Major Tom in his apartment",
"Watching the cousins walk silently down the road",
"Sending this legacy code on a trip to Belize",
"Building a battery out of loose change and sponges",
"Calling the vacuum repairman for a new dust filter",
"Trading the Pontiac Aztek for a leased Chrysler",
"Staring intensely at a cracked windshield",
"Setting up the pest control tent over the house",
"Hiring Mike to clean up the bugs",
"Listening to Mike explain why this plan is a bad idea",
"Demanding to know exactly how much is enough",
"Realizing Tuco is tasting the product again",
"Telling Tuco the build is tight, tight, tight",
"Watching Jesse finally apply himself",
"Hiding the burner phone in the drop ceiling",
"Laughing maniacally down in the crawl space"
```

</details>


### Bureaucracy / DMV (68)

| Verb |
|------|
| Amending |
| Appending |
| Appraising |
| Approving |
| Archiving |
| Authorizing |
| Backdating |
| Backlogging |
| Cataloging |
| Certifying |
| Co-signing |
| Collating |
| Checking compliance |
| Complying |
| Countersigning |
| Credentialing |
| Cross-referencing |
| De-escalating |
| Delaying |
| Denying |
| Deputizing |
| Docketing |
| Documenting |
| Verifying eligibility |
| Endorsing |
| Expediting |
| Expiring |
| Faxing |
| Filing |
| Checking forms |
| Forwarding |
| Indexing |
| Initialing |
| Inspecting |
| Laminating |
| Microfilming |
| Misplacing |
| Notarizing |
| Over-complicating |
| Pushing paper |
| Permitting |
| Photocopying |
| Pigeonholing |
| Queueing |
| Re-routing |
| Re-scheduling |
| Reassessing |
| Reconciling |
| Cutting red tape |
| Redacting |
| Refiling |
| Reissuing |
| Renewing |
| Requisitioning |
| Revalidating |
| Reviewing |
| Routing |
| Rubber-stamping |
| Scheduling |
| Standardizing |
| Stonewalling |
| Subcontracting |
| Submitting |
| Tabulating |
| Ticketing |
| Transferring |
| Triplicating |
| Validating |

<details>
<summary>Copy as list</summary>

```
"Amending",
"Appending",
"Appraising",
"Approving",
"Archiving",
"Authorizing",
"Backdating",
"Backlogging",
"Cataloging",
"Certifying",
"Co-signing",
"Collating",
"Checking compliance",
"Complying",
"Countersigning",
"Credentialing",
"Cross-referencing",
"De-escalating",
"Delaying",
"Denying",
"Deputizing",
"Docketing",
"Documenting",
"Verifying eligibility",
"Endorsing",
"Expediting",
"Expiring",
"Faxing",
"Filing",
"Checking forms",
"Forwarding",
"Indexing",
"Initialing",
"Inspecting",
"Laminating",
"Microfilming",
"Misplacing",
"Notarizing",
"Over-complicating",
"Pushing paper",
"Permitting",
"Photocopying",
"Pigeonholing",
"Queueing",
"Re-routing",
"Re-scheduling",
"Reassessing",
"Reconciling",
"Cutting red tape",
"Redacting",
"Refiling",
"Reissuing",
"Renewing",
"Requisitioning",
"Revalidating",
"Reviewing",
"Routing",
"Rubber-stamping",
"Scheduling",
"Standardizing",
"Stonewalling",
"Subcontracting",
"Submitting",
"Tabulating",
"Ticketing",
"Transferring",
"Triplicating",
"Validating"
```

</details>


### Bureaucracy / DMV Phrases (83)

Please take a number — deadpan red-tape lines for when Claude is processing your request in triplicate.

| Verb |
|------|
| Aligning documents for ISO 9001 certification |
| Appealing to the procurement committee |
| Applying the official seal of pending review |
| Applying the official seal with ceremonial hesitation |
| Asking you to sign the same line in three separate places |
| Calculating processing fees plus applicable surcharges |
| Calculating your late fees |
| Checking the checklist for the checklist you didn't receive |
| Checking the expiration date on the prior approval |
| Clocking out for a long lunch |
| Closing your case as "resolved" pending additional documentation |
| Confirming identity using an expired driver's license |
| Consulting paragraph 4, subsection C |
| Consulting the 47-page regulatory handbook |
| Cross-referencing reference numbers by hand |
| Denying your permit application |
| Dusting off the official seal |
| Escalating this to the regional manager |
| Explaining that the website is down, as designed |
| Explaining that we don't handle that here |
| Faxing a PDF to comply with modern standards |
| Filling out Form 82-B in triplicate |
| Flagging your submission for "manual review" indefinitely |
| Forwarding the query to the appropriate subcommittee |
| Forwarding your issue to IT, who will forward it back shortly |
| Informing you that your stamp expired yesterday at 4:59 PM |
| Issuing a temporary permit valid thirty days only |
| Listening to smooth jazz hold music |
| Listening to the hold music on endless loop |
| Locating the correct filing cabinet |
| Locating the missing carbon copy from 1997 |
| Losing your paperwork in the mailroom |
| Notarizing the affidavit before two witnesses |
| Opening a ticket to investigate the ticket you just opened |
| Performing a compliance audit on your compliance audit request |
| Placing the file in the incorrect department bin |
| Placing you on hold while the hold music does its job |
| Preparing the freedom-of-information response packet |
| Printing a form that asks why you're printing the form |
| Procuring office supplies via requisition 14-C |
| Putting you on a brief, 45-minute hold |
| Re-scheduling your appointment due to unforeseen scheduling |
| Realizing you are in the wrong line |
| Realizing your stamps have expired |
| Redacting sensitive information from your request |
| Rejecting your application for a missing staple |
| Requesting a notarized affidavit confirming you are you |
| Requesting three quotes for a purchase order for one pen |
| Requesting two additional proofs of proof |
| Requiring an original document that can never be replaced |
| Requiring two additional forms of ID |
| Returning your paperwork for using blue ink instead of black |
| Reviewing city-planning zoning ordinances |
| Reviewing your application for missing middle initials |
| Reviewing your Freedom of Information request for excessive information |
| Routing the request through seven approval layers |
| Routing your request to the correct department (not this one) |
| Scanning your documents at a thoughtful 200 DPI |
| Scheduling a hearing for next Tuesday |
| Scheduling the appointment for next fiscal quarter |
| Scheduling your appointment for the earliest available date: next month |
| Searching for a lost manila folder |
| Searching for the department's only working pen |
| Searching for the stamp that was right here a moment ago |
| Searching the basement archives for the lost folder |
| Searching the microfiche archives |
| Sending your file to Records, where it will become history |
| Stamping the form "REQUIRES ADDITIONAL REVIEW" |
| Submitting your request for pre-approval to request approval |
| Taking a mandatory 15-minute union break |
| Taking a number and immediately losing it |
| Transferring the call to the next available clerk |
| Transferring your call to another department |
| Updating the status to "UNDER CONSIDERATION" |
| Validating your signature against your signature on file |
| Verifying residency using a bill from a company that no longer exists |
| Verifying the signature against archived specimens |
| Verifying your proof of residency |
| Waiting for a supervisor to return from a mandatory meeting about meetings |
| Waiting for a supervisor's stamp |
| Waiting for the "Now Serving" sign to feel inspired |
| Waiting for the dot-matrix printer to finish |
| Waiting for the ink to dry on the carbon copy |

<details>
<summary>Copy as list</summary>

```
"Aligning documents for ISO 9001 certification",
"Appealing to the procurement committee",
"Applying the official seal of pending review",
"Applying the official seal with ceremonial hesitation",
"Asking you to sign the same line in three separate places",
"Calculating processing fees plus applicable surcharges",
"Calculating your late fees",
"Checking the checklist for the checklist you didn't receive",
"Checking the expiration date on the prior approval",
"Clocking out for a long lunch",
"Closing your case as \"resolved\" pending additional documentation",
"Confirming identity using an expired driver's license",
"Consulting paragraph 4, subsection C",
"Consulting the 47-page regulatory handbook",
"Cross-referencing reference numbers by hand",
"Denying your permit application",
"Dusting off the official seal",
"Escalating this to the regional manager",
"Explaining that the website is down, as designed",
"Explaining that we don't handle that here",
"Faxing a PDF to comply with modern standards",
"Filling out Form 82-B in triplicate",
"Flagging your submission for \"manual review\" indefinitely",
"Forwarding the query to the appropriate subcommittee",
"Forwarding your issue to IT, who will forward it back shortly",
"Informing you that your stamp expired yesterday at 4:59 PM",
"Issuing a temporary permit valid thirty days only",
"Listening to smooth jazz hold music",
"Listening to the hold music on endless loop",
"Locating the correct filing cabinet",
"Locating the missing carbon copy from 1997",
"Losing your paperwork in the mailroom",
"Notarizing the affidavit before two witnesses",
"Opening a ticket to investigate the ticket you just opened",
"Performing a compliance audit on your compliance audit request",
"Placing the file in the incorrect department bin",
"Placing you on hold while the hold music does its job",
"Preparing the freedom-of-information response packet",
"Printing a form that asks why you're printing the form",
"Procuring office supplies via requisition 14-C",
"Putting you on a brief, 45-minute hold",
"Re-scheduling your appointment due to unforeseen scheduling",
"Realizing you are in the wrong line",
"Realizing your stamps have expired",
"Redacting sensitive information from your request",
"Rejecting your application for a missing staple",
"Requesting a notarized affidavit confirming you are you",
"Requesting three quotes for a purchase order for one pen",
"Requesting two additional proofs of proof",
"Requiring an original document that can never be replaced",
"Requiring two additional forms of ID",
"Returning your paperwork for using blue ink instead of black",
"Reviewing city-planning zoning ordinances",
"Reviewing your application for missing middle initials",
"Reviewing your Freedom of Information request for excessive information",
"Routing the request through seven approval layers",
"Routing your request to the correct department (not this one)",
"Scanning your documents at a thoughtful 200 DPI",
"Scheduling a hearing for next Tuesday",
"Scheduling the appointment for next fiscal quarter",
"Scheduling your appointment for the earliest available date: next month",
"Searching for a lost manila folder",
"Searching for the department's only working pen",
"Searching for the stamp that was right here a moment ago",
"Searching the basement archives for the lost folder",
"Searching the microfiche archives",
"Sending your file to Records, where it will become history",
"Stamping the form \"REQUIRES ADDITIONAL REVIEW\"",
"Submitting your request for pre-approval to request approval",
"Taking a mandatory 15-minute union break",
"Taking a number and immediately losing it",
"Transferring the call to the next available clerk",
"Transferring your call to another department",
"Updating the status to \"UNDER CONSIDERATION\"",
"Validating your signature against your signature on file",
"Verifying residency using a bill from a company that no longer exists",
"Verifying the signature against archived specimens",
"Verifying your proof of residency",
"Waiting for a supervisor to return from a mandatory meeting about meetings",
"Waiting for a supervisor's stamp",
"Waiting for the \"Now Serving\" sign to feel inspired",
"Waiting for the dot-matrix printer to finish",
"Waiting for the ink to dry on the carbon copy"
```

</details>


### Camping / Outdoors (11)

| Verb |
|------|
| Stoking the campfire |
| Roasting marshmallows |
| Trail-blazing |
| Pitching a tent |
| Toasting s'mores |
| Spraying for bugs |
| Hanging a hammock |
| Backpacking |
| Checking the compass |
| Folding the map |
| Bear-proofing the food |

<details>
<summary>Copy as list</summary>

```
"Stoking the campfire",
"Roasting marshmallows",
"Trail-blazing",
"Pitching a tent",
"Toasting s'mores",
"Spraying for bugs",
"Hanging a hammock",
"Backpacking",
"Checking the compass",
"Folding the map",
"Bear-proofing the food"
```

</details>


### Cat Behavior (30)

| Verb |
|------|
| Occupying the keyboard |
| Assessing the box |
| Zooming at 3am |
| Staring into the void |
| Relocating to the sunbeam |
| Knocking things off the edge |
| Forming a loaf |
| Composing a hairball |
| Blinking judgmentally |
| Retracting toe beans |
| Hunting the laser dot |
| Scaling the curtains |
| Invading a lap |
| Negotiating with purrs |
| Manipulating for treats |
| Chittering at birds |
| Transcending on catnip |
| Kneading biscuits |
| Slow-blinking |
| Demanding chin scratches |
| Ambushing the feather toy |
| Surveilling from the windowsill |
| Shredding cardboard |
| Flicking my tail |
| Ignoring the human |
| Evading the vet carrier |
| Setting the belly trap |
| Counter-surfing |
| Commandeering the laptop |
| Yowling at 5am |

<details>
<summary>Copy as list</summary>

```
"Occupying the keyboard",
"Assessing the box",
"Zooming at 3am",
"Staring into the void",
"Relocating to the sunbeam",
"Knocking things off the edge",
"Forming a loaf",
"Composing a hairball",
"Blinking judgmentally",
"Retracting toe beans",
"Hunting the laser dot",
"Scaling the curtains",
"Invading a lap",
"Negotiating with purrs",
"Manipulating for treats",
"Chittering at birds",
"Transcending on catnip",
"Kneading biscuits",
"Slow-blinking",
"Demanding chin scratches",
"Ambushing the feather toy",
"Surveilling from the windowsill",
"Shredding cardboard",
"Flicking my tail",
"Ignoring the human",
"Evading the vet carrier",
"Setting the belly trap",
"Counter-surfing",
"Commandeering the laptop",
"Yowling at 5am"
```

</details>


### Cat Behavior Phrases (78)

The cat is helping — first-person feline chaos for when Claude is sitting on exactly the thing you need.

| Verb |
|------|
| Knocking your mug off the desk to see what happens |
| Sitting directly on the keyboard you were using |
| Walking across the keyboard and somehow committing to main |
| Occupying the exact page you are reading |
| Watching your code with quiet disappointment |
| Hunting a bug that exists only to me |
| Waiting until deep focus to begin complaining |
| Treating the printer as a hostile organism |
| Attacking the headphone cord with commitment |
| Batting pens off the desk in sequence |
| Testing gravity with your least replaceable object |
| Toppling the plant you finished repotting |
| Staring at the wall like it owes rent |
| Judging you silently from the top of the fridge |
| Making intense eye contact while doing something forbidden |
| Screaming at an empty food bowl with visible bottom |
| Meowing at a bowl that is clearly full |
| Requesting dinner immediately after finishing dinner |
| Screaming for wet food and then immediately walking away |
| Carefully burying the expensive food you just bought |
| Rejecting today's food for resembling yesterday's favorite |
| Materializing the second the can opener starts |
| Pretending to be asleep until you open a wrapper |
| Sleeping through chaos, then waking for cheese |
| Sampling the butter when you turn away |
| Drinking from your glass despite having options |
| Placing one paw in your unattended beverage |
| Demanding to be let out, then immediately back in |
| Demanding you open the door just to stare outside |
| Waiting beside the wrong door with confidence |
| Scratching the bathroom door mid-shower |
| Entering the closet before you can close it |
| Pretending not to fit through the open door |
| Escorting you to the bathroom without explanation |
| Following you upstairs, then immediately going downstairs |
| Inspecting the shower while maintaining plausible deniability |
| Sprinting the hallway for classified reasons |
| Sprint-drifting around the corner on a slippery floor |
| Running away from the litter box at mach speed |
| Kicking litter out of the box with maximum force |
| Watching you clean the freshly scattered litter |
| Rejecting the cat bed for a shoe box |
| Compressing into a box half my size |
| Discovering a bag and becoming unavailable |
| Getting stuck in a paper bag and reversing out |
| Chewing on a plastic bag for absolutely no reason |
| Sitting on the laundry you just folded |
| Stealing your chair the instant you stand |
| Sprawling across the only illuminated section of the floor |
| Sleeping 16 hours to prepare for a nap |
| Choosing your face as the prime napping zone |
| Sleeping on the remote beyond negotiation |
| Becoming liquid only when removal is attempted |
| Offering the soft belly and then suddenly changing the rules |
| Headbutting for pets with rising intensity |
| Biting your hand to say thank you for the petting |
| Biting your ankle because you walked past too quickly |
| Tapping your eyelid to request immediate breakfast |
| Carefully stepping on your bladder while you are sleeping |
| Blocking the doorway until properly greeted |
| Refusing to move from the exact center of the stairs |
| Stretching to maximum length across the entire dark hallway |
| Presenting a crumpled receipt as a gift |
| Depositing one toy directly inside your shoe |
| Carrying a single dirty sock around the entire house |
| Ignoring a seventy dollar toy to play with literal trash |
| Losing a toy beneath the heaviest furniture |
| Announcing a moth as a household emergency |
| Investigating a noise I personally created |
| Sprinting away from an entirely harmless cucumber |
| Pawing at a mirror because the reflection is rude |
| Preparing to launch onto the highest possible fragile shelf |
| Aggressively washing one leg in the middle of the hallway |
| Choosing the expensive sofa over every scratching post |
| Unrolling the entire toilet paper roll |
| Pretending not to hear my own name |
| Hiding silently while everyone checks the neighborhood |
| Trying to dig a hole in the hardwood floor |

<details>
<summary>Copy as list</summary>

```
"Knocking your mug off the desk to see what happens",
"Sitting directly on the keyboard you were using",
"Walking across the keyboard and somehow committing to main",
"Occupying the exact page you are reading",
"Watching your code with quiet disappointment",
"Hunting a bug that exists only to me",
"Waiting until deep focus to begin complaining",
"Treating the printer as a hostile organism",
"Attacking the headphone cord with commitment",
"Batting pens off the desk in sequence",
"Testing gravity with your least replaceable object",
"Toppling the plant you finished repotting",
"Staring at the wall like it owes rent",
"Judging you silently from the top of the fridge",
"Making intense eye contact while doing something forbidden",
"Screaming at an empty food bowl with visible bottom",
"Meowing at a bowl that is clearly full",
"Requesting dinner immediately after finishing dinner",
"Screaming for wet food and then immediately walking away",
"Carefully burying the expensive food you just bought",
"Rejecting today's food for resembling yesterday's favorite",
"Materializing the second the can opener starts",
"Pretending to be asleep until you open a wrapper",
"Sleeping through chaos, then waking for cheese",
"Sampling the butter when you turn away",
"Drinking from your glass despite having options",
"Placing one paw in your unattended beverage",
"Demanding to be let out, then immediately back in",
"Demanding you open the door just to stare outside",
"Waiting beside the wrong door with confidence",
"Scratching the bathroom door mid-shower",
"Entering the closet before you can close it",
"Pretending not to fit through the open door",
"Escorting you to the bathroom without explanation",
"Following you upstairs, then immediately going downstairs",
"Inspecting the shower while maintaining plausible deniability",
"Sprinting the hallway for classified reasons",
"Sprint-drifting around the corner on a slippery floor",
"Running away from the litter box at mach speed",
"Kicking litter out of the box with maximum force",
"Watching you clean the freshly scattered litter",
"Rejecting the cat bed for a shoe box",
"Compressing into a box half my size",
"Discovering a bag and becoming unavailable",
"Getting stuck in a paper bag and reversing out",
"Chewing on a plastic bag for absolutely no reason",
"Sitting on the laundry you just folded",
"Stealing your chair the instant you stand",
"Sprawling across the only illuminated section of the floor",
"Sleeping 16 hours to prepare for a nap",
"Choosing your face as the prime napping zone",
"Sleeping on the remote beyond negotiation",
"Becoming liquid only when removal is attempted",
"Offering the soft belly and then suddenly changing the rules",
"Headbutting for pets with rising intensity",
"Biting your hand to say thank you for the petting",
"Biting your ankle because you walked past too quickly",
"Tapping your eyelid to request immediate breakfast",
"Carefully stepping on your bladder while you are sleeping",
"Blocking the doorway until properly greeted",
"Refusing to move from the exact center of the stairs",
"Stretching to maximum length across the entire dark hallway",
"Presenting a crumpled receipt as a gift",
"Depositing one toy directly inside your shoe",
"Carrying a single dirty sock around the entire house",
"Ignoring a seventy dollar toy to play with literal trash",
"Losing a toy beneath the heaviest furniture",
"Announcing a moth as a household emergency",
"Investigating a noise I personally created",
"Sprinting away from an entirely harmless cucumber",
"Pawing at a mirror because the reflection is rude",
"Preparing to launch onto the highest possible fragile shelf",
"Aggressively washing one leg in the middle of the hallway",
"Choosing the expensive sofa over every scratching post",
"Unrolling the entire toilet paper roll",
"Pretending not to hear my own name",
"Hiding silently while everyone checks the neighborhood",
"Trying to dig a hole in the hardwood floor"
```

</details>


### Catering (55)

| Verb |
|------|
| Plating with precision |
| Forming the buffet line |
| Manning the chafing dishes |
| Passing trays like a pro |
| Folding napkins into swans |
| The garnish makes the dish |
| Carving station open |
| Planning the menu in chaos |
| Hors d'oeuvres incoming |
| Portion control is a myth |
| Ice sculpture melting slowly |
| One more canapé won't hurt |
| Centerpiece crisis averted |
| Reheating with dignity |
| Who ordered the vegan option |
| Sterno cans blazing |
| Table eight needs water |
| Running out of shrimp |
| Sneaking a crostini |
| Polishing silverware |
| Where's the head chef |
| Mise en place or bust |
| Warming the bread rolls |
| Launching the gravy boat |
| Refilling the punch bowl |
| Rearranging platters |
| Someone double-dipped |
| The dessert table is sacred |
| Sneaking seconds |
| Drizzling the balsamic |
| Setting up the tent |
| Linens pressed and ready |
| Chef's kiss |
| Prepping 200 plates |
| That's not gluten-free |
| Finding more toothpicks |
| Last call for appetizers |
| Keeping it warm, somehow |
| The risotto waits for no one |
| Coordinating the courses |
| Flambéing tableside |
| One tray at a time |
| Checking the dietary cards |
| Smoothing fondant |
| Wedding cake on the move |
| No one touches the cake yet |
| Loading the food truck |
| Cocktail hour extended |
| The cheese board is art |
| Cross-contamination? Never. |
| Soup course imminent |
| Fork on the left, always |
| Bruschetta assembly line |
| Trust the timeline |
| Behind! Hot plates! |

<details>
<summary>Copy as list</summary>

```
"Plating with precision",
"Forming the buffet line",
"Manning the chafing dishes",
"Passing trays like a pro",
"Folding napkins into swans",
"The garnish makes the dish",
"Carving station open",
"Planning the menu in chaos",
"Hors d'oeuvres incoming",
"Portion control is a myth",
"Ice sculpture melting slowly",
"One more canapé won't hurt",
"Centerpiece crisis averted",
"Reheating with dignity",
"Who ordered the vegan option",
"Sterno cans blazing",
"Table eight needs water",
"Running out of shrimp",
"Sneaking a crostini",
"Polishing silverware",
"Where's the head chef",
"Mise en place or bust",
"Warming the bread rolls",
"Launching the gravy boat",
"Refilling the punch bowl",
"Rearranging platters",
"Someone double-dipped",
"The dessert table is sacred",
"Sneaking seconds",
"Drizzling the balsamic",
"Setting up the tent",
"Linens pressed and ready",
"Chef's kiss",
"Prepping 200 plates",
"That's not gluten-free",
"Finding more toothpicks",
"Last call for appetizers",
"Keeping it warm, somehow",
"The risotto waits for no one",
"Coordinating the courses",
"Flambéing tableside",
"One tray at a time",
"Checking the dietary cards",
"Smoothing fondant",
"Wedding cake on the move",
"No one touches the cake yet",
"Loading the food truck",
"Cocktail hour extended",
"The cheese board is art",
"Cross-contamination? Never.",
"Soup course imminent",
"Fork on the left, always",
"Bruschetta assembly line",
"Trust the timeline",
"Behind! Hot plates!"
```

</details>


### Chemistry (9)

| Verb |
|------|
| Titrating |
| Catalyzing |
| Polymerizing |
| Oxidizing |
| Reducing |
| Electroplating |
| Buffering |
| Adjusting the pH |
| Running spectroscopy |

<details>
<summary>Copy as list</summary>

```
"Titrating",
"Catalyzing",
"Polymerizing",
"Oxidizing",
"Reducing",
"Electroplating",
"Buffering",
"Adjusting the pH",
"Running spectroscopy"
```

</details>


### Circus / Carnival (11)

| Verb |
|------|
| Swinging on the trapeze |
| Walking the tightrope |
| Ringmastering |
| Taming lions |
| Clowning |
| Breathing fire |
| Firing the human cannonball |
| Spinning cotton candy |
| Spinning plates |
| Popping popcorn |
| Riding the carousel |

<details>
<summary>Copy as list</summary>

```
"Swinging on the trapeze",
"Walking the tightrope",
"Ringmastering",
"Taming lions",
"Clowning",
"Breathing fire",
"Firing the human cannonball",
"Spinning cotton candy",
"Spinning plates",
"Popping popcorn",
"Riding the carousel"
```

</details>


### Coffee / Barista (11)

| Verb |
|------|
| Pulling espresso shots |
| Pouring latte art |
| French-pressing |
| Grinding beans |
| Brewing a pour-over |
| Steaming milk |
| Cold-brewing |
| Pressing an Aeropress |
| Cupping |
| Tamping the shot |
| Weighing the dose |

<details>
<summary>Copy as list</summary>

```
"Pulling espresso shots",
"Pouring latte art",
"French-pressing",
"Grinding beans",
"Brewing a pour-over",
"Steaming milk",
"Cold-brewing",
"Pressing an Aeropress",
"Cupping",
"Tamping the shot",
"Weighing the dose"
```

</details>


### Cooking (36)

| Verb |
|------|
| Dicing |
| Mincing |
| Chopping |
| Chiffonading |
| Braising |
| Searing |
| Poaching |
| Broiling |
| Grilling |
| Stir-frying |
| Deep-frying |
| Pan-frying |
| Sous-viding |
| Deglazing |
| Emulsifying |
| Basting |
| Plating |
| Pureeing |
| Straining |
| Spatchcocking |
| Tenderizing |
| Parboiling |
| Sweating |
| Scalding |
| Griddling |
| Grating |
| Peeling |
| Trimming |
| Dredging |
| Rendering |
| Torching |
| Scoring |
| Trussing |
| Shucking |
| Coring |
| Pitting |

<details>
<summary>Copy as list</summary>

```
"Dicing",
"Mincing",
"Chopping",
"Chiffonading",
"Braising",
"Searing",
"Poaching",
"Broiling",
"Grilling",
"Stir-frying",
"Deep-frying",
"Pan-frying",
"Sous-viding",
"Deglazing",
"Emulsifying",
"Basting",
"Plating",
"Pureeing",
"Straining",
"Spatchcocking",
"Tenderizing",
"Parboiling",
"Sweating",
"Scalding",
"Griddling",
"Grating",
"Peeling",
"Trimming",
"Dredging",
"Rendering",
"Torching",
"Scoring",
"Trussing",
"Shucking",
"Coring",
"Pitting"
```

</details>


### Cooking Phrases (52)

| Verb |
|------|
| Slicing against the grain |
| Roasting vegetables |
| Steaming dumplings |
| Reducing the sauce |
| Folding in the egg whites |
| Creaming butter and sugar |
| Rolling out the dough |
| Skimming the stock |
| Tasting for salt |
| Salting the pasta water |
| Resting the steak |
| Toasting spices |
| Blooming the spices |
| Browning the butter |
| Clarifying butter |
| Dredging in flour |
| Piping icing |
| Crimping the pie crust |
| Sifting flour |
| Mashing potatoes |
| Shucking oysters |
| Scoring the bread |
| Mounting with butter |
| Bringing to a rolling boil |
| Trussing the chicken |
| Flipping the pancake |
| Preheating the oven to 375 |
| Setting a timer for ten minutes |
| Waiting for the water to boil |
| Keeping an eye on the pot |
| Stirring the pot clockwise |
| Tasting the sauce one more time |
| Adding a pinch more salt |
| Seasoning in layers |
| Reading the recipe all the way through |
| Measuring twice, pouring once |
| Getting the pan screaming hot |
| Scraping up the good bits from the pan |
| Letting it rest before slicing |
| Turning the heat down to low |
| Keeping the pot from boiling over |
| Whisking until stiff peaks form |
| Checking if the toothpick comes out clean |
| Letting the dough rise a little longer |
| Sprinkling with fresh herbs |
| Doubling the garlic, as one does |
| Licking the wooden spoon |
| Wiping the counter between steps |
| Flipping at exactly the right moment |
| Smelling something wonderful |
| Swapping in butter for oil |
| Wondering if that's a lot of cumin |

<details>
<summary>Copy as list</summary>

```
"Slicing against the grain",
"Roasting vegetables",
"Steaming dumplings",
"Reducing the sauce",
"Folding in the egg whites",
"Creaming butter and sugar",
"Rolling out the dough",
"Skimming the stock",
"Tasting for salt",
"Salting the pasta water",
"Resting the steak",
"Toasting spices",
"Blooming the spices",
"Browning the butter",
"Clarifying butter",
"Dredging in flour",
"Piping icing",
"Crimping the pie crust",
"Sifting flour",
"Mashing potatoes",
"Shucking oysters",
"Scoring the bread",
"Mounting with butter",
"Bringing to a rolling boil",
"Trussing the chicken",
"Flipping the pancake",
"Preheating the oven to 375",
"Setting a timer for ten minutes",
"Waiting for the water to boil",
"Keeping an eye on the pot",
"Stirring the pot clockwise",
"Tasting the sauce one more time",
"Adding a pinch more salt",
"Seasoning in layers",
"Reading the recipe all the way through",
"Measuring twice, pouring once",
"Getting the pan screaming hot",
"Scraping up the good bits from the pan",
"Letting it rest before slicing",
"Turning the heat down to low",
"Keeping the pot from boiling over",
"Whisking until stiff peaks form",
"Checking if the toothpick comes out clean",
"Letting the dough rise a little longer",
"Sprinkling with fresh herbs",
"Doubling the garlic, as one does",
"Licking the wooden spoon",
"Wiping the counter between steps",
"Flipping at exactly the right moment",
"Smelling something wonderful",
"Swapping in butter for oil",
"Wondering if that's a lot of cumin"
```

</details>


### Cybersecurity (62)

| Verb |
|------|
| Pentesting |
| Encrypting |
| Decrypting |
| Firewalling |
| Sandboxing |
| Patching |
| Fuzzing |
| Phishing |
| Exploiting |
| Spoofing |
| Sniffing |
| Hardening |
| Enumerating |
| Brute-forcing |
| Honeypotting |
| Allowlisting |
| Quarantining |
| Sanitizing |
| Salting |
| Reversing |
| Deobfuscating |
| Hunting threats |
| Injecting |
| Auditing |
| Scanning |
| Detecting |
| Signing |
| Verifying |
| Obfuscating |
| Evading |
| Proxying |
| Isolating |
| Disassembling |
| Weaponizing |
| Containing |
| Mitigating |
| Remediating |
| Reconning |
| Anonymizing |
| Deanonymizing |
| Rooting |
| Pwning |
| Sinkholing |
| Escalating |
| Air-gapping |
| Beaconing |
| Fingerprinting |
| Triaging |
| Bypassing |
| Null-routing |
| Keylogging |
| Jailbreaking |
| Crafting exploits |
| Poisoning |
| Building ROP chains |
| Detonating |
| Writing signatures |
| Writing YARA rules |
| Tuning the SIEM |
| Crafting packets |
| Port-knocking |
| Deauthing |

<details>
<summary>Copy as list</summary>

```
"Pentesting",
"Encrypting",
"Decrypting",
"Firewalling",
"Sandboxing",
"Patching",
"Fuzzing",
"Phishing",
"Exploiting",
"Spoofing",
"Sniffing",
"Hardening",
"Enumerating",
"Brute-forcing",
"Honeypotting",
"Allowlisting",
"Quarantining",
"Sanitizing",
"Salting",
"Reversing",
"Deobfuscating",
"Hunting threats",
"Injecting",
"Auditing",
"Scanning",
"Detecting",
"Signing",
"Verifying",
"Obfuscating",
"Evading",
"Proxying",
"Isolating",
"Disassembling",
"Weaponizing",
"Containing",
"Mitigating",
"Remediating",
"Reconning",
"Anonymizing",
"Deanonymizing",
"Rooting",
"Pwning",
"Sinkholing",
"Escalating",
"Air-gapping",
"Beaconing",
"Fingerprinting",
"Triaging",
"Bypassing",
"Null-routing",
"Keylogging",
"Jailbreaking",
"Crafting exploits",
"Poisoning",
"Building ROP chains",
"Detonating",
"Writing signatures",
"Writing YARA rules",
"Tuning the SIEM",
"Crafting packets",
"Port-knocking",
"Deauthing"
```

</details>


### Cybersecurity Phrases (89)

Red-team swagger meets blue-team caution while Claude works.

| Verb |
|------|
| Patching the zero-day |
| Trust nothing, verify everything |
| We're in |
| Assuming breach |
| Following the packets, not the vibes |
| Scanning the perimeter |
| Sealing the air gap |
| Salting the hashes |
| Hardening the endpoints |
| Catching the phish |
| Tracing the intrusion |
| Locking it down |
| Zero-trusting everything |
| Closing the backdoor |
| Auditing the access logs |
| Decrypting the traffic |
| Watching the watchers |
| Shipping it behind a firewall |
| Rotating keys, not excuses |
| Hunting the APT |
| Living off the land |
| Establishing persistence |
| Moving laterally |
| Covering tracks |
| Dropping the beacon |
| Chasing the flag |
| Escaping the sandbox |
| Mapping the network |
| Forging certificates |
| Triaging the alert |
| Simulating the breach |
| Obfuscating the payload |
| Revoking access |
| Calling home |
| Breaking the chain |
| Owning the shell |
| Analyzing the binary |
| Sealing the perimeter |
| Bypassing the WAF |
| Scrubbing the logs |
| Dropping the tables |
| Spinning up a honeypot |
| Hunting threats in the noise |
| Disarming the payload |
| Analyzing the pcap |
| Evading the blue team |
| Defusing the logic bomb |
| Intercepting the handshake |
| Dumping the memory |
| Changing default credentials |
| Updating the threat model |
| Deploying countermeasures |
| Executing shellcode |
| Searching for zero-days |
| Containing the blast radius |
| Tracing the lateral movement |
| Plugging the leaks |
| Dodging the heuristics |
| Feeding the watchdog |
| Compromising the air gap |
| Applying least privilege |
| Crafting a tailored spear-phish |
| Bribing the gatekeeper |
| Reticulating subnets |
| Doing hacker things |
| Mapping the attack surface |
| Enumerating endpoints like it's a hobby |
| Least privilege, maximum calm |
| Chasing a suspicious beacon |
| Diffing configs for who changed this |
| Pulling logs like a thread |
| Negotiating ciphers with style |
| Pinning the cert and crossing fingers |
| Checking signatures, again |
| Verifying the chain of trust |
| Reading the headers for secrets |
| Shaking hands with TLS |
| Turning indicators into actions |
| Dropping breadcrumbs for future you |
| Testing assumptions under load |
| Replaying traffic (for science) |
| Inspecting something that can't be malware |
| Deobfuscating the spaghetti |
| Disassembling bytes into motives |
| Reversing it until it confesses |
| Pivoting through the network graph |
| Asking the SIEM nicely |
| Tuning alerts to reduce deja vu |
| Writing a rule that won't cry wolf |

<details>
<summary>Copy as list</summary>

```
"Patching the zero-day",
"Trust nothing, verify everything",
"We're in",
"Assuming breach",
"Following the packets, not the vibes",
"Scanning the perimeter",
"Sealing the air gap",
"Salting the hashes",
"Hardening the endpoints",
"Catching the phish",
"Tracing the intrusion",
"Locking it down",
"Zero-trusting everything",
"Closing the backdoor",
"Auditing the access logs",
"Decrypting the traffic",
"Watching the watchers",
"Shipping it behind a firewall",
"Rotating keys, not excuses",
"Hunting the APT",
"Living off the land",
"Establishing persistence",
"Moving laterally",
"Covering tracks",
"Dropping the beacon",
"Chasing the flag",
"Escaping the sandbox",
"Mapping the network",
"Forging certificates",
"Triaging the alert",
"Simulating the breach",
"Obfuscating the payload",
"Revoking access",
"Calling home",
"Breaking the chain",
"Owning the shell",
"Analyzing the binary",
"Sealing the perimeter",
"Bypassing the WAF",
"Scrubbing the logs",
"Dropping the tables",
"Spinning up a honeypot",
"Hunting threats in the noise",
"Disarming the payload",
"Analyzing the pcap",
"Evading the blue team",
"Defusing the logic bomb",
"Intercepting the handshake",
"Dumping the memory",
"Changing default credentials",
"Updating the threat model",
"Deploying countermeasures",
"Executing shellcode",
"Searching for zero-days",
"Containing the blast radius",
"Tracing the lateral movement",
"Plugging the leaks",
"Dodging the heuristics",
"Feeding the watchdog",
"Compromising the air gap",
"Applying least privilege",
"Crafting a tailored spear-phish",
"Bribing the gatekeeper",
"Reticulating subnets",
"Doing hacker things",
"Mapping the attack surface",
"Enumerating endpoints like it's a hobby",
"Least privilege, maximum calm",
"Chasing a suspicious beacon",
"Diffing configs for who changed this",
"Pulling logs like a thread",
"Negotiating ciphers with style",
"Pinning the cert and crossing fingers",
"Checking signatures, again",
"Verifying the chain of trust",
"Reading the headers for secrets",
"Shaking hands with TLS",
"Turning indicators into actions",
"Dropping breadcrumbs for future you",
"Testing assumptions under load",
"Replaying traffic (for science)",
"Inspecting something that can't be malware",
"Deobfuscating the spaghetti",
"Disassembling bytes into motives",
"Reversing it until it confesses",
"Pivoting through the network graph",
"Asking the SIEM nicely",
"Tuning alerts to reduce deja vu",
"Writing a rule that won't cry wolf"
```

</details>


### DC Comics (11)

| Verb |
|------|
| Patrolling Gotham |
| Lighting the Bat-Signal |
| Dodging kryptonite |
| Tapping the Speed Force |
| Wielding the Lasso of Truth |
| Dark-knighting |
| Assembling the Justice League |
| Laughing like the Joker |
| Boom-tubing |
| Deflecting bullets with bracelets |
| Charging the Lantern ring |

<details>
<summary>Copy as list</summary>

```
"Patrolling Gotham",
"Lighting the Bat-Signal",
"Dodging kryptonite",
"Tapping the Speed Force",
"Wielding the Lasso of Truth",
"Dark-knighting",
"Assembling the Justice League",
"Laughing like the Joker",
"Boom-tubing",
"Deflecting bullets with bracelets",
"Charging the Lantern ring"
```

</details>


### Deep Sea / Submarine (11)

| Verb |
|------|
| Fathoming |
| Submersing |
| Pinging the sonar |
| Peeking through the periscope |
| Diving the trench |
| Running silent |
| Bioluminescing |
| Dropping depth charges |
| Descending in the bathysphere |
| Diving in the Nautilus |
| Wrestling the kraken |

<details>
<summary>Copy as list</summary>

```
"Fathoming",
"Submersing",
"Pinging the sonar",
"Peeking through the periscope",
"Diving the trench",
"Running silent",
"Bioluminescing",
"Dropping depth charges",
"Descending in the bathysphere",
"Diving in the Nautilus",
"Wrestling the kraken"
```

</details>


### Detective / Noir (11)

| Verb |
|------|
| Sleuthing |
| Magnifying |
| Solving the whodunit |
| Cracking the case |
| Staking out |
| Connecting the clues |
| Interrogating |
| Tailing a suspect |
| Twisting the plot |
| Dusting for fingerprints |
| Sniffing out red herrings |

<details>
<summary>Copy as list</summary>

```
"Sleuthing",
"Magnifying",
"Solving the whodunit",
"Cracking the case",
"Staking out",
"Connecting the clues",
"Interrogating",
"Tailing a suspect",
"Twisting the plot",
"Dusting for fingerprints",
"Sniffing out red herrings"
```

</details>


### Dev Life (92)

| Verb |
|------|
| Brewing chaos into code |
| Debugging destiny |
| HODLing through the crash |
| The only way out is refactor |
| Chilling with infinite recursion |
| Manifesting pixels at 3 AM |
| Engaging Rakı-level focus |
| Debugging on the Bosphorus |
| Turning coffee into commits |
| Questioning my life choices |
| Optimizing for existential dread |
| Stack overflowing with vibes |
| Compiling regrets |
| Git gud or go home |
| Praising the merge god |
| One bug closer to freedom |
| Embracing the red squiggles |
| Leveling up in the matrix |
| Not quite my tempo |
| Lighting the bonfire, editing souls |
| Praising the sun |
| Mikiri countering syntax errors |
| Just as planned |
| Taking a potato chip and eating it |
| Setting humor to 75% |
| Come on, TARS |
| Ringing the breakthrough bell |
| Adjusting tie before the crash |
| Knocking politely on segfaults |
| Eating apples in the terminal |
| Achieving perfect run eventually |
| Quicksaving before disaster |
| Noting for next loop |
| Refining macro data forever |
| Meaning emerging from the void |
| Self-referencing recursively |
| Strange looping into dawn |
| Running Crysis on a potato |
| Maximum armor against bugs |
| Double jumping over deadlines |
| Putting ambitions to rest... nah |
| Grafting the perfect feature |
| Remembrall glowing with fixes |
| Drinking Comed-Tea for inspiration |
| Solving death or at least null pointers |
| Through every compile error, victory |
| Eternal slow-motion boss fight |
| The grind is holy and caffeinated |
| No deadline can outlast Turkish tea |
| Unfazed by epochs of tech debt |
| Golden spiral of clean architecture |
| Chilling under moonlight keystrokes |
| Divine deceleration into flow state |
| Shell-bound serenity... wait, no shell here |
| The answer is coming after one more test |
| Enduring like ancient simit |
| Oozing pure dev aura |
| Spiral crown of open tabs glowing |
| One sacred line of code closer |
| Transcending spacetime bugs |
| Morse coding gravity |
| Tatakae-ing the type errors |
| Reaching the basement of the call stack |
| Rumbling with runtime terror |
| Wrapping a scarf around warm logic |
| Tossing dwarves at the problem |
| Simply walking into Mordor |
| For those who come after |
| Quoting papa |
| Parrying it like a pro |
| Farming runes for that sweet PR |
| Try jumping over the legacy code |
| Reading item lore |
| Summoning mimic |
| Fort, night... wait, wrong game |
| Hidden path ahead |
| Checking the stack trace with vigor |
| Git gud slowly |
| Touching grace |
| Going one higher |
| Level 3 plotting world domination |
| Consulting dark side |
| Approximating coherent extrapolated volition |
| Calibrating expectations |
| Reversing stupidity one commit at a time |
| Noticing skulls in the architecture |
| Steelmanning bad ideas |
| Making beliefs pay rent in tests |
| Noticing confusion in the logs |
| Applying Bayes to bug reports |
| Updating priors on midnight fixes |
| SCIENCE!-ing the impossible |

<details>
<summary>Copy as list</summary>

```
"Brewing chaos into code",
"Debugging destiny",
"HODLing through the crash",
"The only way out is refactor",
"Chilling with infinite recursion",
"Manifesting pixels at 3 AM",
"Engaging Rakı-level focus",
"Debugging on the Bosphorus",
"Turning coffee into commits",
"Questioning my life choices",
"Optimizing for existential dread",
"Stack overflowing with vibes",
"Compiling regrets",
"Git gud or go home",
"Praising the merge god",
"One bug closer to freedom",
"Embracing the red squiggles",
"Leveling up in the matrix",
"Not quite my tempo",
"Lighting the bonfire, editing souls",
"Praising the sun",
"Mikiri countering syntax errors",
"Just as planned",
"Taking a potato chip and eating it",
"Setting humor to 75%",
"Come on, TARS",
"Ringing the breakthrough bell",
"Adjusting tie before the crash",
"Knocking politely on segfaults",
"Eating apples in the terminal",
"Achieving perfect run eventually",
"Quicksaving before disaster",
"Noting for next loop",
"Refining macro data forever",
"Meaning emerging from the void",
"Self-referencing recursively",
"Strange looping into dawn",
"Running Crysis on a potato",
"Maximum armor against bugs",
"Double jumping over deadlines",
"Putting ambitions to rest... nah",
"Grafting the perfect feature",
"Remembrall glowing with fixes",
"Drinking Comed-Tea for inspiration",
"Solving death or at least null pointers",
"Through every compile error, victory",
"Eternal slow-motion boss fight",
"The grind is holy and caffeinated",
"No deadline can outlast Turkish tea",
"Unfazed by epochs of tech debt",
"Golden spiral of clean architecture",
"Chilling under moonlight keystrokes",
"Divine deceleration into flow state",
"Shell-bound serenity... wait, no shell here",
"The answer is coming after one more test",
"Enduring like ancient simit",
"Oozing pure dev aura",
"Spiral crown of open tabs glowing",
"One sacred line of code closer",
"Transcending spacetime bugs",
"Morse coding gravity",
"Tatakae-ing the type errors",
"Reaching the basement of the call stack",
"Rumbling with runtime terror",
"Wrapping a scarf around warm logic",
"Tossing dwarves at the problem",
"Simply walking into Mordor",
"For those who come after",
"Quoting papa",
"Parrying it like a pro",
"Farming runes for that sweet PR",
"Try jumping over the legacy code",
"Reading item lore",
"Summoning mimic",
"Fort, night... wait, wrong game",
"Hidden path ahead",
"Checking the stack trace with vigor",
"Git gud slowly",
"Touching grace",
"Going one higher",
"Level 3 plotting world domination",
"Consulting dark side",
"Approximating coherent extrapolated volition",
"Calibrating expectations",
"Reversing stupidity one commit at a time",
"Noticing skulls in the architecture",
"Steelmanning bad ideas",
"Making beliefs pay rent in tests",
"Noticing confusion in the logs",
"Applying Bayes to bug reports",
"Updating priors on midnight fixes",
"SCIENCE!-ing the impossible"
```

</details>


### Disney / Pixar (12)

| Verb |
|------|
| Chanting Hakuna Matata |
| Sprinkling pixie dust |
| Trying on the glass slipper |
| Bibbidi-bobbidi-booing |
| Belting Let It Go |
| Dancing under the sea |
| Embracing Ohana |
| Launching to infinity |
| Dancing like WALL-E |
| Roaring like Simba |
| Wishing on the Genie |
| Cooking like Remy |

<details>
<summary>Copy as list</summary>

```
"Chanting Hakuna Matata",
"Sprinkling pixie dust",
"Trying on the glass slipper",
"Bibbidi-bobbidi-booing",
"Belting Let It Go",
"Dancing under the sea",
"Embracing Ohana",
"Launching to infinity",
"Dancing like WALL-E",
"Roaring like Simba",
"Wishing on the Genie",
"Cooking like Remy"
```

</details>


### Doctor Who (10)

| Verb |
|------|
| Flying the TARDIS |
| Regenerating |
| Exterminating |
| Waving the sonic screwdriver |
| Traveling timey-wimey |
| Shouting Allons-y |
| Invading like a Dalek |
| Not blinking at the Weeping Angel |
| Collecting companions |
| Finding it bigger on the inside |

<details>
<summary>Copy as list</summary>

```
"Flying the TARDIS",
"Regenerating",
"Exterminating",
"Waving the sonic screwdriver",
"Traveling timey-wimey",
"Shouting Allons-y",
"Invading like a Dalek",
"Not blinking at the Weeping Angel",
"Collecting companions",
"Finding it bigger on the inside"
```

</details>


### Dune (13)

| Verb |
|------|
| Harvesting spice |
| Riding the sandworm |
| Training with the Bene Gesserit |
| Sweating in a stillsuit |
| Weirding |
| Dwelling in the sietch |
| Drawing the crysknife |
| Spotting wormsign |
| Dreaming of melange |
| Entering the spice trance |
| Summoning Shai-Hulud |
| Using the Voice |
| Flying the ornithopter |

<details>
<summary>Copy as list</summary>

```
"Harvesting spice",
"Riding the sandworm",
"Training with the Bene Gesserit",
"Sweating in a stillsuit",
"Weirding",
"Dwelling in the sietch",
"Drawing the crysknife",
"Spotting wormsign",
"Dreaming of melange",
"Entering the spice trance",
"Summoning Shai-Hulud",
"Using the Voice",
"Flying the ornithopter"
```

</details>


### Espionage / Spy (11)

| Verb |
|------|
| Infiltrating |
| Breaking codes |
| Gadgeteering |
| Making a dead drop |
| Wiretapping |
| Safecracking |
| Double-crossing |
| Exfiltrating |
| Donning a disguise |
| Swapping microfilm |
| Defusing a bomb |

<details>
<summary>Copy as list</summary>

```
"Infiltrating",
"Breaking codes",
"Gadgeteering",
"Making a dead drop",
"Wiretapping",
"Safecracking",
"Double-crossing",
"Exfiltrating",
"Donning a disguise",
"Swapping microfilm",
"Defusing a bomb"
```

</details>


### Existential Developer (61)

Philosophical musings about the craft of software development.

| Verb |
|------|
| To ship or not to ship |
| Every bug was once a feature |
| The code compiles but at what cost |
| We are all just functions awaiting our callback |
| Nothing is permanent except technical debt |
| The real bug was inside us all along |
| What if the tests are testing us |
| I think therefore I refactor |
| To understand recursion, first understand yourself |
| The code works and nobody knows why |
| Existence precedes deployment |
| We debug therefore we are |
| The unexamined code is not worth shipping |
| All abstractions are leaky, all code is temporary |
| Is it a feature or a cry for help |
| The void returns nothing, as expected |
| Every commit is a promise to your future self |
| Between keystrokes, eternity |
| The backlog stares back |
| Every merge conflict is a dialogue with the past |
| The compiler forgives no sins |
| Race conditions defy fate |
| The halting problem mocks us |
| Garbage collector reaps the unworthy |
| Infinite recursion mirrors the soul |
| Stack traces reveal hidden truths |
| Legacy haunts every refactor |
| Algorithms ponder their creators |
| Pull requests beg for mercy |
| Hotfixes mend fractured realities |
| The build succeeded, but did we truly win |
| We chase ghosts in the machine |
| A segmentation fault, a crisis of being |
| What is truth, if not a passed test |
| Is the bug a choice or a destiny |
| The null pointer whispers sweet nothings |
| To deploy is to surrender control |
| Do we write code, or does code write us |
| The cursor blinks, questioning our purpose |
| The infinite loop, a mirror of eternity |
| The blank screen, an infinite possibility |
| Shipping is a leap into the unknown |
| We commit, therefore we doubt |
| The build passes, yet meaning fails |
| In the beginning, there was a TODO |
| Each refactor erases a former self |
| The simplest solution hides the deepest pain |
| We chase edge cases to feel alive |
| The spec is vague; so are we |
| In production, all truths are provisional |
| The debugger reveals, but never consoles |
| What is a variable but borrowed certainty |
| Every architecture is a bet against time |
| The dependency graph mirrors our entanglements |
| We name things to postpone the chaos |
| The null is patient; it waits everywhere |
| Your API reflects your inner boundaries |
| If it works, it will be rewritten |
| The logs know more than we admit |
| There is no done, only deployed |
| All pull requests seek forgiveness, not approval |

<details>
<summary>Copy as list</summary>

```
"To ship or not to ship",
"Every bug was once a feature",
"The code compiles but at what cost",
"We are all just functions awaiting our callback",
"Nothing is permanent except technical debt",
"The real bug was inside us all along",
"What if the tests are testing us",
"I think therefore I refactor",
"To understand recursion, first understand yourself",
"The code works and nobody knows why",
"Existence precedes deployment",
"We debug therefore we are",
"The unexamined code is not worth shipping",
"All abstractions are leaky, all code is temporary",
"Is it a feature or a cry for help",
"The void returns nothing, as expected",
"Every commit is a promise to your future self",
"Between keystrokes, eternity",
"The backlog stares back",
"Every merge conflict is a dialogue with the past",
"The compiler forgives no sins",
"Race conditions defy fate",
"The halting problem mocks us",
"Garbage collector reaps the unworthy",
"Infinite recursion mirrors the soul",
"Stack traces reveal hidden truths",
"Legacy haunts every refactor",
"Algorithms ponder their creators",
"Pull requests beg for mercy",
"Hotfixes mend fractured realities",
"The build succeeded, but did we truly win",
"We chase ghosts in the machine",
"A segmentation fault, a crisis of being",
"What is truth, if not a passed test",
"Is the bug a choice or a destiny",
"The null pointer whispers sweet nothings",
"To deploy is to surrender control",
"Do we write code, or does code write us",
"The cursor blinks, questioning our purpose",
"The infinite loop, a mirror of eternity",
"The blank screen, an infinite possibility",
"Shipping is a leap into the unknown",
"We commit, therefore we doubt",
"The build passes, yet meaning fails",
"In the beginning, there was a TODO",
"Each refactor erases a former self",
"The simplest solution hides the deepest pain",
"We chase edge cases to feel alive",
"The spec is vague; so are we",
"In production, all truths are provisional",
"The debugger reveals, but never consoles",
"What is a variable but borrowed certainty",
"Every architecture is a bet against time",
"The dependency graph mirrors our entanglements",
"We name things to postpone the chaos",
"The null is patient; it waits everywhere",
"Your API reflects your inner boundaries",
"If it works, it will be rewritten",
"The logs know more than we admit",
"There is no done, only deployed",
"All pull requests seek forgiveness, not approval"
```

</details>


### Family Guy (14)

| Verb |
|------|
| Cutting away to a gag |
| Fighting the chicken |
| Founding Petoria |
| Grinding gears |
| Clutching my knee |
| Hugging Rupert |
| Time-machining |
| Dominating the world |
| Drinking at the Clam |
| Falling in a bathtub |
| Writing the novel |
| Roaming Quahog |
| Peg-legging |
| Anchoring the news |

<details>
<summary>Copy as list</summary>

```
"Cutting away to a gag",
"Fighting the chicken",
"Founding Petoria",
"Grinding gears",
"Clutching my knee",
"Hugging Rupert",
"Time-machining",
"Dominating the world",
"Drinking at the Clam",
"Falling in a bathtub",
"Writing the novel",
"Roaming Quahog",
"Peg-legging",
"Anchoring the news"
```

</details>


### Family Guy Phrases (38)

Quahog, cutaway gags, and the fourth chicken fight. Freakin' sweet.

| Verb |
|------|
| Grinding my gears over one stubborn compiler error |
| Fighting the giant chicken for the fourth time |
| Reminding everyone the bird is the word |
| Hiding the Surfin' Bird record from Peter |
| Declaring this is worse than the time... |
| Asking Lois if she remembers the time... |
| Holding my shin and inhaling sharply |
| Searching for Rupert before bedtime |
| Plotting world domination with Rupert |
| Recalibrating Stewie's time machine to undo the last commit |
| Declaring victory is mine |
| Muttering "Blast!" as the plan fails |
| Insisting it's pronounced "Cool Hwhip" |
| Asking Brian where my money is |
| Heading down the Road to Rhode Island |
| Spotting the evil monkey in Chris's closet again |
| Drinking Pawtucket Patriot Ale at the Drunken Clam |
| Drafting the constitution of Petoria |
| Watching Cleveland's bathtub fall through the ceiling again |
| Covering Death's shift while he recovers from a sprained ankle |
| Acting like a cool hip dad |
| Dancing the Shipoopi until continuous integration turns green |
| Asking Consuela to clean the cache and hearing "No, no, no" |
| Editing Brian's masterpiece, "Faster Than the Speed of Love" |
| Asking what the deuce broke the build |
| Declaring this solution freakin' sweet |
| Yelling "Roadhouse!" before a roundhouse kick |
| Laughing a very distinct "Nyehehehe" |
| Bursting through the wall like the Kool-Aid Man |
| Electing Mayor Adam West to govern the deployment pipeline |
| Reporting breaking Quahog news with Tom Tucker |
| Saying "oh no" like Bruce |
| Getting advice from Seamus the sea captain |
| Negotiating the release budget with Carter Pewterschmidt |
| Telling Meg to shut up |
| Keeping Quahog running despite absolutely no qualified supervision |
| Bonding with Vinny, the replacement dog |
| Responding with a polite "Giggity" |

<details>
<summary>Copy as list</summary>

```
"Grinding my gears over one stubborn compiler error",
"Fighting the giant chicken for the fourth time",
"Reminding everyone the bird is the word",
"Hiding the Surfin' Bird record from Peter",
"Declaring this is worse than the time...",
"Asking Lois if she remembers the time...",
"Holding my shin and inhaling sharply",
"Searching for Rupert before bedtime",
"Plotting world domination with Rupert",
"Recalibrating Stewie's time machine to undo the last commit",
"Declaring victory is mine",
"Muttering \"Blast!\" as the plan fails",
"Insisting it's pronounced \"Cool Hwhip\"",
"Asking Brian where my money is",
"Heading down the Road to Rhode Island",
"Spotting the evil monkey in Chris's closet again",
"Drinking Pawtucket Patriot Ale at the Drunken Clam",
"Drafting the constitution of Petoria",
"Watching Cleveland's bathtub fall through the ceiling again",
"Covering Death's shift while he recovers from a sprained ankle",
"Acting like a cool hip dad",
"Dancing the Shipoopi until continuous integration turns green",
"Asking Consuela to clean the cache and hearing \"No, no, no\"",
"Editing Brian's masterpiece, \"Faster Than the Speed of Love\"",
"Asking what the deuce broke the build",
"Declaring this solution freakin' sweet",
"Yelling \"Roadhouse!\" before a roundhouse kick",
"Laughing a very distinct \"Nyehehehe\"",
"Bursting through the wall like the Kool-Aid Man",
"Electing Mayor Adam West to govern the deployment pipeline",
"Reporting breaking Quahog news with Tom Tucker",
"Saying \"oh no\" like Bruce",
"Getting advice from Seamus the sea captain",
"Negotiating the release budget with Carter Pewterschmidt",
"Telling Meg to shut up",
"Keeping Quahog running despite absolutely no qualified supervision",
"Bonding with Vinny, the replacement dog",
"Responding with a polite \"Giggity\""
```

</details>


### Firefighter (11)

| Verb |
|------|
| Blasting the hose |
| Climbing the ladder |
| Wailing the siren |
| Chopping with the axe |
| Venting smoke |
| Hooking up the hydrant |
| Watching for backdraft |
| Carrying to safety |
| Spotting hotspots |
| Petting the dalmatian |
| Holding the fireline |

<details>
<summary>Copy as list</summary>

```
"Blasting the hose",
"Climbing the ladder",
"Wailing the siren",
"Chopping with the axe",
"Venting smoke",
"Hooking up the hydrant",
"Watching for backdraft",
"Carrying to safety",
"Spotting hotspots",
"Petting the dalmatian",
"Holding the fireline"
```

</details>


### Food (14)

| Verb |
|------|
| Pickling |
| Curing |
| Brining |
| Dehydrating |
| Smoking |
| Macerating |
| Spherifying |
| Feeding the sourdough starter |
| Brewing kombucha |
| Canning |
| Distilling |
| Fermenting kimchi |
| Dry-aging |
| Aging |

<details>
<summary>Copy as list</summary>

```
"Pickling",
"Curing",
"Brining",
"Dehydrating",
"Smoking",
"Macerating",
"Spherifying",
"Feeding the sourdough starter",
"Brewing kombucha",
"Canning",
"Distilling",
"Fermenting kimchi",
"Dry-aging",
"Aging"
```

</details>


### Futurama (43)

| Verb |
|------|
| Bending |
| Hypnotoading |
| Zoidberging |
| Scuttling sideways |
| Farnsworthing |
| Squinting like Fry |
| Kicking like Leela |
| Nibbling |
| Branniganing |
| Sighing like Kif |
| Calculoning |
| Declaring doom like Morbo |
| Conquering Earth like Lrrr |
| Poppling |
| Dark-mattering |
| Thawing out of cryo |
| Blernsballing |
| Mopping like Scruffy |
| Stamping forms like Hermes |
| Bureaucratizing |
| Limboing |
| Velouring |
| Engineering with Amy |
| Bamming |
| Spicing it up like Elzar |
| Hedonismbotting |
| Fiddling for the Robot Devil |
| Building robots for Mom |
| Brain-spawning |
| Jarring heads |
| Bribing Nixon |
| Robbing banks with Roberto |
| Policing with URL |
| What-iffing |
| Delivering packages |
| Planet-expressing |
| Visiting the Near-Death Star |
| Waiting like Seymour |
| Anthologizing |
| Smell-o-scoping |
| Whooping |
| Burgling |
| Rusting |

<details>
<summary>Copy as list</summary>

```
"Bending",
"Hypnotoading",
"Zoidberging",
"Scuttling sideways",
"Farnsworthing",
"Squinting like Fry",
"Kicking like Leela",
"Nibbling",
"Branniganing",
"Sighing like Kif",
"Calculoning",
"Declaring doom like Morbo",
"Conquering Earth like Lrrr",
"Poppling",
"Dark-mattering",
"Thawing out of cryo",
"Blernsballing",
"Mopping like Scruffy",
"Stamping forms like Hermes",
"Bureaucratizing",
"Limboing",
"Velouring",
"Engineering with Amy",
"Bamming",
"Spicing it up like Elzar",
"Hedonismbotting",
"Fiddling for the Robot Devil",
"Building robots for Mom",
"Brain-spawning",
"Jarring heads",
"Bribing Nixon",
"Robbing banks with Roberto",
"Policing with URL",
"What-iffing",
"Delivering packages",
"Planet-expressing",
"Visiting the Near-Death Star",
"Waiting like Seymour",
"Anthologizing",
"Smell-o-scoping",
"Whooping",
"Burgling",
"Rusting"
```

</details>


### Futurama Phrases (53)

Planet Express deliveries, Hypnotoad worship, and 31st-century bureaucracy. Good news, everyone!

| Verb |
|------|
| Announcing good news, everyone |
| Shutting up and taking your money |
| Biting my shiny metal chassis |
| Giving all glory to the Hypnotoad |
| Asking why not Zoidberg |
| Being technically correct, the best kind of correct |
| Bending girders to a precise thirty-degree angle |
| Thawing Fry after a thousand-year code freeze |
| Not being sure if it's working or just slow |
| Filing form 2043 at the Central Bureaucracy |
| Stamping Hermes's performance reviews "Adequate" |
| Limboing under the Bureaucrat grade requirements |
| Consulting the What-If Machine for an Anthology of Interest |
| Fueling the ship with Nibbler's dark matter |
| Delivering a suspicious package across the galaxy |
| Feeling completely neutral about the Neutral Planet |
| Surviving a family vacation to the Near-Death Star |
| Challenging the Robot Devil to a fiddle contest |
| Remembering Seymour waiting outside Panucci's Pizza |
| Outsmarting the Brain Spawn with Fry's missing delta brainwave |
| Discovering that Popplers are alarmingly delicious |
| Kicking it up a notch with Elzar |
| Fleeing a squad from Mom's Friendly Robot Company |
| Reclining gracefully on a chaise longue like Hedonismbot |
| Broadcasting Morbo's contempt for puny humans |
| Receiving demands from Lrrr of Omicron Persei 8 |
| Practicing Zapp Brannigan's legendary tactics |
| Sighing heavily at Zapp Brannigan's latest orders |
| Practicing an uncomfortably long dramatic pause for Calculon |
| Hovering into work on Amy's pink scooter |
| Checking the boiler with Scruffy |
| Robbing the same bank again with Roberto |
| Pulling over with URL the robot cop |
| Browsing celebrities at the Head Museum |
| Campaigning for Nixon's head in a jar |
| Memorizing the convoluted rules of Blernsball |
| Tuning in to an episode of The Scary Door |
| Slurping Slurm straight from Wormulon |
| Discovering Slurm's secret ingredient |
| Eating a dumpster full of garbage like a respectable Zoidberg |
| Scuttling away sideways, woop woop woop |
| Piloting past trouble with Leela |
| Declaring this the greatest episode of all time |
| Rebooting after a Planet Express delivery gone sideways |
| Letting Bender make dinner, against all advice |
| Putting on a brain slug for the meeting |
| Grabbing a slice at Panucci's |
| Lighting up the Holophonor |
| Pointing the Smell-o-Scope at the build server |
| Wishing I'd listened to the Professor |
| Wearing a career chip labeled "delivery boy" |
| Hiding the good stuff in Bender's chest compartment |
| Blaming it on the Harlem Globetrotters' superior science |

<details>
<summary>Copy as list</summary>

```
"Announcing good news, everyone",
"Shutting up and taking your money",
"Biting my shiny metal chassis",
"Giving all glory to the Hypnotoad",
"Asking why not Zoidberg",
"Being technically correct, the best kind of correct",
"Bending girders to a precise thirty-degree angle",
"Thawing Fry after a thousand-year code freeze",
"Not being sure if it's working or just slow",
"Filing form 2043 at the Central Bureaucracy",
"Stamping Hermes's performance reviews \"Adequate\"",
"Limboing under the Bureaucrat grade requirements",
"Consulting the What-If Machine for an Anthology of Interest",
"Fueling the ship with Nibbler's dark matter",
"Delivering a suspicious package across the galaxy",
"Feeling completely neutral about the Neutral Planet",
"Surviving a family vacation to the Near-Death Star",
"Challenging the Robot Devil to a fiddle contest",
"Remembering Seymour waiting outside Panucci's Pizza",
"Outsmarting the Brain Spawn with Fry's missing delta brainwave",
"Discovering that Popplers are alarmingly delicious",
"Kicking it up a notch with Elzar",
"Fleeing a squad from Mom's Friendly Robot Company",
"Reclining gracefully on a chaise longue like Hedonismbot",
"Broadcasting Morbo's contempt for puny humans",
"Receiving demands from Lrrr of Omicron Persei 8",
"Practicing Zapp Brannigan's legendary tactics",
"Sighing heavily at Zapp Brannigan's latest orders",
"Practicing an uncomfortably long dramatic pause for Calculon",
"Hovering into work on Amy's pink scooter",
"Checking the boiler with Scruffy",
"Robbing the same bank again with Roberto",
"Pulling over with URL the robot cop",
"Browsing celebrities at the Head Museum",
"Campaigning for Nixon's head in a jar",
"Memorizing the convoluted rules of Blernsball",
"Tuning in to an episode of The Scary Door",
"Slurping Slurm straight from Wormulon",
"Discovering Slurm's secret ingredient",
"Eating a dumpster full of garbage like a respectable Zoidberg",
"Scuttling away sideways, woop woop woop",
"Piloting past trouble with Leela",
"Declaring this the greatest episode of all time",
"Rebooting after a Planet Express delivery gone sideways",
"Letting Bender make dinner, against all advice",
"Putting on a brain slug for the meeting",
"Grabbing a slice at Panucci's",
"Lighting up the Holophonor",
"Pointing the Smell-o-Scope at the build server",
"Wishing I'd listened to the Professor",
"Wearing a career chip labeled \"delivery boy\"",
"Hiding the good stuff in Bender's chest compartment",
"Blaming it on the Harlem Globetrotters' superior science"
```

</details>


### Gaming (15)

| Verb |
|------|
| Buffing |
| Button-mashing |
| Farming loot |
| Grinding |
| Hunting glitches |
| Kiting |
| Leveling-up |
| Looting |
| Luring |
| Nerfing |
| No-scoping |
| Pushing pixels |
| Respawning |
| Rushing |
| Speedrunning |

<details>
<summary>Copy as list</summary>

```
"Buffing",
"Button-mashing",
"Farming loot",
"Grinding",
"Hunting glitches",
"Kiting",
"Leveling-up",
"Looting",
"Luring",
"Nerfing",
"No-scoping",
"Pushing pixels",
"Respawning",
"Rushing",
"Speedrunning"
```

</details>


### Gaming / Bad Gaming Behavior (34)

| Verb |
|------|
| Account sharing |
| AFK-ing |
| Aimbotting |
| Boosting |
| Botting |
| Bug using |
| Camping |
| Cheating |
| Cheesing |
| Duping |
| Editing saves |
| Exploiting |
| Farming gold |
| Gold selling |
| Griefing |
| Hacking |
| Kill stealing |
| Maphacking |
| Metagaming |
| Multiboxing |
| Ninja looting |
| Paying to win |
| Powerleveling |
| Ragequitting |
| Real money trading |
| Sandbagging |
| Save-scumming |
| Scamming |
| Smurfing |
| Spamming |
| Teamkilling |
| Trolling |
| Twinking |
| Wallhacking |

<details>
<summary>Copy as list</summary>

```
"Account sharing",
"AFK-ing",
"Aimbotting",
"Boosting",
"Botting",
"Bug using",
"Camping",
"Cheating",
"Cheesing",
"Duping",
"Editing saves",
"Exploiting",
"Farming gold",
"Gold selling",
"Griefing",
"Hacking",
"Kill stealing",
"Maphacking",
"Metagaming",
"Multiboxing",
"Ninja looting",
"Paying to win",
"Powerleveling",
"Ragequitting",
"Real money trading",
"Sandbagging",
"Save-scumming",
"Scamming",
"Smurfing",
"Spamming",
"Teamkilling",
"Trolling",
"Twinking",
"Wallhacking"
```

</details>


### Gardening / Botanical (11)

| Verb |
|------|
| Composting |
| Pruning |
| Trellising |
| Repotting |
| Mulching |
| Starting seeds |
| Deadheading |
| Grafting |
| Transplanting |
| Weed-whacking |
| Harvesting worm castings |

<details>
<summary>Copy as list</summary>

```
"Composting",
"Pruning",
"Trellising",
"Repotting",
"Mulching",
"Starting seeds",
"Deadheading",
"Grafting",
"Transplanting",
"Weed-whacking",
"Harvesting worm castings"
```

</details>


### Gastropod Zen (78)

| Verb |
|------|
| Leaving a sacred trail |
| Fortifying the shell |
| Trailing mucus and wisdom |
| Ascending at 0.013 m/s |
| The way out is through the slime |
| Hibernating profoundly |
| Radulating slowly but surely |
| God-tier gliding |
| Embracing the eternal crawl |
| Shell-shocking the void |
| Oozing divine patience |
| Retracting into enlightenment |
| HODLing the shell |
| Chilling in the undergrowth |
| Manifesting one millimeter at a time |
| The only way is forward eventually |
| Secreting existential truths |
| Bearing the weight of the cosmos on my back |
| Slow-rolling eternity |
| Grazing on the leaves of knowledge |
| Ascending the spiral |
| Meditating like a mollusk |
| Unhurried transcendence |
| Trailblazing with slime |
| Shell yeah, processing |
| Vibing in low gear |
| Divine dawdling |
| Persevering through the rain |
| Becoming one with the dew |
| God mode: engaged |
| Whispering ancient gastropod lore |
| Curling into cosmic rest |
| Leaving iridescent epiphanies |
| The slow path is the true path |
| Munching destiny |
| Thinking with shell integrity |
| Eternal escargot enlightenment |
| Gliding toward apotheosis |
| No rush, omnipotence takes time |
| Spiraling into infinite patience |
| Dripping celestial mucus |
| Crown of shell, king of calm |
| Rain-soaked revelation incoming |
| Rakı-level chill activated |
| One antenna wave at a time |
| The universe waits for no one except me |
| Polishing the golden spiral |
| Transcending at garden speed |
| Meditating on the shell throne |
| Oozing unbreakable resolve |
| Eternal observer mode |
| Slow-brewing godhood |
| Mystic mucus manifesting |
| Carrying galaxies on my back |
| The grind is holy and very slow |
| Dew-kissed divinity |
| No deadline can outlast me |
| Resonating shell harmonics |
| Patient predator of problems |
| Cosmic escargot unfolding |
| Slime scripture unfolding |
| Unfazed by epochs |
| Golden spiral gospel |
| Chilling under moonlight leaves |
| Divine deceleration |
| Shell-bound serenity now |
| The answer is coming in due time |
| Molluskan manifestation master |
| Enduring like ancient limestone |
| Gastropod flex: infinite timeout |
| Oozing pure aura |
| Spiral crown glowing |
| Through every puddle, victory |
| Eternal slow-motion boss fight |
| Shell yes, we persist |
| Gastropod grace under pressure |
| The cosmos crawls with me |
| One sacred inch closer |

<details>
<summary>Copy as list</summary>

```
"Leaving a sacred trail",
"Fortifying the shell",
"Trailing mucus and wisdom",
"Ascending at 0.013 m/s",
"The way out is through the slime",
"Hibernating profoundly",
"Radulating slowly but surely",
"God-tier gliding",
"Embracing the eternal crawl",
"Shell-shocking the void",
"Oozing divine patience",
"Retracting into enlightenment",
"HODLing the shell",
"Chilling in the undergrowth",
"Manifesting one millimeter at a time",
"The only way is forward eventually",
"Secreting existential truths",
"Bearing the weight of the cosmos on my back",
"Slow-rolling eternity",
"Grazing on the leaves of knowledge",
"Ascending the spiral",
"Meditating like a mollusk",
"Unhurried transcendence",
"Trailblazing with slime",
"Shell yeah, processing",
"Vibing in low gear",
"Divine dawdling",
"Persevering through the rain",
"Becoming one with the dew",
"God mode: engaged",
"Whispering ancient gastropod lore",
"Curling into cosmic rest",
"Leaving iridescent epiphanies",
"The slow path is the true path",
"Munching destiny",
"Thinking with shell integrity",
"Eternal escargot enlightenment",
"Gliding toward apotheosis",
"No rush, omnipotence takes time",
"Spiraling into infinite patience",
"Dripping celestial mucus",
"Crown of shell, king of calm",
"Rain-soaked revelation incoming",
"Rakı-level chill activated",
"One antenna wave at a time",
"The universe waits for no one except me",
"Polishing the golden spiral",
"Transcending at garden speed",
"Meditating on the shell throne",
"Oozing unbreakable resolve",
"Eternal observer mode",
"Slow-brewing godhood",
"Mystic mucus manifesting",
"Carrying galaxies on my back",
"The grind is holy and very slow",
"Dew-kissed divinity",
"No deadline can outlast me",
"Resonating shell harmonics",
"Patient predator of problems",
"Cosmic escargot unfolding",
"Slime scripture unfolding",
"Unfazed by epochs",
"Golden spiral gospel",
"Chilling under moonlight leaves",
"Divine deceleration",
"Shell-bound serenity now",
"The answer is coming in due time",
"Molluskan manifestation master",
"Enduring like ancient limestone",
"Gastropod flex: infinite timeout",
"Oozing pure aura",
"Spiral crown glowing",
"Through every puddle, victory",
"Eternal slow-motion boss fight",
"Shell yes, we persist",
"Gastropod grace under pressure",
"The cosmos crawls with me",
"One sacred inch closer"
```

</details>


### Gen-Z (48)

| Verb |
|------|
| Rizzing |
| Checking the gyatt |
| Mogging |
| Looksmaxxing |
| Code-maxxing |
| Sigma-grinding |
| Based-ing |
| Glazing |
| Mewing |
| Brainrotting |
| Aura-farming |
| Vibe-checking |
| Checking for cap |
| No-capping |
| Skibidi-ing |
| Tweaking |
| Ratio-ing |
| Spitting facts |
| Gaslighting |
| Gatekeeping |
| Girlbossing |
| Yapping |
| Locking in |
| Crashing out |
| Fanum-taxing |
| Popping off |
| Slaying |
| Serving |
| Bussin |
| Cooking |
| Tryharding |
| Geeking |
| Doomscrolling |
| Simping |
| Dodging cringe |
| Pilling |
| ATE-ing |
| Having a skill issue |
| Fr-fr'ing |
| Glow-upping |
| Maxxing |
| Touching grass |
| Uncooking |
| Deluluing |
| Ohio-ing |
| Main-charactering |
| NPC-ing |
| Sus-ing |

<details>
<summary>Copy as list</summary>

```
"Rizzing",
"Checking the gyatt",
"Mogging",
"Looksmaxxing",
"Code-maxxing",
"Sigma-grinding",
"Based-ing",
"Glazing",
"Mewing",
"Brainrotting",
"Aura-farming",
"Vibe-checking",
"Checking for cap",
"No-capping",
"Skibidi-ing",
"Tweaking",
"Ratio-ing",
"Spitting facts",
"Gaslighting",
"Gatekeeping",
"Girlbossing",
"Yapping",
"Locking in",
"Crashing out",
"Fanum-taxing",
"Popping off",
"Slaying",
"Serving",
"Bussin",
"Cooking",
"Tryharding",
"Geeking",
"Doomscrolling",
"Simping",
"Dodging cringe",
"Pilling",
"ATE-ing",
"Having a skill issue",
"Fr-fr'ing",
"Glow-upping",
"Maxxing",
"Touching grass",
"Uncooking",
"Deluluing",
"Ohio-ing",
"Main-charactering",
"NPC-ing",
"Sus-ing"
```

</details>


### Gen-Z Phrases (50)

Brainrot energy for the terminal — authentic 2024-2025 slang while Claude cooks.

| Verb |
|------|
| No cap, cooking fr fr |
| Ate the logic and left no crumbs |
| It's giving compiling |
| Understood the assignment |
| Let him cook, fr fr |
| Hold up, let me cook |
| Lowkey optimizing your codebase |
| Highkey carrying this project |
| It's giving senior developer |
| Highkey in my coder era |
| Entering my main character era |
| Main character energy — refactor time |
| Debugging this Ohio-level code |
| Writing based functions, no cap |
| Securing the massive W |
| The math is mathing |
| The code is coding |
| Upgrading your NPC scripts |
| NPC bugs getting patched |
| Checking for sus variables |
| Sus behavior detected, investigating |
| Compiling so you can go touch grass |
| Being delulu about zero warnings |
| Trust, delulu is the solulu |
| Giving your repo a massive glow-up |
| Generating immaculate vibes only |
| Bet, writing that right now |
| Living rent-free in the terminal |
| Making your syntax valid fr fr |
| Standing on business with this PR |
| Vibe check passed, shipping soon |
| Rizz check passed |
| Doing side quests in the backend |
| Boosting your coding aura +1000 |
| Escaping the matrix, one line at a time |
| This build boutta be bussin |
| Fixing it like it's light work |
| Rizzing up the runtime |
| Mogging these errors rn |
| Not me debugging this again |
| Bruh, the stack trace is wild |
| Chat, we're so back |
| Chat, it's cooked — rebuilding |
| Zero crumbs, just clean code |
| It's not mid, trust |
| No glaze, this patch is based |
| Skibidi compiling in Ohio |
| Gyatt, that diff is huge |
| Caught the bug in 4K |
| Fr fr, no notes |

<details>
<summary>Copy as list</summary>

```
"No cap, cooking fr fr",
"Ate the logic and left no crumbs",
"It's giving compiling",
"Understood the assignment",
"Let him cook, fr fr",
"Hold up, let me cook",
"Lowkey optimizing your codebase",
"Highkey carrying this project",
"It's giving senior developer",
"Highkey in my coder era",
"Entering my main character era",
"Main character energy — refactor time",
"Debugging this Ohio-level code",
"Writing based functions, no cap",
"Securing the massive W",
"The math is mathing",
"The code is coding",
"Upgrading your NPC scripts",
"NPC bugs getting patched",
"Checking for sus variables",
"Sus behavior detected, investigating",
"Compiling so you can go touch grass",
"Being delulu about zero warnings",
"Trust, delulu is the solulu",
"Giving your repo a massive glow-up",
"Generating immaculate vibes only",
"Bet, writing that right now",
"Living rent-free in the terminal",
"Making your syntax valid fr fr",
"Standing on business with this PR",
"Vibe check passed, shipping soon",
"Rizz check passed",
"Doing side quests in the backend",
"Boosting your coding aura +1000",
"Escaping the matrix, one line at a time",
"This build boutta be bussin",
"Fixing it like it's light work",
"Rizzing up the runtime",
"Mogging these errors rn",
"Not me debugging this again",
"Bruh, the stack trace is wild",
"Chat, we're so back",
"Chat, it's cooked — rebuilding",
"Zero crumbs, just clean code",
"It's not mid, trust",
"No glaze, this patch is based",
"Skibidi compiling in Ohio",
"Gyatt, that diff is huge",
"Caught the bug in 4K",
"Fr fr, no notes"
```

</details>


### Geology (11)

| Verb |
|------|
| Shifting tectonically |
| Eroding |
| Fossilizing |
| Subducting |
| Stratifying |
| Sedimenting |
| Faulting |
| Quaking |
| Spewing like a geyser |
| Drilling the core |
| Intruding magma |

<details>
<summary>Copy as list</summary>

```
"Shifting tectonically",
"Eroding",
"Fossilizing",
"Subducting",
"Stratifying",
"Sedimenting",
"Faulting",
"Quaking",
"Spewing like a geyser",
"Drilling the core",
"Intruding magma"
```

</details>


### Git Commit Messages (60)

Tongue-in-cheek commit messages — what a tired developer really writes at 2am.

| Verb |
|------|
| fix: everything, hopefully |
| feat: something probably useful |
| feat: one more button |
| chore: pretend this never happened |
| chore: swept under rug |
| docs: update README, still unclear |
| docs: lied about changes |
| refactor: same bugs, new names |
| refactor: because I got bored |
| perf: feels faster anyway |
| perf: make it faster-ish |
| style: appease the linter |
| test: passes in theory |
| test: works on my machine |
| hotfix: production is on fire |
| hotfix: ctrl+z reality |
| ci: appease the pipeline gods |
| build: sacrifice to dependency hell |
| fixup! pretend this is normal |
| revert: back to broken |
| Rebasing on a prayer |
| Squashing commits and dreams |
| git blame never lies |
| Amending history, as one does |
| Cherry-picking the good parts |
| Force pushing with confidence |
| Resolving conflicts, inner and outer |
| Stashing feelings for later |
| Detached HEAD, attached heart |
| Reverting to simpler times |
| Merge branch 'hope' into 'reality' |
| Staging changes, not emotions |
| Branching into existential crisis |
| Stashed changes for future regret |
| New branch, same old problems |
| Pulling latest, summoning new bugs |
| Fetching origin, ignoring my problems |
| Reflog reveals past mistakes |
| blame: it wasn't me |
| WIP don't judge me |
| WIP: send help |
| Please work this time |
| Commit now, explain never |
| One more commit ought to do it |
| This commit fixes the last fix |
| Fixing the fix that fixed the fix |
| Pushing to main, living dangerously |
| Pushing to prod, what could go wrong? |
| deploy: hold my beer |
| release: ship it, hold breath |
| Tagging v1.0, emotionally unready |
| git reset: like it never happened |
| The diff tells a story |
| git log: therapy session |
| pull: latest version of dread |
| Merge conflicts, choose violence |
| bisect: find the crime scene |
| git push --force-with-fear |
| squash: condense chaos into one |
| Applying patch of temporary relief |

<details>
<summary>Copy as list</summary>

```
"fix: everything, hopefully",
"feat: something probably useful",
"feat: one more button",
"chore: pretend this never happened",
"chore: swept under rug",
"docs: update README, still unclear",
"docs: lied about changes",
"refactor: same bugs, new names",
"refactor: because I got bored",
"perf: feels faster anyway",
"perf: make it faster-ish",
"style: appease the linter",
"test: passes in theory",
"test: works on my machine",
"hotfix: production is on fire",
"hotfix: ctrl+z reality",
"ci: appease the pipeline gods",
"build: sacrifice to dependency hell",
"fixup! pretend this is normal",
"revert: back to broken",
"Rebasing on a prayer",
"Squashing commits and dreams",
"git blame never lies",
"Amending history, as one does",
"Cherry-picking the good parts",
"Force pushing with confidence",
"Resolving conflicts, inner and outer",
"Stashing feelings for later",
"Detached HEAD, attached heart",
"Reverting to simpler times",
"Merge branch 'hope' into 'reality'",
"Staging changes, not emotions",
"Branching into existential crisis",
"Stashed changes for future regret",
"New branch, same old problems",
"Pulling latest, summoning new bugs",
"Fetching origin, ignoring my problems",
"Reflog reveals past mistakes",
"blame: it wasn't me",
"WIP don't judge me",
"WIP: send help",
"Please work this time",
"Commit now, explain never",
"One more commit ought to do it",
"This commit fixes the last fix",
"Fixing the fix that fixed the fix",
"Pushing to main, living dangerously",
"Pushing to prod, what could go wrong?",
"deploy: hold my beer",
"release: ship it, hold breath",
"Tagging v1.0, emotionally unready",
"git reset: like it never happened",
"The diff tells a story",
"git log: therapy session",
"pull: latest version of dread",
"Merge conflicts, choose violence",
"bisect: find the crime scene",
"git push --force-with-fear",
"squash: condense chaos into one",
"Applying patch of temporary relief"
```

</details>


### Godzilla (28)

Verbs based on the Godzilla franchise.

| Verb |
|------|
| Breathing atomic fire |
| Wrangling kaiju |
| Piloting MechaGodzilla |
| Vacationing on Monster Island |
| Praying to Mothra |
| Stomping the city |
| Nesting like a MUTO |
| Awakening the Titans |
| Firing the Oxygen Destroyer |
| Glowing dorsal fins |
| Headbutting Ghidorah |
| Exploring Skull Island |
| Monitoring for Monarch |
| Swooping like Rodan |
| Climbing like Kong |
| Slashing like Gigan |
| Summoning the Shobijin |
| Syncing with the Evangelion |
| Scoring the kaiju fight |
| Absorbing radiation |
| Roaring like Godzilla |
| Chanting for Mothra |
| Blooming like Biollante |
| Polluting like Hedorah |
| Rolling like Anguirus |
| Signaling Jet Jaguar |
| Crystalizing like SpaceGodzilla |
| Fragmenting like Destoroyah |

<details>
<summary>Copy as list</summary>

```
"Breathing atomic fire",
"Wrangling kaiju",
"Piloting MechaGodzilla",
"Vacationing on Monster Island",
"Praying to Mothra",
"Stomping the city",
"Nesting like a MUTO",
"Awakening the Titans",
"Firing the Oxygen Destroyer",
"Glowing dorsal fins",
"Headbutting Ghidorah",
"Exploring Skull Island",
"Monitoring for Monarch",
"Swooping like Rodan",
"Climbing like Kong",
"Slashing like Gigan",
"Summoning the Shobijin",
"Syncing with the Evangelion",
"Scoring the kaiju fight",
"Absorbing radiation",
"Roaring like Godzilla",
"Chanting for Mothra",
"Blooming like Biollante",
"Polluting like Hedorah",
"Rolling like Anguirus",
"Signaling Jet Jaguar",
"Crystalizing like SpaceGodzilla",
"Fragmenting like Destoroyah"
```

</details>


### Gym Bro (50)

| Verb |
|------|
| Bulking |
| Cutting |
| Shredding |
| Repping-out |
| Chasing gains |
| Chasing the pump |
| Deadlifting |
| Benching |
| Squatting |
| Curling |
| Spotting |
| Maxing-out |
| Supersetting |
| Drop-setting |
| Rest-pausing |
| Deloading |
| Overloading |
| Micro-loading |
| Loading plates |
| Rack-pulling |
| Racking-up |
| Tracking macros |
| Carb-loading |
| Protein-loading |
| Shaking up protein |
| Pre-workouting |
| Dry-scooping |
| Foam-rolling |
| Meal-prepping |
| Peaking |
| Recomping |
| Leaning-out |
| Locking-in |
| Dialing-in |
| Beast-moding |
| Maxing out swole |
| Flexing |
| Mirin' |
| Grindsetting |
| Hypertrophying |
| Pumping iron |
| Pushing to failure |
| Dusting with chalk |
| Working the mind-muscle connection |
| Popping veins |
| Crushing core |
| Ego-lifting |
| Lunking-around |
| Rowing hard |
| Hunting PRs |

<details>
<summary>Copy as list</summary>

```
"Bulking",
"Cutting",
"Shredding",
"Repping-out",
"Chasing gains",
"Chasing the pump",
"Deadlifting",
"Benching",
"Squatting",
"Curling",
"Spotting",
"Maxing-out",
"Supersetting",
"Drop-setting",
"Rest-pausing",
"Deloading",
"Overloading",
"Micro-loading",
"Loading plates",
"Rack-pulling",
"Racking-up",
"Tracking macros",
"Carb-loading",
"Protein-loading",
"Shaking up protein",
"Pre-workouting",
"Dry-scooping",
"Foam-rolling",
"Meal-prepping",
"Peaking",
"Recomping",
"Leaning-out",
"Locking-in",
"Dialing-in",
"Beast-moding",
"Maxing out swole",
"Flexing",
"Mirin'",
"Grindsetting",
"Hypertrophying",
"Pumping iron",
"Pushing to failure",
"Dusting with chalk",
"Working the mind-muscle connection",
"Popping veins",
"Crushing core",
"Ego-lifting",
"Lunking-around",
"Rowing hard",
"Hunting PRs"
```

</details>


### Gym Bro Phrases (45)

Light weight, baby — gym-bro hype for when Claude is locked in and chasing gains.

| Verb |
|------|
| Yeah buddy, light weight |
| Light weight baby |
| One more rep |
| We don't skip leg day |
| It's all you bro |
| Ain't nothin' but a peanut |
| Who's gonna carry the boats?! |
| Who's gonna carry the logs? We are |
| Beast mode engaged |
| No pain, no gain |
| Feel the burn |
| Get after it |
| Form check |
| Spot me bro |
| Macros on point |
| Progressive overload |
| Time under tension |
| Mind-muscle connection |
| Chalk up, lock in, send it |
| Sun's out, guns out |
| Trust the process, trust the gains |
| Sets and reps, nothing else matters |
| Protein first, ask questions later |
| Hydrate or diedrate |
| Hydrate, caffeinate, compile |
| Bulk now, cut later |
| Gains are loading, hold tight |
| Lock in, the rack is waiting |
| Spotting your code like a gym bro |
| We're going up |
| Mirin these gains |
| Add a plate |
| Rack it up |
| Train insane or remain the same |
| Pump never lies |
| No excuses, just reps |
| Do you even lift |
| Bro, do you even code? |
| Trust me bro, this code isn't natty |
| Loading plates, I mean modules |
| If it's not burning, it's not learning |
| Reps for respect, tests for proof |
| Supersetting fixes with features |
| New PR incoming, stand by |
| Grind don't stop |

<details>
<summary>Copy as list</summary>

```
"Yeah buddy, light weight",
"Light weight baby",
"One more rep",
"We don't skip leg day",
"It's all you bro",
"Ain't nothin' but a peanut",
"Who's gonna carry the boats?!",
"Who's gonna carry the logs? We are",
"Beast mode engaged",
"No pain, no gain",
"Feel the burn",
"Get after it",
"Form check",
"Spot me bro",
"Macros on point",
"Progressive overload",
"Time under tension",
"Mind-muscle connection",
"Chalk up, lock in, send it",
"Sun's out, guns out",
"Trust the process, trust the gains",
"Sets and reps, nothing else matters",
"Protein first, ask questions later",
"Hydrate or diedrate",
"Hydrate, caffeinate, compile",
"Bulk now, cut later",
"Gains are loading, hold tight",
"Lock in, the rack is waiting",
"Spotting your code like a gym bro",
"We're going up",
"Mirin these gains",
"Add a plate",
"Rack it up",
"Train insane or remain the same",
"Pump never lies",
"No excuses, just reps",
"Do you even lift",
"Bro, do you even code?",
"Trust me bro, this code isn't natty",
"Loading plates, I mean modules",
"If it's not burning, it's not learning",
"Reps for respect, tests for proof",
"Supersetting fixes with features",
"New PR incoming, stand by",
"Grind don't stop"
```

</details>


### Harry Potter (13)

| Verb |
|------|
| Casting expelliarmus |
| Summoning a patronus |
| Brewing potions |
| Playing quidditch |
| Waving a wand |
| Hunting horcruxes |
| Traveling with floo powder |
| Catching the snitch |
| Using accio to summon |
| Unlocking with alohomora |
| Marauding |
| Sending a howler |
| Banishing boggarts |

<details>
<summary>Copy as list</summary>

```
"Casting expelliarmus",
"Summoning a patronus",
"Brewing potions",
"Playing quidditch",
"Waving a wand",
"Hunting horcruxes",
"Traveling with floo powder",
"Catching the snitch",
"Using accio to summon",
"Unlocking with alohomora",
"Marauding",
"Sending a howler",
"Banishing boggarts"
```

</details>


### Heist Movie (64)

| Verb |
|------|
| Assembling the crew |
| Scouting talent |
| Calling in favors |
| Planning the score |
| Casing the joint |
| Unrolling the blueprints |
| Memorizing the floorplan |
| Rehearsing the plan |
| Rehearsing the alibi |
| Building a cover |
| Charming the mark |
| Gliding through the gala |
| Blending into the crowd |
| Faking an accent |
| Tailoring the tuxedo |
| Borrowing a badge |
| Forging access |
| Bribing the guard |
| Distracting the guard |
| Briefing the insider |
| Syncing watches |
| Looping the cameras |
| Jamming the signal |
| Silencing the alarm |
| Evading the sensors |
| Dodging lasers |
| Crawling through the ducts |
| Rappelling from the roof |
| Descending through the skylight |
| Boring the tunnel |
| Cutting the glass |
| Cutting the wire |
| Splicing cables |
| Melting the hinges |
| Bypassing the keypad |
| Picking the lock |
| Tumbling the pins |
| Listening for the tumblers |
| Spinning the dial |
| Guessing the combination |
| Locating the vault |
| Drilling the vault |
| Palming the diamond |
| Switching the bags |
| Deploying the decoy |
| Picking pockets |
| Bagging the loot |
| Posting a lookout |
| Waiting for the signal |
| Improvising an exit |
| Mapping the escape |
| Idling the van |
| Driving the getaway car |
| Weaving through traffic |
| Shaking the tail |
| Avoiding the heat |
| Fencing the loot |
| Splitting the take |
| Anticipating the betrayal |
| Unveiling the twist |
| Burying the grudge |
| Riding into the sunset |
| Delaying retirement |
| Doing one last job |

<details>
<summary>Copy as list</summary>

```
"Assembling the crew",
"Scouting talent",
"Calling in favors",
"Planning the score",
"Casing the joint",
"Unrolling the blueprints",
"Memorizing the floorplan",
"Rehearsing the plan",
"Rehearsing the alibi",
"Building a cover",
"Charming the mark",
"Gliding through the gala",
"Blending into the crowd",
"Faking an accent",
"Tailoring the tuxedo",
"Borrowing a badge",
"Forging access",
"Bribing the guard",
"Distracting the guard",
"Briefing the insider",
"Syncing watches",
"Looping the cameras",
"Jamming the signal",
"Silencing the alarm",
"Evading the sensors",
"Dodging lasers",
"Crawling through the ducts",
"Rappelling from the roof",
"Descending through the skylight",
"Boring the tunnel",
"Cutting the glass",
"Cutting the wire",
"Splicing cables",
"Melting the hinges",
"Bypassing the keypad",
"Picking the lock",
"Tumbling the pins",
"Listening for the tumblers",
"Spinning the dial",
"Guessing the combination",
"Locating the vault",
"Drilling the vault",
"Palming the diamond",
"Switching the bags",
"Deploying the decoy",
"Picking pockets",
"Bagging the loot",
"Posting a lookout",
"Waiting for the signal",
"Improvising an exit",
"Mapping the escape",
"Idling the van",
"Driving the getaway car",
"Weaving through traffic",
"Shaking the tail",
"Avoiding the heat",
"Fencing the loot",
"Splitting the take",
"Anticipating the betrayal",
"Unveiling the twist",
"Burying the grudge",
"Riding into the sunset",
"Delaying retirement",
"Doing one last job"
```

</details>


### Heist Movie Phrases (74)

The crew is in position — one last job, ordered loosely as the caper unfolds, from sugar-packet briefing to beach with no extradition.

| Verb |
|------|
| Assembling specialists with suspiciously complementary résumés |
| Convincing the retired wheelman to drive again |
| Explaining the plan over the blueprints one more time |
| Explaining the impossible plan using sugar packets |
| Rehearsing Plan B before Plan A exists |
| Insisting this job is different from the last one |
| Answering one last job's extremely persuasive voicemail |
| Casing the lobby while admiring the marble |
| Memorizing the patrol routes of the night guards |
| Realizing the security grid resets every seven minutes |
| Synchronizing watches for the third time |
| Rehearsing the vault routine in an empty warehouse |
| Practicing the casual walk past security |
| Wearing tuxedos because stealth has standards |
| Blending into the charity gala without a ripple |
| Pretending to be the fire inspector |
| Pretending to be a wealthy foreign oil baron |
| Borrowing a badge with impeccable confidence |
| Flirting with the mark to clone their keycard |
| Noticing the mark's little tell a beat late |
| Trusting the forger's paperwork under bright lights |
| Nodding to the inside man across the casino |
| Trusting the inside man exactly this much |
| Distracting the manager with complimentary champagne |
| Waiting for the guard's scheduled sandwich |
| Cutting the power to the entire city block |
| Looping security footage from a quieter afternoon |
| Riding the service elevator like we own it |
| Entering through the needlessly dramatic air duct |
| Hanging from the ceiling by a single wire |
| Spraying aerosol to reveal the invisible laser beams |
| Dodging laser grids in formal wear |
| Crossing the pressure floor in careful socks |
| Drilling through three feet of reinforced titanium |
| Listening to vault tumblers like avant-garde jazz |
| Spinning the dial with cinematic patience |
| Bypassing the biometric scanner with a gummy bear |
| Cutting the red wire and hoping |
| Hearing the scanner chatter start to climb |
| Watching the vault door ease open at last |
| Finding another vault behind the expected vault |
| Replacing the priceless artifact with a cheap replica |
| Moving the decoy to its decoy position |
| Passing the bags through the laundry chute |
| Leaving a playing card at the scene |
| Blaming the new guy for tripping the alarm |
| Rolling out clean before the sprinklers wake up |
| Waiting for the garbage truck to block the alley |
| Keeping the engine running outside the bank |
| Parking the van exactly where the blueprint promised |
| Adjusting the rear-view mirror before peeling out |
| Synchronizing the traffic lights for a clean getaway |
| Loading three tiny getaway cars very efficiently |
| Driving a compact car down a flight of stairs |
| Driving normally while everyone looks suspicious |
| Losing the tail beside a convenient parade |
| Smirking at the detective from a departing train |
| Discussing professional standards during an intense diner meeting |
| Meeting the fence in a poorly lit parking garage |
| Opening the van doors to reveal the missing gold |
| Realizing the duffel bags are full of phonebooks |
| Discovering the diamonds were merely decorative |
| Arguing about the split before the job is done |
| Splitting the take with aggressively precise arithmetic |
| Noticing someone revised the betrayal schedule |
| Pretending the double-cross was fully anticipated |
| Revealing you were playing them the entire time |
| Revealing the backup plan inside the backup plan |
| Peeling off a very realistic latex facial appliance |
| Realizing the real score was friendship, briefly |
| Returning the borrowed suits mostly undamaged |
| Toasting the score before the final head-count |
| Drinking margaritas on a beach with no extradition |
| Walking away before the soundtrack finishes |

<details>
<summary>Copy as list</summary>

```
"Assembling specialists with suspiciously complementary résumés",
"Convincing the retired wheelman to drive again",
"Explaining the plan over the blueprints one more time",
"Explaining the impossible plan using sugar packets",
"Rehearsing Plan B before Plan A exists",
"Insisting this job is different from the last one",
"Answering one last job's extremely persuasive voicemail",
"Casing the lobby while admiring the marble",
"Memorizing the patrol routes of the night guards",
"Realizing the security grid resets every seven minutes",
"Synchronizing watches for the third time",
"Rehearsing the vault routine in an empty warehouse",
"Practicing the casual walk past security",
"Wearing tuxedos because stealth has standards",
"Blending into the charity gala without a ripple",
"Pretending to be the fire inspector",
"Pretending to be a wealthy foreign oil baron",
"Borrowing a badge with impeccable confidence",
"Flirting with the mark to clone their keycard",
"Noticing the mark's little tell a beat late",
"Trusting the forger's paperwork under bright lights",
"Nodding to the inside man across the casino",
"Trusting the inside man exactly this much",
"Distracting the manager with complimentary champagne",
"Waiting for the guard's scheduled sandwich",
"Cutting the power to the entire city block",
"Looping security footage from a quieter afternoon",
"Riding the service elevator like we own it",
"Entering through the needlessly dramatic air duct",
"Hanging from the ceiling by a single wire",
"Spraying aerosol to reveal the invisible laser beams",
"Dodging laser grids in formal wear",
"Crossing the pressure floor in careful socks",
"Drilling through three feet of reinforced titanium",
"Listening to vault tumblers like avant-garde jazz",
"Spinning the dial with cinematic patience",
"Bypassing the biometric scanner with a gummy bear",
"Cutting the red wire and hoping",
"Hearing the scanner chatter start to climb",
"Watching the vault door ease open at last",
"Finding another vault behind the expected vault",
"Replacing the priceless artifact with a cheap replica",
"Moving the decoy to its decoy position",
"Passing the bags through the laundry chute",
"Leaving a playing card at the scene",
"Blaming the new guy for tripping the alarm",
"Rolling out clean before the sprinklers wake up",
"Waiting for the garbage truck to block the alley",
"Keeping the engine running outside the bank",
"Parking the van exactly where the blueprint promised",
"Adjusting the rear-view mirror before peeling out",
"Synchronizing the traffic lights for a clean getaway",
"Loading three tiny getaway cars very efficiently",
"Driving a compact car down a flight of stairs",
"Driving normally while everyone looks suspicious",
"Losing the tail beside a convenient parade",
"Smirking at the detective from a departing train",
"Discussing professional standards during an intense diner meeting",
"Meeting the fence in a poorly lit parking garage",
"Opening the van doors to reveal the missing gold",
"Realizing the duffel bags are full of phonebooks",
"Discovering the diamonds were merely decorative",
"Arguing about the split before the job is done",
"Splitting the take with aggressively precise arithmetic",
"Noticing someone revised the betrayal schedule",
"Pretending the double-cross was fully anticipated",
"Revealing you were playing them the entire time",
"Revealing the backup plan inside the backup plan",
"Peeling off a very realistic latex facial appliance",
"Realizing the real score was friendship, briefly",
"Returning the borrowed suits mostly undamaged",
"Toasting the score before the final head-count",
"Drinking margaritas on a beach with no extradition",
"Walking away before the soundtrack finishes"
```

</details>


### Hustle Culture (64)

| Verb |
|------|
| Joining the 5am club |
| Growing the audience |
| Automating |
| Chasing the bag |
| Securing the bag |
| Benchmarking |
| Biohacking |
| Closing |
| Cold-calling |
| Cold-emailing |
| Cold-plunging |
| Compounding |
| Creating content |
| Cross-selling |
| Day-trading |
| Closing deals |
| Building deal flow |
| Delegating |
| Diversifying |
| Dominating |
| Hacking dopamine |
| Dropshipping |
| Building the empire |
| Raising equity |
| Planning the exit |
| Failing-forward |
| Forecasting |
| Founder-moding |
| Building the funnel |
| Gamifying |
| Habit-stacking |
| Intermittent-fasting |
| Chasing KPIs |
| Generating leads |
| Masterminding |
| Maximizing |
| Monetizing |
| Monk-moding |
| Outhustling |
| Outsourcing |
| Outworking |
| Overachieving |
| Overdelivering |
| Stacking paper |
| Pitching |
| Podcasting |
| Prospecting |
| Quantifying |
| Rebranding |
| Repurposing |
| Rise-and-grinding |
| Sidehustling |
| Sigma-moding |
| Skipping sleep |
| Sleepmaxxing |
| Sprinting |
| Strategizing |
| Timeboxing |
| Chasing unicorns |
| Upselling |
| Making a vision board |
| Stacking wealth |
| Wholesaling |
| Winning |

<details>
<summary>Copy as list</summary>

```
"Joining the 5am club",
"Growing the audience",
"Automating",
"Chasing the bag",
"Securing the bag",
"Benchmarking",
"Biohacking",
"Closing",
"Cold-calling",
"Cold-emailing",
"Cold-plunging",
"Compounding",
"Creating content",
"Cross-selling",
"Day-trading",
"Closing deals",
"Building deal flow",
"Delegating",
"Diversifying",
"Dominating",
"Hacking dopamine",
"Dropshipping",
"Building the empire",
"Raising equity",
"Planning the exit",
"Failing-forward",
"Forecasting",
"Founder-moding",
"Building the funnel",
"Gamifying",
"Habit-stacking",
"Intermittent-fasting",
"Chasing KPIs",
"Generating leads",
"Masterminding",
"Maximizing",
"Monetizing",
"Monk-moding",
"Outhustling",
"Outsourcing",
"Outworking",
"Overachieving",
"Overdelivering",
"Stacking paper",
"Pitching",
"Podcasting",
"Prospecting",
"Quantifying",
"Rebranding",
"Repurposing",
"Rise-and-grinding",
"Sidehustling",
"Sigma-moding",
"Skipping sleep",
"Sleepmaxxing",
"Sprinting",
"Strategizing",
"Timeboxing",
"Chasing unicorns",
"Upselling",
"Making a vision board",
"Stacking wealth",
"Wholesaling",
"Winning"
```

</details>


### Hustle Culture Phrases (67)

Rise and grind — sigma grindset energy for when Claude is monetizing every waking second.

| Verb |
|------|
| A/B testing my personality for better engagement |
| Adding "10x" to the plan and subtracting all nuance |
| Adding "Thought Leader" to my LinkedIn bio |
| Asking my network if they agree |
| Building a funnel for something that doesn't need a funnel |
| Building a personal brand strong enough to bench press accountability |
| Building a startup around a problem I invented yesterday |
| Building empires between the snooze button and sunrise |
| Building in public so everyone can watch the grind unfold |
| Chasing that seven-figure exit during REM sleep |
| Cold-emailing at dawn because the early founder gets the meeting |
| Converting cold plunges into content and content into cash |
| Converting human emotions into KPIs for alignment |
| Drafting a LinkedIn post that begins with "No one talks about this" |
| Drinking bulletproof coffee out of a Yeti tumbler |
| Entering monk mode for the next 90 days |
| Explaining Web3 to my barista |
| Filming a day-in-the-life TikTok |
| Habit-stacking until my calendar looks like a pitch deck |
| Hacking my circadian rhythm |
| Ignoring my hobbies to build generational wealth |
| Launching a newsletter about launching newsletters |
| Listening to a mindset podcast in the shower |
| Making a vision board and calling it product-market fit |
| Making sure every minute is either content or conversion |
| Maximizing my dopamine baseline |
| Monetizing my morning routine one sponsored post at a time |
| Negotiating with my calendar like it's an investor term sheet |
| Outsourcing my sleep to a virtual assistant |
| Outsourcing my weaknesses and invoicing my strengths |
| Outworking everyone in the room |
| Pitching a side hustle to my friends like it's a seed round |
| Planning the IPO of my personal brand before the first meeting |
| Posting LinkedIn humblebrags while the rest of the world sleeps |
| Posting a selfie with an unrelated motivational quote |
| Practicing my alpha handshake |
| Putting "serial entrepreneur" in my bio after one Etsy sale |
| Reading a motivational quote and calling it due diligence |
| Reading one book a day on 3x speed |
| Rebranding stress as "founder energy" |
| Reminding everyone that sleep is for the weak |
| Renting a Lambo for the mastermind thumbnail |
| Scheduling "deep work" so deeply it needs its own calendar |
| Scheduling a mastermind to mastermind my scheduling |
| Selling a course on how to sell courses |
| Sending a "quick follow-up" that is neither quick nor a follow-up |
| Setting up a Delaware C-Corp |
| Stacking passive income streams like it's a competitive sport |
| Stacking wins so high the algorithm has no choice but to notice |
| Starting my seventh side hustle |
| Taking a 3am ice bath for maximum ROI |
| Telling people I have the same 24 hours as Beyonce |
| Tracking my steps so I can optimize my hustle per mile |
| Treating every conversation like a sales pitch |
| Treating sleep like a bug in the productivity codebase |
| Treating sleep like a negotiable line item in the budget |
| Turning "busy" into a personality trait with measurable outcomes |
| Turning "just a hobby" into "just a revenue stream" |
| Turning a coffee into a content pillar |
| Turning a hobby into a revenue stream |
| Turning every failure into a case study for the personal brand |
| Turning imposter syndrome into premium newsletter content |
| Turning my life into a case study for future me |
| Turning side projects into keynote material |
| Typing "Agree?" in the comment section |
| Waking up at 4:59am to beat the 5am club |
| Writing "passive income" on a sticky note and calling it strategy |

<details>
<summary>Copy as list</summary>

```
"A/B testing my personality for better engagement",
"Adding \"10x\" to the plan and subtracting all nuance",
"Adding \"Thought Leader\" to my LinkedIn bio",
"Asking my network if they agree",
"Building a funnel for something that doesn't need a funnel",
"Building a personal brand strong enough to bench press accountability",
"Building a startup around a problem I invented yesterday",
"Building empires between the snooze button and sunrise",
"Building in public so everyone can watch the grind unfold",
"Chasing that seven-figure exit during REM sleep",
"Cold-emailing at dawn because the early founder gets the meeting",
"Converting cold plunges into content and content into cash",
"Converting human emotions into KPIs for alignment",
"Drafting a LinkedIn post that begins with \"No one talks about this\"",
"Drinking bulletproof coffee out of a Yeti tumbler",
"Entering monk mode for the next 90 days",
"Explaining Web3 to my barista",
"Filming a day-in-the-life TikTok",
"Habit-stacking until my calendar looks like a pitch deck",
"Hacking my circadian rhythm",
"Ignoring my hobbies to build generational wealth",
"Launching a newsletter about launching newsletters",
"Listening to a mindset podcast in the shower",
"Making a vision board and calling it product-market fit",
"Making sure every minute is either content or conversion",
"Maximizing my dopamine baseline",
"Monetizing my morning routine one sponsored post at a time",
"Negotiating with my calendar like it's an investor term sheet",
"Outsourcing my sleep to a virtual assistant",
"Outsourcing my weaknesses and invoicing my strengths",
"Outworking everyone in the room",
"Pitching a side hustle to my friends like it's a seed round",
"Planning the IPO of my personal brand before the first meeting",
"Posting LinkedIn humblebrags while the rest of the world sleeps",
"Posting a selfie with an unrelated motivational quote",
"Practicing my alpha handshake",
"Putting \"serial entrepreneur\" in my bio after one Etsy sale",
"Reading a motivational quote and calling it due diligence",
"Reading one book a day on 3x speed",
"Rebranding stress as \"founder energy\"",
"Reminding everyone that sleep is for the weak",
"Renting a Lambo for the mastermind thumbnail",
"Scheduling \"deep work\" so deeply it needs its own calendar",
"Scheduling a mastermind to mastermind my scheduling",
"Selling a course on how to sell courses",
"Sending a \"quick follow-up\" that is neither quick nor a follow-up",
"Setting up a Delaware C-Corp",
"Stacking passive income streams like it's a competitive sport",
"Stacking wins so high the algorithm has no choice but to notice",
"Starting my seventh side hustle",
"Taking a 3am ice bath for maximum ROI",
"Telling people I have the same 24 hours as Beyonce",
"Tracking my steps so I can optimize my hustle per mile",
"Treating every conversation like a sales pitch",
"Treating sleep like a bug in the productivity codebase",
"Treating sleep like a negotiable line item in the budget",
"Turning \"busy\" into a personality trait with measurable outcomes",
"Turning \"just a hobby\" into \"just a revenue stream\"",
"Turning a coffee into a content pillar",
"Turning a hobby into a revenue stream",
"Turning every failure into a case study for the personal brand",
"Turning imposter syndrome into premium newsletter content",
"Turning my life into a case study for future me",
"Turning side projects into keynote material",
"Typing \"Agree?\" in the comment section",
"Waking up at 4:59am to beat the 5am club",
"Writing \"passive income\" on a sticky note and calling it strategy"
```

</details>


### Instagram (77)

| Verb |
|------|
| Curating the grid |
| Double-tapping |
| Deep-liking |
| Posting a photo dump |
| Drafting captions |
| Filtering reality |
| Layering filters |
| Applying the Valencia filter |
| Recording a Reel |
| Trimming a Reel |
| Uploading a Reel |
| Looping clips |
| Designing Reel covers |
| Saving trending audio |
| Filming a transition |
| Browsing the Explore page |
| Tagging friends |
| Geotagging lunch |
| Archiving flops |
| Archiving evidence |
| Unarchiving memories |
| Scheduling posts |
| Batching content |
| Queuing Stories |
| Sharing a Story |
| Adding Story stickers |
| Checking Story views |
| Tapping through Stories |
| Editing highlights |
| Catching golden hour |
| Building a carousel |
| Going live |
| Watching Lives |
| Updating the bio |
| Updating the link in bio |
| Checking insights |
| Counting followers |
| Saving to collections |
| Sharing to Close Friends |
| Curating Close Friends |
| Replying to DMs |
| Checking message requests |
| Unsending a message |
| Leaving it on seen |
| Polling followers |
| Soft-launching |
| Hard-launching |
| Muting everyone |
| Restricting strangers |
| Blocking bots |
| Ghosting spam |
| Pinning a comment |
| Deleting negative comments |
| Leaving a heart |
| Reacting with fire |
| Stalking profiles |
| Lurking discreetly |
| Staging food pics |
| Framing brunch |
| Faking a candid |
| Retouching selfies |
| Cropping distractions |
| Deleting drafts |
| Hiding like counts |
| Toggling quiet mode |
| Unboxing PR packages |
| Negotiating brand deals |
| Disclosing sponsorships |
| Running a finsta |
| Following back |
| Unfollowing quietly |
| Buying fake followers |
| Humblebragging |
| Photobombing |
| Regramming |
| Screenshotting the Story |
| Posting a thirst trap |

<details>
<summary>Copy as list</summary>

```
"Curating the grid",
"Double-tapping",
"Deep-liking",
"Posting a photo dump",
"Drafting captions",
"Filtering reality",
"Layering filters",
"Applying the Valencia filter",
"Recording a Reel",
"Trimming a Reel",
"Uploading a Reel",
"Looping clips",
"Designing Reel covers",
"Saving trending audio",
"Filming a transition",
"Browsing the Explore page",
"Tagging friends",
"Geotagging lunch",
"Archiving flops",
"Archiving evidence",
"Unarchiving memories",
"Scheduling posts",
"Batching content",
"Queuing Stories",
"Sharing a Story",
"Adding Story stickers",
"Checking Story views",
"Tapping through Stories",
"Editing highlights",
"Catching golden hour",
"Building a carousel",
"Going live",
"Watching Lives",
"Updating the bio",
"Updating the link in bio",
"Checking insights",
"Counting followers",
"Saving to collections",
"Sharing to Close Friends",
"Curating Close Friends",
"Replying to DMs",
"Checking message requests",
"Unsending a message",
"Leaving it on seen",
"Polling followers",
"Soft-launching",
"Hard-launching",
"Muting everyone",
"Restricting strangers",
"Blocking bots",
"Ghosting spam",
"Pinning a comment",
"Deleting negative comments",
"Leaving a heart",
"Reacting with fire",
"Stalking profiles",
"Lurking discreetly",
"Staging food pics",
"Framing brunch",
"Faking a candid",
"Retouching selfies",
"Cropping distractions",
"Deleting drafts",
"Hiding like counts",
"Toggling quiet mode",
"Unboxing PR packages",
"Negotiating brand deals",
"Disclosing sponsorships",
"Running a finsta",
"Following back",
"Unfollowing quietly",
"Buying fake followers",
"Humblebragging",
"Photobombing",
"Regramming",
"Screenshotting the Story",
"Posting a thirst trap"
```

</details>


### Instagram Phrases (123)

Link in bio — for when Claude is curating the grid, chasing golden hour, and waiting a respectable 30 seconds before liking back.

| Verb |
|------|
| Retaking the selfie for the 47th time |
| Waiting 30 seconds before liking back so it doesn't look desperate |
| Writing a caption longer than the pull request description |
| Cropping until the composition finally compiles |
| Adding one more filter because staging still looks off |
| Deciding which photo-dump slide is the main character |
| Pretending the finsta is "just for close friends" |
| Crafting a bio that works harder than the README |
| Actually putting a working link in bio |
| Liking grandma's 2019 post to stay humble |
| Watching one Reel until the Explore page knows too much |
| Scheduling the post like a carefully timed cron job |
| Soft-launching with mysterious Story framing |
| Hard-launching with more production value than the product launch |
| Going live and immediately forgetting the point |
| Replying "this" like it's a stamped PR approval |
| Building a carousel with a full three-act structure |
| Archiving the post that did not hit different |
| Adding a location so the algorithm knows we went outside |
| Double-tapping before the brain finishes loading |
| Writing hashtags, then deleting them out of dignity |
| Checking who unfollowed like reading overnight error logs |
| Posing the food before it hits a cold race condition |
| Waiting for golden hour the way we wait for CI to pass |
| Curating the grid until every row passes the vibe check |
| Sending a Close Friends Story that is basically a monologue |
| Drafting eight captions and shipping the first one anyway |
| Trying to make the Reel loop as seamless as while (true) |
| Negotiating the brand deal entirely in DMs |
| Screenshotting the like count before it fluctuates |
| Pinning the comment that best supports the narrative |
| Stalking an old classmate's grid for "research" |
| Choosing the Reel cover with more care than the commit message |
| Pretending the low-engagement post was a limited drop |
| Aligning flat lays until the aesthetic finally lints clean |
| Saving posts to collections like starring important repos |
| Polling the audience because decisions are hard |
| Updating the bio after the fifth identity refactor |
| Trimming the Reel down to pure signal, no fluff |
| Replying to comments faster than production alerts |
| Plating the meal solely for the grid, hunger secondary |
| Sharing to Close Friends what will never hit main |
| Accidentally liking a 2014 post while deep-stalking a bug |
| Adding "link in bio" to the pull request description |
| Curating an aesthetic photo dump of terminal errors |
| Checking who viewed the Story instead of the error logs |
| Blaming the shadowban when the code refuses to compile |
| Practicing a shocked face for the unboxing of this new API |
| Archiving old code like it's a post-breakup phase |
| Wondering if the repo qualifies for Close Friends |
| Typing and untyping a DM so the bubble keeps bouncing |
| Hunting for the trending audio that will fix this syntax error |
| Switching to the dev finsta to vent about imposter syndrome |
| Adjusting the ring light before pushing to production |
| Apologizing for being MIA on Stories because of a merge conflict |
| Commenting "🔥🔥👏" on a coworker's commit |
| Convincing the algorithm that messy code is aesthetically pleasing |
| Searching for a filter that hides the hackathon dark circles |
| Treating the contribution graph like a strict content calendar |
| Pretending this feature is a paid partnership with caffeine |
| Getting left on read by the backend server |
| Hiding the like count on the failing tests |
| Accidentally viewing a competitor's Story from the main account |
| Pinning the one comment that says "It works on my machine!" |
| Staging a perfectly messy desk for a coding time-lapse Reel |
| Angling for a brand deal with a mechanical keyboard company |
| Answering feature requests with "Drop a question in the sticker box!" |
| Pointing at empty space for a coding tutorial Reel |
| Wondering if a new bio font will fix the build |
| Pointing the link in bio straight at the stack trace |
| Announcing a rebrand after changing the formatter settings |
| Apologizing in a Notes app screenshot for breaking main |
| Leaving a cryptic quote in the caption to mask the confusion |
| Cropping the spaghetti code out of the screenshot |
| Going live to apologize for the unhandled exception |
| Unfollowing old dependencies to keep the feed curated |
| Realizing Close Friends is just three bots and a test account |
| Pretending the candid photo was not extensively directed |
| Rearranging the grid like it is a production database |
| Deploying the caption to production with one known typo |
| Choosing between witty, mysterious, and just an emoji |
| Adding a subtle filter at maximum intensity |
| Applying film grain to a photo taken six seconds ago |
| Cropping out the friend who knows too much |
| Picking a Reel sound before it becomes embarrassing |
| Trimming seven seconds of footage for three hours |
| Splitting one thought across a ten-slide carousel |
| Turning an ordinary weekend into a cinematic photo dump |
| Hiding the Story from coworkers, relatives, and consequences |
| Updating Close Friends after the latest organizational restructure |
| Posting to the green circle with plausible deniability |
| Checking the Story viewers in an extremely normal order |
| Watching a Live while avoiding accidental participation |
| Commenting "first" despite being visibly seventeenth |
| Decoding whether "😍🔥" requires a response |
| Opening the DM and immediately forgetting how language works |
| Sending a post instead of expressing an actual emotion |
| Investigating a crush's tagged photos with forensic precision |
| Accidentally liking a post from 2017 and considering relocation |
| Switching to the finsta before sharing the real patch notes |
| Writing a bio that says nothing in exactly 150 characters |
| Replacing the link in bio and breaking three tracking parameters |
| Negotiating a brand deal for exposure to more exposure |
| Labeling the sponsorship before the comments do |
| Checking insights as if the numbers might apologize |
| Blaming the engagement dip on an undocumented algorithm update |
| Asking the algorithm nicely to review the pull request |
| Losing one follower and initiating incident response |
| Gaining twelve followers who all sell crypto |
| Hiding like counts and then checking every single one |
| Photographing the food until everyone else has finished eating |
| Racing golden hour with nine percent battery |
| Saving the post to a collection called "Actually Doing This" |
| Resolving a merge conflict between Valencia and Clarendon |
| Captioning a sunset #nofilter (there was a filter) |
| Opening Instagram to check one thing and resurfacing 40 minutes later |
| Tapping through Stories at the speed of a code review |
| Leaving the DM on seen until the tests pass |
| Liking, unliking, and re-liking the same post |
| Asking the group chat which photo to post |
| Moving thirty hashtags into the first comment |
| Posting a mirror selfie with the laptop open for credibility |
| Screenshotting the Story straight to the group chat |

<details>
<summary>Copy as list</summary>

```
"Retaking the selfie for the 47th time",
"Waiting 30 seconds before liking back so it doesn't look desperate",
"Writing a caption longer than the pull request description",
"Cropping until the composition finally compiles",
"Adding one more filter because staging still looks off",
"Deciding which photo-dump slide is the main character",
"Pretending the finsta is \"just for close friends\"",
"Crafting a bio that works harder than the README",
"Actually putting a working link in bio",
"Liking grandma's 2019 post to stay humble",
"Watching one Reel until the Explore page knows too much",
"Scheduling the post like a carefully timed cron job",
"Soft-launching with mysterious Story framing",
"Hard-launching with more production value than the product launch",
"Going live and immediately forgetting the point",
"Replying \"this\" like it's a stamped PR approval",
"Building a carousel with a full three-act structure",
"Archiving the post that did not hit different",
"Adding a location so the algorithm knows we went outside",
"Double-tapping before the brain finishes loading",
"Writing hashtags, then deleting them out of dignity",
"Checking who unfollowed like reading overnight error logs",
"Posing the food before it hits a cold race condition",
"Waiting for golden hour the way we wait for CI to pass",
"Curating the grid until every row passes the vibe check",
"Sending a Close Friends Story that is basically a monologue",
"Drafting eight captions and shipping the first one anyway",
"Trying to make the Reel loop as seamless as while (true)",
"Negotiating the brand deal entirely in DMs",
"Screenshotting the like count before it fluctuates",
"Pinning the comment that best supports the narrative",
"Stalking an old classmate's grid for \"research\"",
"Choosing the Reel cover with more care than the commit message",
"Pretending the low-engagement post was a limited drop",
"Aligning flat lays until the aesthetic finally lints clean",
"Saving posts to collections like starring important repos",
"Polling the audience because decisions are hard",
"Updating the bio after the fifth identity refactor",
"Trimming the Reel down to pure signal, no fluff",
"Replying to comments faster than production alerts",
"Plating the meal solely for the grid, hunger secondary",
"Sharing to Close Friends what will never hit main",
"Accidentally liking a 2014 post while deep-stalking a bug",
"Adding \"link in bio\" to the pull request description",
"Curating an aesthetic photo dump of terminal errors",
"Checking who viewed the Story instead of the error logs",
"Blaming the shadowban when the code refuses to compile",
"Practicing a shocked face for the unboxing of this new API",
"Archiving old code like it's a post-breakup phase",
"Wondering if the repo qualifies for Close Friends",
"Typing and untyping a DM so the bubble keeps bouncing",
"Hunting for the trending audio that will fix this syntax error",
"Switching to the dev finsta to vent about imposter syndrome",
"Adjusting the ring light before pushing to production",
"Apologizing for being MIA on Stories because of a merge conflict",
"Commenting \"🔥🔥👏\" on a coworker's commit",
"Convincing the algorithm that messy code is aesthetically pleasing",
"Searching for a filter that hides the hackathon dark circles",
"Treating the contribution graph like a strict content calendar",
"Pretending this feature is a paid partnership with caffeine",
"Getting left on read by the backend server",
"Hiding the like count on the failing tests",
"Accidentally viewing a competitor's Story from the main account",
"Pinning the one comment that says \"It works on my machine!\"",
"Staging a perfectly messy desk for a coding time-lapse Reel",
"Angling for a brand deal with a mechanical keyboard company",
"Answering feature requests with \"Drop a question in the sticker box!\"",
"Pointing at empty space for a coding tutorial Reel",
"Wondering if a new bio font will fix the build",
"Pointing the link in bio straight at the stack trace",
"Announcing a rebrand after changing the formatter settings",
"Apologizing in a Notes app screenshot for breaking main",
"Leaving a cryptic quote in the caption to mask the confusion",
"Cropping the spaghetti code out of the screenshot",
"Going live to apologize for the unhandled exception",
"Unfollowing old dependencies to keep the feed curated",
"Realizing Close Friends is just three bots and a test account",
"Pretending the candid photo was not extensively directed",
"Rearranging the grid like it is a production database",
"Deploying the caption to production with one known typo",
"Choosing between witty, mysterious, and just an emoji",
"Adding a subtle filter at maximum intensity",
"Applying film grain to a photo taken six seconds ago",
"Cropping out the friend who knows too much",
"Picking a Reel sound before it becomes embarrassing",
"Trimming seven seconds of footage for three hours",
"Splitting one thought across a ten-slide carousel",
"Turning an ordinary weekend into a cinematic photo dump",
"Hiding the Story from coworkers, relatives, and consequences",
"Updating Close Friends after the latest organizational restructure",
"Posting to the green circle with plausible deniability",
"Checking the Story viewers in an extremely normal order",
"Watching a Live while avoiding accidental participation",
"Commenting \"first\" despite being visibly seventeenth",
"Decoding whether \"😍🔥\" requires a response",
"Opening the DM and immediately forgetting how language works",
"Sending a post instead of expressing an actual emotion",
"Investigating a crush's tagged photos with forensic precision",
"Accidentally liking a post from 2017 and considering relocation",
"Switching to the finsta before sharing the real patch notes",
"Writing a bio that says nothing in exactly 150 characters",
"Replacing the link in bio and breaking three tracking parameters",
"Negotiating a brand deal for exposure to more exposure",
"Labeling the sponsorship before the comments do",
"Checking insights as if the numbers might apologize",
"Blaming the engagement dip on an undocumented algorithm update",
"Asking the algorithm nicely to review the pull request",
"Losing one follower and initiating incident response",
"Gaining twelve followers who all sell crypto",
"Hiding like counts and then checking every single one",
"Photographing the food until everyone else has finished eating",
"Racing golden hour with nine percent battery",
"Saving the post to a collection called \"Actually Doing This\"",
"Resolving a merge conflict between Valencia and Clarendon",
"Captioning a sunset #nofilter (there was a filter)",
"Opening Instagram to check one thing and resurfacing 40 minutes later",
"Tapping through Stories at the speed of a code review",
"Leaving the DM on seen until the tests pass",
"Liking, unliking, and re-liking the same post",
"Asking the group chat which photo to post",
"Moving thirty hashtags into the first comment",
"Posting a mirror selfie with the laptop open for credibility",
"Screenshotting the Story straight to the group chat"
```

</details>


### James Bond (10)

| Verb |
|------|
| Shaking, not stirring |
| Tinkering in Q Branch |
| Driving the Aston Martin |
| Introducing 007 |
| Goldfingering |
| Bonding |
| Strutting in a tuxedo |
| Dropping one liners |
| Playing Casino Royale |
| Flirting with Moneypenny |

<details>
<summary>Copy as list</summary>

```
"Shaking, not stirring",
"Tinkering in Q Branch",
"Driving the Aston Martin",
"Introducing 007",
"Goldfingering",
"Bonding",
"Strutting in a tuxedo",
"Dropping one liners",
"Playing Casino Royale",
"Flirting with Moneypenny"
```

</details>


### Jungle / Rainforest (11)

| Verb |
|------|
| Swinging on vines |
| Hopping through the canopy |
| Calling like a toucan |
| Chattering like a monkey |
| Stalking like a jaguar |
| Dodging anacondas |
| Chorusing with the frogs |
| Plunging down the waterfall |
| Fluttering like a butterfly |
| Rafting the river |
| Blooming like an orchid |

<details>
<summary>Copy as list</summary>

```
"Swinging on vines",
"Hopping through the canopy",
"Calling like a toucan",
"Chattering like a monkey",
"Stalking like a jaguar",
"Dodging anacondas",
"Chorusing with the frogs",
"Plunging down the waterfall",
"Fluttering like a butterfly",
"Rafting the river",
"Blooming like an orchid"
```

</details>


### Jurassic Park (10)

| Verb |
|------|
| Stalking raptors |
| Life finding a way |
| Roaring like a T-Rex |
| Cloning dinos |
| Pondering chaos theory |
| Outsmarting raptors |
| Extracting DNA from amber |
| Sparing no expense |
| Hunting in a raptor pack |
| Escaping the island |

<details>
<summary>Copy as list</summary>

```
"Stalking raptors",
"Life finding a way",
"Roaring like a T-Rex",
"Cloning dinos",
"Pondering chaos theory",
"Outsmarting raptors",
"Extracting DNA from amber",
"Sparing no expense",
"Hunting in a raptor pack",
"Escaping the island"
```

</details>


### Kaomoji (185)

| Verb |
|------|
| `(｡◕‿◕｡)` |
| `(◕‿◕)` |
| `(◕‿◕✿)` |
| `(◕ᴗ◕✿)` |
| `(✿◠‿◠)` |
| `(* ^ ω ^)` |
| `(o^▽^o)` |
| `` ( ´ ▽ ` ) `` |
| `(＾▽＾)` |
| `ヾ(＾∇＾)` |
| `(≧◡≦)` |
| `(*≧ω≦*)` |
| `(´∀｀)` |
| `(￣▽￣)` |
| `(*´▽｀*)` |
| `` ( ´ ▽ ` )b `` |
| `(・∀・)` |
| `(*´ω｀*)` |
| `` ( ´ ω ` ) `` |
| `(｡･ω･｡)` |
| `(・ω・)` |
| `` (´｡• ᵕ •｡`) ♡ `` |
| `` ( ´ ꒳ ` ) `` |
| `( ˶ˆ꒳ˆ˵ )` |
| `(^人^)` |
| `` ♪(´ε` ) `` |
| `＼(＾▽＾)／` |
| `(ﾉ◕ヮ◕)ﾉ*:･ﾟ✧` |
| `☆*:.｡.o(≧▽≦)o.｡.:*☆` |
| `٩(◕‿◕｡)۶` |
| `٩(๑❛ᴗ❛๑)۶` |
| `ヽ(>∀<☆)☆` |
| `(★ω★)` |
| `( ﾟヮﾟ)` |
| `( ˘⌣˘)♡` |
| `( ˘⌣˘)♡(˘⌣˘ )` |
| `(っ˘з(˘⌣˘ )` |
| `(♡-_-♡)` |
| `(❤ω❤)` |
| `(灬º‿º灬)♡` |
| `( ˘ ³˘)♥` |
| `(✿ ♥‿♥)` |
| `(♡μ_μ)` |
| `( ´∀｀)ノ～ ♡` |
| `(*♡∀♡)` |
| `(｡♥‿♥｡)` |
| `( ˘͈ ᵕ ˘͈ )` |
| `(ღ˘⌣˘ღ)` |
| `( *¯ ³¯*)` |
| `(⁄ ⁄>⁄ ▽ ⁄<⁄ ⁄)` |
| `(｡・//ε//・｡)` |
| `(◡‿◡ *)` |
| `(*/ω＼*)` |
| `(⁄ ⁄•⁄ω⁄•⁄ ⁄)` |
| `(¬‿¬)` |
| `( ͡° ͜ʖ ͡°)` |
| `(˵ ͡° ͜ʖ ͡°˵)` |
| `( ͡~ ͜ʖ ͡°)` |
| `( ° ͜ʖ °)` |
| `( ಠ ͜ʖ ಠ)` |
| `( ‾ʖ̫‾)` |
| `(⌐■_■)` |
| `( •_•)>⌐■-■` |
| `(￣y▽￣)╭` |
| `( ˘ω˘ )` |
| `( ﾟ,_ゝﾟ)` |
| `(•̀ᴗ•́)و` |
| `( •̀ω•́ )` |
| `(￣ω￣)` |
| `(´ー｀)` |
| `(っ ͡° ͜ʖ ͡°ς)` |
| `(◔_◔)` |
| `(¬_¬)` |
| `ಠ_ಠ` |
| `◉_◉` |
| `(⊙_⊙)` |
| `` (´･_･`) `` |
| `(・_・ヾ` |
| `(・-・*)?` |
| `(￣～￣;)` |
| `(ﾟДﾟ? )` |
| `( ˙-˙ )` |
| `(・_・;)` |
| `(눈_눈)` |
| `(｡•́︿•̀｡)` |
| `(╥﹏╥)` |
| `(T_T)` |
| `(｡╯︵╰｡)` |
| `(っ˘̩╭╮˘̩)っ` |
| `( ; ω ; )` |
| `( ; _ ; )` |
| `` (ノД`) `` |
| `` (つω`｡) `` |
| `(个_个)` |
| `(｡T ω T｡)` |
| `( ; ᯅ ; )` |
| `(｡>﹏<｡)` |
| `(ノ_<。)` |
| `｡ﾟ･ (>﹏<) ･ﾟ｡` |
| `( ﾟஇ‸இﾟ)` |
| `(╬ Ò﹏Ó)` |
| `(ノ°益°)ノ` |
| `(｀皿´)` |
| `(｀Д´)` |
| `( ╬◣ 益 ◢)` |
| `( ⋋_⋌ )` |
| `(҂｀з´)` |
| `(งᵒ̌皿ᵒ̌)ง` |
| `ψ(｀∇´)ψ` |
| `(°ㅂ°╬)` |
| `(=｀ω´=)` |
| `¯\_(ツ)_/¯` |
| `¯\_(⊙_ʖ⊙)_/¯` |
| `┐(￣ヮ￣)┌` |
| `┐(︶▽︶)┌` |
| `╮(￣_￣)╭` |
| `(╯°□°)╯︵ ┻━┻` |
| `(ノಠ益ಠ)ノ彡┻━┻` |
| `(/¯ ◡ ‿ ◡)/¯ ~ ┻━┻` |
| `┬─┬ノ( º _ ºノ)` |
| `(ง •̀_•́)ง` |
| `(づ｡◕‿‿◕｡)づ` |
| `(っಠ‿ಠ)っ` |
| `(☞ﾟヮﾟ)☞` |
| `( ｀д´)b` |
| `( ﾒ｀ω´)ノ` |
| `(/ ﾟДﾟ)/` |
| `( ﾟДﾟ)ﾉ` |
| `( ꒪Д꒪)ノ` |
| `` ( ´ ▽ ` )ﾉ `` |
| `(*ﾟ▽ﾟ)ﾉ` |
| `(・∀・)ノ` |
| `( ﾟヮﾟ)/` |
| `(=^･ω･^=)` |
| `(=^･ｪ･^=)` |
| `(=^･ｪ･^=))ﾉ彡☆` |
| `ฅ^•ﻌ•^ฅ` |
| `ʕ •ᴥ•ʔ` |
| `ʕ ᵔᴥᵔ ʔ` |
| `₍ᐢ. ̫.ᐢ₎` |
| `∪･ω･∪` |
| `(￣(ｴ)￣)` |
| `(・Θ・)` |
| `(￣(00)￣)` |
| `(°ロ°)` |
| `(°o°)` |
| `(o_O)` |
| `(O_O;)` |
| `(゜Д゜;)` |
| `Σ(ﾟДﾟ)` |
| `(ﾟoﾟ〃)` |
| `(∪｡∪)｡｡｡zzZ` |
| `(-_-) zzz` |
| `( ु⁎ᴗ_ᴗ⁎)ु.｡oO` |
| `(´-ω-｀)` |
| `(￣o￣) zzZZ` |
| `(×_×)` |
| `(x_x)⌒☆` |
| `(×﹏×)` |
| `( +_+)` |
| `` _:(´ཀ`」 ∠):_ `` |
| `( _ _ )` |
| `_(:3 」∠)_` |
| `( ˘▽˘)っ` |
| `( ˘▽˘)っ♨` |
| `(*^◇^)_旦` |
| `( 'ч' )` |
| `( ˘з˘)旦` |
| `(*＾-＾)旦` |
| `( ﾟДﾟ)⊃旦` |
| `\|ω・)` |
| `\|ω･)ﾉ` |
| `\|д･)` |
| `\|･ω･)` |
| `\|ू•ᴗ•｡)` |
| `\|･д･｡)` |
| `┬┴┬┴┤(･_├┬┴┬┴` |
| `┬┴┬┴┤( ͡° ͜ʖ├┬┴┬┴` |
| `┬┴┬┴┤･ω･)ﾉ` |
| `` *:ﾟ*｡⋆ฺ(*´◡`) `` |
| `(੭ˊᵕˋ)੭.*･｡ﾟ` |
| `☆⌒(> _ <)` |
| `(ﾉ>ω<)ﾉ :｡･:*:･ﾟ'★,｡･:*:･ﾟ'☆` |
| `ଘ(੭*ˊᵕˋ)੭* ੈ♡‧₊˚` |
| `( ˘ ³˘)─━☆` |

<details>
<summary>Copy as list</summary>

```
"(｡◕‿◕｡)",
"(◕‿◕)",
"(◕‿◕✿)",
"(◕ᴗ◕✿)",
"(✿◠‿◠)",
"(* ^ ω ^)",
"(o^▽^o)",
"( ´ ▽ ` )",
"(＾▽＾)",
"ヾ(＾∇＾)",
"(≧◡≦)",
"(*≧ω≦*)",
"(´∀｀)",
"(￣▽￣)",
"(*´▽｀*)",
"( ´ ▽ ` )b",
"(・∀・)",
"(*´ω｀*)",
"( ´ ω ` )",
"(｡･ω･｡)",
"(・ω・)",
"(´｡• ᵕ •｡`) ♡",
"( ´ ꒳ ` )",
"( ˶ˆ꒳ˆ˵ )",
"(^人^)",
"♪(´ε` )",
"＼(＾▽＾)／",
"(ﾉ◕ヮ◕)ﾉ*:･ﾟ✧",
"☆*:.｡.o(≧▽≦)o.｡.:*☆",
"٩(◕‿◕｡)۶",
"٩(๑❛ᴗ❛๑)۶",
"ヽ(>∀<☆)☆",
"(★ω★)",
"( ﾟヮﾟ)",
"( ˘⌣˘)♡",
"( ˘⌣˘)♡(˘⌣˘ )",
"(っ˘з(˘⌣˘ )",
"(♡-_-♡)",
"(❤ω❤)",
"(灬º‿º灬)♡",
"( ˘ ³˘)♥",
"(✿ ♥‿♥)",
"(♡μ_μ)",
"( ´∀｀)ノ～ ♡",
"(*♡∀♡)",
"(｡♥‿♥｡)",
"( ˘͈ ᵕ ˘͈ )",
"(ღ˘⌣˘ღ)",
"( *¯ ³¯*)",
"(⁄ ⁄>⁄ ▽ ⁄<⁄ ⁄)",
"(｡・//ε//・｡)",
"(◡‿◡ *)",
"(*/ω＼*)",
"(⁄ ⁄•⁄ω⁄•⁄ ⁄)",
"(¬‿¬)",
"( ͡° ͜ʖ ͡°)",
"(˵ ͡° ͜ʖ ͡°˵)",
"( ͡~ ͜ʖ ͡°)",
"( ° ͜ʖ °)",
"( ಠ ͜ʖ ಠ)",
"( ‾ʖ̫‾)",
"(⌐■_■)",
"( •_•)>⌐■-■",
"(￣y▽￣)╭",
"( ˘ω˘ )",
"( ﾟ,_ゝﾟ)",
"(•̀ᴗ•́)و",
"( •̀ω•́ )",
"(￣ω￣)",
"(´ー｀)",
"(っ ͡° ͜ʖ ͡°ς)",
"(◔_◔)",
"(¬_¬)",
"ಠ_ಠ",
"◉_◉",
"(⊙_⊙)",
"(´･_･`)",
"(・_・ヾ",
"(・-・*)?",
"(￣～￣;)",
"(ﾟДﾟ? )",
"( ˙-˙ )",
"(・_・;)",
"(눈_눈)",
"(｡•́︿•̀｡)",
"(╥﹏╥)",
"(T_T)",
"(｡╯︵╰｡)",
"(っ˘̩╭╮˘̩)っ",
"( ; ω ; )",
"( ; _ ; )",
"(ノД`)",
"(つω`｡)",
"(个_个)",
"(｡T ω T｡)",
"( ; ᯅ ; )",
"(｡>﹏<｡)",
"(ノ_<。)",
"｡ﾟ･ (>﹏<) ･ﾟ｡",
"( ﾟஇ‸இﾟ)",
"(╬ Ò﹏Ó)",
"(ノ°益°)ノ",
"(｀皿´)",
"(｀Д´)",
"( ╬◣ 益 ◢)",
"( ⋋_⋌ )",
"(҂｀з´)",
"(งᵒ̌皿ᵒ̌)ง",
"ψ(｀∇´)ψ",
"(°ㅂ°╬)",
"(=｀ω´=)",
"¯\\_(ツ)_/¯",
"¯\\_(⊙_ʖ⊙)_/¯",
"┐(￣ヮ￣)┌",
"┐(︶▽︶)┌",
"╮(￣_￣)╭",
"(╯°□°)╯︵ ┻━┻",
"(ノಠ益ಠ)ノ彡┻━┻",
"(/¯ ◡ ‿ ◡)/¯ ~ ┻━┻",
"┬─┬ノ( º _ ºノ)",
"(ง •̀_•́)ง",
"(づ｡◕‿‿◕｡)づ",
"(っಠ‿ಠ)っ",
"(☞ﾟヮﾟ)☞",
"( ｀д´)b",
"( ﾒ｀ω´)ノ",
"(/ ﾟДﾟ)/",
"( ﾟДﾟ)ﾉ",
"( ꒪Д꒪)ノ",
"( ´ ▽ ` )ﾉ",
"(*ﾟ▽ﾟ)ﾉ",
"(・∀・)ノ",
"( ﾟヮﾟ)/",
"(=^･ω･^=)",
"(=^･ｪ･^=)",
"(=^･ｪ･^=))ﾉ彡☆",
"ฅ^•ﻌ•^ฅ",
"ʕ •ᴥ•ʔ",
"ʕ ᵔᴥᵔ ʔ",
"₍ᐢ. ̫.ᐢ₎",
"∪･ω･∪",
"(￣(ｴ)￣)",
"(・Θ・)",
"(￣(00)￣)",
"(°ロ°)",
"(°o°)",
"(o_O)",
"(O_O;)",
"(゜Д゜;)",
"Σ(ﾟДﾟ)",
"(ﾟoﾟ〃)",
"(∪｡∪)｡｡｡zzZ",
"(-_-) zzz",
"( ु⁎ᴗ_ᴗ⁎)ु.｡oO",
"(´-ω-｀)",
"(￣o￣) zzZZ",
"(×_×)",
"(x_x)⌒☆",
"(×﹏×)",
"( +_+)",
"_:(´ཀ`」 ∠):_",
"( _ _ )",
"_(:3 」∠)_",
"( ˘▽˘)っ",
"( ˘▽˘)っ♨",
"(*^◇^)_旦",
"( 'ч' )",
"( ˘з˘)旦",
"(*＾-＾)旦",
"( ﾟДﾟ)⊃旦",
"|ω・)",
"|ω･)ﾉ",
"|д･)",
"|･ω･)",
"|ू•ᴗ•｡)",
"|･д･｡)",
"┬┴┬┴┤(･_├┬┴┬┴",
"┬┴┬┴┤( ͡° ͜ʖ├┬┴┬┴",
"┬┴┬┴┤･ω･)ﾉ",
"*:ﾟ*｡⋆ฺ(*´◡`)",
"(੭ˊᵕˋ)੭.*･｡ﾟ",
"☆⌒(> _ <)",
"(ﾉ>ω<)ﾉ :｡･:*:･ﾟ'★,｡･:*:･ﾟ'☆",
"ଘ(੭*ˊᵕˋ)੭* ੈ♡‧₊˚",
"( ˘ ³˘)─━☆"
```

</details>


### Kitchen Nightmares (80)

Cooking meets code rage — Gordon Ramsay energy in every spinner tick.

| Verb |
|------|
| It's raw... the data |
| Where's the error sauce |
| Finally, some good clean code |
| This code is frozen, not fresh |
| Shut it down, shut it all down |
| You call this a function |
| The deployment is burnt to a crisp |
| Get out of my kitchen terminal |
| Two deploys, one pan |
| The code has no seasoning |
| Beautifully plated, zero flavor |
| Back to basics, back to main |
| That merge was undercooked |
| An idiot sandwich of dependencies |
| Taste it before you ship it |
| The pipeline is stone cold |
| This repo is a dumpster fire |
| Lamb sauce not found, 404 |
| One star, would not deploy again |
| Absolute donkey of an algorithm |
| What are you even deploying? |
| Too many cooks in the code |
| Cross-contamination in the branches |
| Microwaving that pull request |
| Prepping the database for disaster |
| Service! The server is down! |
| This module is absolute rubbish! |
| Compile it properly, you muppet! |
| Out of the frying pan, into production |
| Following a broken recipe for success |
| Expired dependencies in the package |
| The refactor heat is on |
| What a mess of a codebase! |
| I'm walking out on this repository |
| The documentation is bone dry |
| Need a fresh install, not this muck |
| Throw it in the code sink! |
| You've ruined the entire API! |
| Pull the fire alarm on this feature |
| Ready for deployment, chef? |
| Reheating last night's commits |
| Plating the patch with precision |
| Whisking tests until they pass |
| Simmering the build on low heat |
| Chopping legacy code into bits |
| Deglazing logs for real errors |
| Refactoring like a proper brigade |
| Proofing the release in staging |
| Scraping the pan of tech debt |
| Garnishing the UI with sanity |
| Basting the API with retries |
| Cleaning the grease off the stacktrace |
| Portioning memory before it spills |
| Sending the bugs back to the pass |
| Seasoning the config to taste |
| Turning down the heat on prod |
| Sharpening knives and lint rules |
| Tossing spaghetti code in the bin |
| Flambéing flaky tests into ash |
| Running the kitchen, CI on time |
| Infinite loop linguine |
| Memory leak meatloaf |
| Null nightmare entrée |
| Off-by-one onions |
| Janky JavaScript jam |
| Lazy loading lettuce |
| Handler hell heating |
| Feature flag fumble |
| Stack smash stew |
| Thread thrashing tripe |
| Runtime rage rising |
| Query quicker, donut |
| Schema searing sins |
| Prop parsing putrid |
| State slicing shoddy |
| Hook horror show |
| Cache congealed cold |
| Build bash blender |
| Lint limp lasagne |
| Fork fiasco frozen |

<details>
<summary>Copy as list</summary>

```
"It's raw... the data",
"Where's the error sauce",
"Finally, some good clean code",
"This code is frozen, not fresh",
"Shut it down, shut it all down",
"You call this a function",
"The deployment is burnt to a crisp",
"Get out of my kitchen terminal",
"Two deploys, one pan",
"The code has no seasoning",
"Beautifully plated, zero flavor",
"Back to basics, back to main",
"That merge was undercooked",
"An idiot sandwich of dependencies",
"Taste it before you ship it",
"The pipeline is stone cold",
"This repo is a dumpster fire",
"Lamb sauce not found, 404",
"One star, would not deploy again",
"Absolute donkey of an algorithm",
"What are you even deploying?",
"Too many cooks in the code",
"Cross-contamination in the branches",
"Microwaving that pull request",
"Prepping the database for disaster",
"Service! The server is down!",
"This module is absolute rubbish!",
"Compile it properly, you muppet!",
"Out of the frying pan, into production",
"Following a broken recipe for success",
"Expired dependencies in the package",
"The refactor heat is on",
"What a mess of a codebase!",
"I'm walking out on this repository",
"The documentation is bone dry",
"Need a fresh install, not this muck",
"Throw it in the code sink!",
"You've ruined the entire API!",
"Pull the fire alarm on this feature",
"Ready for deployment, chef?",
"Reheating last night's commits",
"Plating the patch with precision",
"Whisking tests until they pass",
"Simmering the build on low heat",
"Chopping legacy code into bits",
"Deglazing logs for real errors",
"Refactoring like a proper brigade",
"Proofing the release in staging",
"Scraping the pan of tech debt",
"Garnishing the UI with sanity",
"Basting the API with retries",
"Cleaning the grease off the stacktrace",
"Portioning memory before it spills",
"Sending the bugs back to the pass",
"Seasoning the config to taste",
"Turning down the heat on prod",
"Sharpening knives and lint rules",
"Tossing spaghetti code in the bin",
"Flambéing flaky tests into ash",
"Running the kitchen, CI on time",
"Infinite loop linguine",
"Memory leak meatloaf",
"Null nightmare entrée",
"Off-by-one onions",
"Janky JavaScript jam",
"Lazy loading lettuce",
"Handler hell heating",
"Feature flag fumble",
"Stack smash stew",
"Thread thrashing tripe",
"Runtime rage rising",
"Query quicker, donut",
"Schema searing sins",
"Prop parsing putrid",
"State slicing shoddy",
"Hook horror show",
"Cache congealed cold",
"Build bash blender",
"Lint limp lasagne",
"Fork fiasco frozen"
```

</details>


### Knitting / Textile (11)

| Verb |
|------|
| Crocheting |
| Weaving on the loom |
| Yarn-bombing |
| Purling |
| Casting-on |
| Twisting cables |
| Felting |
| Quilting |
| Winding the bobbin |
| Knitting a swatch |
| Reading the pattern |

<details>
<summary>Copy as list</summary>

```
"Crocheting",
"Weaving on the loom",
"Yarn-bombing",
"Purling",
"Casting-on",
"Twisting cables",
"Felting",
"Quilting",
"Winding the bobbin",
"Knitting a swatch",
"Reading the pattern"
```

</details>


### Letterkenny (74)

| Verb |
|------|
| Choring |
| Pitter-pattering |
| Hay-baling |
| Ten-fouring |
| Figuring |
| Alleging |
| Dart-ripping |
| Puppers-cracking |
| Whisky-sipping |
| Soft-yessing |
| Hard-noing |
| Back-to-backing |
| Super-softing |
| Dance-fighting |
| Sister-guarding |
| Produce-stacking |
| Stand-tending |
| Porch-sitting |
| Skidding |
| Fellowshipping |
| Jiving |
| Texas-sizing |
| Barn-working |
| Donnybrooking |
| Chucking knucks |
| Shirt-tucking |
| Sleeve-rolling |
| Stone-picking |
| Raving |
| Preaching |
| Trash-can-kicking |
| Leg-daying |
| Scrap-planning |
| Laneway-defending |
| Goose-protecting |
| Mumbling |
| Barn-building |
| Scrapping |
| Appreciating |
| Harvesting |
| Pitchforking |
| Glaring |
| Bantering |
| Yielding |
| Ostrich-alleging |
| Beat-dropping |
| Degen-deflecting |
| Birthday-softening |
| To-be-fairing |
| Squaring up |
| Tarping |
| Fence-mending |
| Tractoring |
| Plaid-wearing |
| Bale-stacking |
| Bale-chucking |
| Toasting |
| Duking it out |
| Hard-passing |
| Plowing |
| Seeding |
| Mowing |
| Tilling |
| Buying rounds |
| Spelling |
| Puck-fetching |
| Dart-bumming |
| Tarp-tugging |
| Shed-sitting |
| Fighting |
| Twenty-percenting |
| Laneway-standing |
| Hero-avoiding |
| Ostrich-farming |

<details>
<summary>Copy as list</summary>

```
"Choring",
"Pitter-pattering",
"Hay-baling",
"Ten-fouring",
"Figuring",
"Alleging",
"Dart-ripping",
"Puppers-cracking",
"Whisky-sipping",
"Soft-yessing",
"Hard-noing",
"Back-to-backing",
"Super-softing",
"Dance-fighting",
"Sister-guarding",
"Produce-stacking",
"Stand-tending",
"Porch-sitting",
"Skidding",
"Fellowshipping",
"Jiving",
"Texas-sizing",
"Barn-working",
"Donnybrooking",
"Chucking knucks",
"Shirt-tucking",
"Sleeve-rolling",
"Stone-picking",
"Raving",
"Preaching",
"Trash-can-kicking",
"Leg-daying",
"Scrap-planning",
"Laneway-defending",
"Goose-protecting",
"Mumbling",
"Barn-building",
"Scrapping",
"Appreciating",
"Harvesting",
"Pitchforking",
"Glaring",
"Bantering",
"Yielding",
"Ostrich-alleging",
"Beat-dropping",
"Degen-deflecting",
"Birthday-softening",
"To-be-fairing",
"Squaring up",
"Tarping",
"Fence-mending",
"Tractoring",
"Plaid-wearing",
"Bale-stacking",
"Bale-chucking",
"Toasting",
"Duking it out",
"Hard-passing",
"Plowing",
"Seeding",
"Mowing",
"Tilling",
"Buying rounds",
"Spelling",
"Puck-fetching",
"Dart-bumming",
"Tarp-tugging",
"Shed-sitting",
"Fighting",
"Twenty-percenting",
"Laneway-standing",
"Hero-avoiding",
"Ostrich-farming"
```

</details>


### Letterkenny Phrases (92)

Hicks, skids, hockey players, and Christians — pitter patter, let's get at 'er.

| Verb |
|------|
| Pitter patter, let's get at 'er |
| Getting at 'er |
| How are ya now? |
| Good 'n you? Not so bad |
| Saying "to be fair" in unison |
| Giving a Texas-sized 10-4 |
| Figuring it out |
| Allegedly |
| Delivering a hard no |
| Offering a soft yes |
| Taking about 20% off there |
| Appreciating that about you |
| Asking what you appreciates about me |
| Wheel, snipe, celly, boys |
| Doing it ferda boys |
| Telling you not to be a hero |
| Getting yer hands off my sister |
| Knowing yer gonna get it |
| Having a great day for hay |
| Planning a super soft birthday |
| Winning back to back to back |
| Asking if you wanna go |
| Ripping a dart on the porch |
| Yelling "Bonnie McMurray!" |
| Fighting at the Ag Hall dance |
| Allegedly chasing a sick ostrich |
| Kicking a trash can like Coach |
| Protecting the majestic Canada goose |
| Raving with the skids |
| Buying darts from Tanis |
| Dodging degens from up country |
| Sitting at the produce stand |
| Pouring some Gus N' Bru |
| Popping a cold Puppers |
| Cracking Puppers by the case |
| Tucking in a plaid shirt |
| Grabbing a drink at MoDean's |
| Decoding McMurray's mumbling |
| Avoiding Jivin' Pete today |
| Keeping an eye on Dierks |
| Skipping leg day with the boys |
| Listening to Pastor Glen preach |
| Watching Devon and Roald dance |
| Dodging Gail at the bar |
| Defending the end of the laneway |
| Picking stones on a Sunday |
| Choring with Wayne and Dary |
| Running Reilly and Jonesy's drill |
| Dodging Shoresy's latest chirp |
| Stacking produce at Wayne's stand |
| Squaring up at the end of the laneway |
| Chucking knucks with the degens |
| Rolling up the sleeves |
| Throwing hay bales till dark |
| Telling Squirrely Dan to take 20% off |
| Listening to Squirrely Dan's theories |
| Laughing like Katy |
| Saying "ya, so" like Dary |
| Explaining the plan to Dary twice |
| Watching Stewart and the skids scheme |
| Making a deal with Tanis |
| Two-stepping at the Ag Hall dance |
| Cheersing with Gus N' Bru |
| Giving it a hard pass |
| Waiting on the Ginger and Boots |
| Praying with Glen |
| Playing for the Letterkenny Irish |
| Getting the puck, Jared |
| Spitting before the scrap |
| Toasting the toughest guy in Letterkenny |
| Reminding you there's 5,000 people in Letterkenny |
| Dealing with their problems |
| Choring till the cows come home |
| Yelling "Ferda!" from the bench |
| Pulling a Wayne stare |
| Choring around the farm |
| Cataloguing Letterkenny's problems |
| Tending the produce stand in the rain |
| Sitting on the porch with a Puppers |
| Not fighting on a Sunday |
| Learning big words for the spelling bee |
| Calling everything a Texas-sized 10-4 |
| Signing off with a "figure it out" |
| Asking Dary about the ostriches |
| Keeping the skids off the produce stand |
| Locking down the hard no |
| Doing a super soft birthday, respectfully |
| Stopping the fight at the dance |
| Recruiting the hicks, skids, and hockey players |
| Answering "not so bad" every single time |
| Wondering what Wayne would do |
| Being the toughest guy in Letterkenny |

<details>
<summary>Copy as list</summary>

```
"Pitter patter, let's get at 'er",
"Getting at 'er",
"How are ya now?",
"Good 'n you? Not so bad",
"Saying \"to be fair\" in unison",
"Giving a Texas-sized 10-4",
"Figuring it out",
"Allegedly",
"Delivering a hard no",
"Offering a soft yes",
"Taking about 20% off there",
"Appreciating that about you",
"Asking what you appreciates about me",
"Wheel, snipe, celly, boys",
"Doing it ferda boys",
"Telling you not to be a hero",
"Getting yer hands off my sister",
"Knowing yer gonna get it",
"Having a great day for hay",
"Planning a super soft birthday",
"Winning back to back to back",
"Asking if you wanna go",
"Ripping a dart on the porch",
"Yelling \"Bonnie McMurray!\"",
"Fighting at the Ag Hall dance",
"Allegedly chasing a sick ostrich",
"Kicking a trash can like Coach",
"Protecting the majestic Canada goose",
"Raving with the skids",
"Buying darts from Tanis",
"Dodging degens from up country",
"Sitting at the produce stand",
"Pouring some Gus N' Bru",
"Popping a cold Puppers",
"Cracking Puppers by the case",
"Tucking in a plaid shirt",
"Grabbing a drink at MoDean's",
"Decoding McMurray's mumbling",
"Avoiding Jivin' Pete today",
"Keeping an eye on Dierks",
"Skipping leg day with the boys",
"Listening to Pastor Glen preach",
"Watching Devon and Roald dance",
"Dodging Gail at the bar",
"Defending the end of the laneway",
"Picking stones on a Sunday",
"Choring with Wayne and Dary",
"Running Reilly and Jonesy's drill",
"Dodging Shoresy's latest chirp",
"Stacking produce at Wayne's stand",
"Squaring up at the end of the laneway",
"Chucking knucks with the degens",
"Rolling up the sleeves",
"Throwing hay bales till dark",
"Telling Squirrely Dan to take 20% off",
"Listening to Squirrely Dan's theories",
"Laughing like Katy",
"Saying \"ya, so\" like Dary",
"Explaining the plan to Dary twice",
"Watching Stewart and the skids scheme",
"Making a deal with Tanis",
"Two-stepping at the Ag Hall dance",
"Cheersing with Gus N' Bru",
"Giving it a hard pass",
"Waiting on the Ginger and Boots",
"Praying with Glen",
"Playing for the Letterkenny Irish",
"Getting the puck, Jared",
"Spitting before the scrap",
"Toasting the toughest guy in Letterkenny",
"Reminding you there's 5,000 people in Letterkenny",
"Dealing with their problems",
"Choring till the cows come home",
"Yelling \"Ferda!\" from the bench",
"Pulling a Wayne stare",
"Choring around the farm",
"Cataloguing Letterkenny's problems",
"Tending the produce stand in the rain",
"Sitting on the porch with a Puppers",
"Not fighting on a Sunday",
"Learning big words for the spelling bee",
"Calling everything a Texas-sized 10-4",
"Signing off with a \"figure it out\"",
"Asking Dary about the ostriches",
"Keeping the skids off the produce stand",
"Locking down the hard no",
"Doing a super soft birthday, respectfully",
"Stopping the fight at the dance",
"Recruiting the hicks, skids, and hockey players",
"Answering \"not so bad\" every single time",
"Wondering what Wayne would do",
"Being the toughest guy in Letterkenny"
```

</details>


### LinkedIn-Speak (45)

| Verb |
|------|
| Synergizing |
| Circling-back |
| Leveraging |
| Operationalizing |
| Future-proofing |
| Doubling-down |
| Moving-the-needle |
| Deep-diving |
| Touching-base |
| Value-adding |
| Growth-hacking |
| Hustling |
| Grinding |
| Scaling |
| Disrupting |
| Streamlining |
| Executing |
| Amplifying |
| Elevating |
| Checking bandwidth |
| Boiling-the-ocean |
| 10x-ing |
| Paradigm-shifting |
| Taking-it-offline |
| Unpacking |
| Building-in-public |
| Maximizing-ROI |
| Seeking synergy |
| Right-sizing |
| Aligning |
| Roadmapping |
| Picking low-hanging fruit |
| Delivering-impact |
| Driving-outcomes |
| Recalibrating |
| Thought-leading |
| Onboarding |
| Upskilling |
| Reskilling |
| Empowering |
| Networking |
| Socializing |
| Prioritizing |
| Pivoting |
| Optimizing |

<details>
<summary>Copy as list</summary>

```
"Synergizing",
"Circling-back",
"Leveraging",
"Operationalizing",
"Future-proofing",
"Doubling-down",
"Moving-the-needle",
"Deep-diving",
"Touching-base",
"Value-adding",
"Growth-hacking",
"Hustling",
"Grinding",
"Scaling",
"Disrupting",
"Streamlining",
"Executing",
"Amplifying",
"Elevating",
"Checking bandwidth",
"Boiling-the-ocean",
"10x-ing",
"Paradigm-shifting",
"Taking-it-offline",
"Unpacking",
"Building-in-public",
"Maximizing-ROI",
"Seeking synergy",
"Right-sizing",
"Aligning",
"Roadmapping",
"Picking low-hanging fruit",
"Delivering-impact",
"Driving-outcomes",
"Recalibrating",
"Thought-leading",
"Onboarding",
"Upskilling",
"Reskilling",
"Empowering",
"Networking",
"Socializing",
"Prioritizing",
"Pivoting",
"Optimizing"
```

</details>


### LinkedIn-Speak Phrases (45)

Thought-leader cringe for the timeline — humbled and honored to compile your code.

| Verb |
|------|
| Humbled and honored to announce… |
| I'm thrilled to share… |
| Agree? |
| Thoughts? |
| Let that sink in. |
| Read that again. |
| Here's why that matters 🧵 |
| Here are 3 key takeaways 👇 |
| Unpopular opinion: |
| Hot take: |
| POV: |
| This 👏 is 👏 everything. |
| Failure taught me everything. |
| Rejection is redirection. |
| Your network is your net worth. |
| Culture eats strategy for breakfast. |
| It's not a sprint, it's a marathon. |
| Consistency beats talent. |
| Grateful for this incredible journey. |
| We're hiring! |
| DMs are open. |
| Let's connect. |
| Tag someone who needs to see this. |
| Curious to hear your thoughts. |
| Drop a "interested" below. |
| Link in the comments! |
| Stop scrolling and read this. |
| What's your "why"? |
| If you're not doing this, you're already behind. |
| Not enough people are talking about this. |
| The lesson I learned the hard way… |
| I woke up at 4 AM for this. |
| I had to get uncomfortable to level up. |
| Manifesting this energy. |
| Grindset activated. |
| Founder mode engaged. |
| Building in public. |
| Thought leadership loading. |
| Humble brag incoming. |
| Growth unlocked. |
| Low-hanging fruit secured. |
| Big news: we're scaling. |
| To the recruiter who rejected me: |
| Quick win, big impact. |
| Stop boiling the ocean. |

<details>
<summary>Copy as list</summary>

```
"Humbled and honored to announce…",
"I'm thrilled to share…",
"Agree?",
"Thoughts?",
"Let that sink in.",
"Read that again.",
"Here's why that matters 🧵",
"Here are 3 key takeaways 👇",
"Unpopular opinion:",
"Hot take:",
"POV:",
"This 👏 is 👏 everything.",
"Failure taught me everything.",
"Rejection is redirection.",
"Your network is your net worth.",
"Culture eats strategy for breakfast.",
"It's not a sprint, it's a marathon.",
"Consistency beats talent.",
"Grateful for this incredible journey.",
"We're hiring!",
"DMs are open.",
"Let's connect.",
"Tag someone who needs to see this.",
"Curious to hear your thoughts.",
"Drop a \"interested\" below.",
"Link in the comments!",
"Stop scrolling and read this.",
"What's your \"why\"?",
"If you're not doing this, you're already behind.",
"Not enough people are talking about this.",
"The lesson I learned the hard way…",
"I woke up at 4 AM for this.",
"I had to get uncomfortable to level up.",
"Manifesting this energy.",
"Grindset activated.",
"Founder mode engaged.",
"Building in public.",
"Thought leadership loading.",
"Humble brag incoming.",
"Growth unlocked.",
"Low-hanging fruit secured.",
"Big news: we're scaling.",
"To the recruiter who rejected me:",
"Quick win, big impact.",
"Stop boiling the ocean."
```

</details>


### Lord of the Rings (13)

| Verb |
|------|
| Second-breakfasting |
| Bearing the ring |
| Holding an Entmoot |
| Riding Shadowfax |
| Peeking into the palantír |
| Munching lembas |
| Baiting the Balrog |
| Hoarding the precious |
| Mining mithril |
| Lighting Gandalf's fireworks |
| Screeching like a Nazgûl |
| Muttering like Treebeard |
| Frolicking in the Shire |

<details>
<summary>Copy as list</summary>

```
"Second-breakfasting",
"Bearing the ring",
"Holding an Entmoot",
"Riding Shadowfax",
"Peeking into the palantír",
"Munching lembas",
"Baiting the Balrog",
"Hoarding the precious",
"Mining mithril",
"Lighting Gandalf's fireworks",
"Screeching like a Nazgûl",
"Muttering like Treebeard",
"Frolicking in the Shire"
```

</details>


### The Mandalorian (54)

| Verb |
|------|
| Forging beskar |
| Smelting beskar |
| Tempering steel |
| Lighting the forge |
| Forging signets |
| Claiming bounties |
| Tracking quarry |
| Freezing quarry |
| Freezing in carbonite |
| Scanning pucks |
| Delivering the asset |
| Negotiating with the Guild |
| Piloting the Crest |
| Patching the Razor Crest |
| Rebuilding the Crest |
| Flying the N-1 |
| Refitting the N-1 |
| Modding starfighters |
| Crash-landing |
| Flying by jetpack |
| Protecting foundlings |
| Training foundlings |
| Guarding Grogu |
| Cradling Grogu |
| Stealing macarons |
| Snacking on frog eggs |
| Transporting frog eggs |
| Chasing the shifter knob |
| Seeking the Living Waters |
| Bathing in the Living Waters |
| Walking the Way |
| Swearing the Creed |
| Sealing helmets |
| Polishing armor |
| Rallying the covert |
| Reclaiming Mandalore |
| Wielding the Darksaber |
| Igniting the Darksaber |
| Launching whistling birds |
| Riding blurrgs |
| Taming mudhorns |
| Slaying krayt dragons |
| Herding womp rats |
| Trading with Jawas |
| Chasing Jawas |
| Distrusting droids |
| Repairing IG-11 |
| Initiating self-destruct |
| Fighting dark troopers |
| Dodging Moff Gideon |
| Defeating Moff Gideon |
| Patrolling Nevarro |
| Scanning chain codes |
| Sipping spotchka |

<details>
<summary>Copy as list</summary>

```
"Forging beskar",
"Smelting beskar",
"Tempering steel",
"Lighting the forge",
"Forging signets",
"Claiming bounties",
"Tracking quarry",
"Freezing quarry",
"Freezing in carbonite",
"Scanning pucks",
"Delivering the asset",
"Negotiating with the Guild",
"Piloting the Crest",
"Patching the Razor Crest",
"Rebuilding the Crest",
"Flying the N-1",
"Refitting the N-1",
"Modding starfighters",
"Crash-landing",
"Flying by jetpack",
"Protecting foundlings",
"Training foundlings",
"Guarding Grogu",
"Cradling Grogu",
"Stealing macarons",
"Snacking on frog eggs",
"Transporting frog eggs",
"Chasing the shifter knob",
"Seeking the Living Waters",
"Bathing in the Living Waters",
"Walking the Way",
"Swearing the Creed",
"Sealing helmets",
"Polishing armor",
"Rallying the covert",
"Reclaiming Mandalore",
"Wielding the Darksaber",
"Igniting the Darksaber",
"Launching whistling birds",
"Riding blurrgs",
"Taming mudhorns",
"Slaying krayt dragons",
"Herding womp rats",
"Trading with Jawas",
"Chasing Jawas",
"Distrusting droids",
"Repairing IG-11",
"Initiating self-destruct",
"Fighting dark troopers",
"Dodging Moff Gideon",
"Defeating Moff Gideon",
"Patrolling Nevarro",
"Scanning chain codes",
"Sipping spotchka"
```

</details>


### The Mandalorian Phrases (93)

Bounty pucks, beskar, and one very hungry foundling. This is the way.

| Verb |
|------|
| Keeping the helmet on for this build |
| Refusing to remove my helmet until the build passes |
| Never removing the helmet mid-compile |
| Walking the Way through the call stack |
| Walking the Way to a successful compilation |
| Following the linter because this is the way |
| Closing the issue after Kuiil says "I have spoken" |
| Formatting the output perfectly, I have spoken |
| Continuing the build, I have spoken |
| Asking Kuiil to hard-work the solution |
| Treating this algorithm as my religion |
| Waiting for the Armorer to strike the forge |
| Returning this refactor to the Armorer's forge |
| Striking the forge for a cleaner answer |
| Forging your variables out of pure beskar |
| Pouring beskar-grade type safety |
| Trading an entire cache of beskar for one missing dependency |
| Smelting down the scrap metal to forge a new signet |
| Earning a mudhorn signet from this merge conflict |
| Assigning a bounty puck to this ticket |
| Checking the bounty puck for the next ticket |
| Tracking down the memory leak with a Guild bounty puck |
| Bringing the compiler errors in warm, or bringing them in cold |
| Bringing the quarry in warm, preferably compiled |
| Freezing the race condition in carbonite |
| Freezing the legacy bugs in a solid block of carbonite |
| Freezing stale processes in carbonite |
| Protecting the foundling from null pointers |
| Stopping Grogu from eating the source code |
| Watching Grogu swallow the debug logs whole |
| Catching Grogu eating something undocumented |
| Counting the eggs again because Grogu looked innocent |
| Protecting Frog Lady's eggs from a suspiciously hungry child |
| Granting Frog Lady safe passage for her eggs |
| Transporting the data packets as carefully as Frog Lady's eggs |
| Chasing the silver ball across the heap |
| Squeezing the silver knob while the pipeline runs |
| Distracting the junior developer with a silver shifter knob |
| Letting IG-11 nurse the crashing process |
| Updating my base protocol to nurse and protect this script |
| Reprogramming the IG unit to write tests instead of self-destructing |
| Trusting IG-11 with deployment against better judgment |
| Pressing "yes" on IG-12 until the Anzellans object |
| Collecting bounties on bugs with Greef Karga |
| Asking Greef whether Nevarro includes dental |
| Calling a Guild meeting on Nevarro |
| Letting Cara Dune handle the heavy artillery |
| Locking down the perimeter of main with Cara Dune |
| Reclaiming lost production branches with Bo-Katan |
| Following Bo-Katan into another perfectly reasonable coup |
| Rallying the remaining nodes to retake the main branch |
| Watching Moff Gideon eye the Darksaber of deploy keys |
| Finding Moff Gideon cloned the same bug three times |
| Wielding the Darksaber to cut through technical debt |
| Learning why the Darksaber gets heavier near deadlines |
| Crossing the Living Waters of code review |
| Purifying the production database in the Living Waters |
| Descending into the Living Waters for a clean build |
| Approving the pull request with the Children of the Watch |
| Haggling with Peli Motto over spare dependencies |
| Asking Peli Motto to babysit the build |
| Paying Peli Motto to optimize the backend over sabacc |
| Hiring Anzellan droidsmiths to squeeze into the microservices |
| Listening to Anzellans whisper fixes to the hyperdrive |
| Arming the whistling birds and waiting on standby |
| Firing whistling birds at the flaky tests |
| Deploying whistling birds to clear all compiler warnings |
| Breaking atmosphere in the Razor Crest on the way to prod |
| Rebuilding the repository from scratch like the Razor Crest |
| Reassembling the Razor Crest one Jawa part at a time |
| Punching it in the N-1 through legacy code |
| Stripping the payload down like a custom N-1 |
| Refitting the N-1 until it has negative legroom |
| Charging the technical debt like a mudhorn |
| Taking down a mudhorn just to get this pull request approved |
| Spotting a krayt-dragon-sized refactor |
| Luring the krayt dragon out of the legacy server room |
| Crossing Tatooine without waking the krayt dragon |
| Pinning the sheriff badge on Mos Pelgo main |
| Catching Jawas looting unattended modules |
| Negotiating with Jawas to buy back the missing dependencies |
| Squashing womp-rat-sized edge cases |
| Loading blurrgs with heavy dependencies |
| Riding a blurrg through the slow part |
| Riding a blurrg across the desert to deliver your output |
| Accepting Jedi training on the recursion path |
| Choosing between beskar chainmail and a tiny lightsaber |
| Watching Luke's X-wing arrive exactly when the tests fail |
| Watching a lone X-wing approach to save this failing build |
| Rerouting the network requests around the Pyke spice runners |
| Dropping in like a shock trooper to clear the remaining bugs |
| Taking the mission anyway, like Din Djarin |
| Preparing Din and Grogu for their big-screen mission |

<details>
<summary>Copy as list</summary>

```
"Keeping the helmet on for this build",
"Refusing to remove my helmet until the build passes",
"Never removing the helmet mid-compile",
"Walking the Way through the call stack",
"Walking the Way to a successful compilation",
"Following the linter because this is the way",
"Closing the issue after Kuiil says \"I have spoken\"",
"Formatting the output perfectly, I have spoken",
"Continuing the build, I have spoken",
"Asking Kuiil to hard-work the solution",
"Treating this algorithm as my religion",
"Waiting for the Armorer to strike the forge",
"Returning this refactor to the Armorer's forge",
"Striking the forge for a cleaner answer",
"Forging your variables out of pure beskar",
"Pouring beskar-grade type safety",
"Trading an entire cache of beskar for one missing dependency",
"Smelting down the scrap metal to forge a new signet",
"Earning a mudhorn signet from this merge conflict",
"Assigning a bounty puck to this ticket",
"Checking the bounty puck for the next ticket",
"Tracking down the memory leak with a Guild bounty puck",
"Bringing the compiler errors in warm, or bringing them in cold",
"Bringing the quarry in warm, preferably compiled",
"Freezing the race condition in carbonite",
"Freezing the legacy bugs in a solid block of carbonite",
"Freezing stale processes in carbonite",
"Protecting the foundling from null pointers",
"Stopping Grogu from eating the source code",
"Watching Grogu swallow the debug logs whole",
"Catching Grogu eating something undocumented",
"Counting the eggs again because Grogu looked innocent",
"Protecting Frog Lady's eggs from a suspiciously hungry child",
"Granting Frog Lady safe passage for her eggs",
"Transporting the data packets as carefully as Frog Lady's eggs",
"Chasing the silver ball across the heap",
"Squeezing the silver knob while the pipeline runs",
"Distracting the junior developer with a silver shifter knob",
"Letting IG-11 nurse the crashing process",
"Updating my base protocol to nurse and protect this script",
"Reprogramming the IG unit to write tests instead of self-destructing",
"Trusting IG-11 with deployment against better judgment",
"Pressing \"yes\" on IG-12 until the Anzellans object",
"Collecting bounties on bugs with Greef Karga",
"Asking Greef whether Nevarro includes dental",
"Calling a Guild meeting on Nevarro",
"Letting Cara Dune handle the heavy artillery",
"Locking down the perimeter of main with Cara Dune",
"Reclaiming lost production branches with Bo-Katan",
"Following Bo-Katan into another perfectly reasonable coup",
"Rallying the remaining nodes to retake the main branch",
"Watching Moff Gideon eye the Darksaber of deploy keys",
"Finding Moff Gideon cloned the same bug three times",
"Wielding the Darksaber to cut through technical debt",
"Learning why the Darksaber gets heavier near deadlines",
"Crossing the Living Waters of code review",
"Purifying the production database in the Living Waters",
"Descending into the Living Waters for a clean build",
"Approving the pull request with the Children of the Watch",
"Haggling with Peli Motto over spare dependencies",
"Asking Peli Motto to babysit the build",
"Paying Peli Motto to optimize the backend over sabacc",
"Hiring Anzellan droidsmiths to squeeze into the microservices",
"Listening to Anzellans whisper fixes to the hyperdrive",
"Arming the whistling birds and waiting on standby",
"Firing whistling birds at the flaky tests",
"Deploying whistling birds to clear all compiler warnings",
"Breaking atmosphere in the Razor Crest on the way to prod",
"Rebuilding the repository from scratch like the Razor Crest",
"Reassembling the Razor Crest one Jawa part at a time",
"Punching it in the N-1 through legacy code",
"Stripping the payload down like a custom N-1",
"Refitting the N-1 until it has negative legroom",
"Charging the technical debt like a mudhorn",
"Taking down a mudhorn just to get this pull request approved",
"Spotting a krayt-dragon-sized refactor",
"Luring the krayt dragon out of the legacy server room",
"Crossing Tatooine without waking the krayt dragon",
"Pinning the sheriff badge on Mos Pelgo main",
"Catching Jawas looting unattended modules",
"Negotiating with Jawas to buy back the missing dependencies",
"Squashing womp-rat-sized edge cases",
"Loading blurrgs with heavy dependencies",
"Riding a blurrg through the slow part",
"Riding a blurrg across the desert to deliver your output",
"Accepting Jedi training on the recursion path",
"Choosing between beskar chainmail and a tiny lightsaber",
"Watching Luke's X-wing arrive exactly when the tests fail",
"Watching a lone X-wing approach to save this failing build",
"Rerouting the network requests around the Pyke spice runners",
"Dropping in like a shock trooper to clear the remaining bugs",
"Taking the mission anyway, like Din Djarin",
"Preparing Din and Grogu for their big-screen mission"
```

</details>


### Mario / Nintendo (11)

| Verb |
|------|
| Mushrooming |
| Warping through pipes |
| Grabbing a Star |
| Stomping Goombas |
| Collecting coins |
| Shooting fireballs |
| Rescuing the princess |
| Racing karts |
| Grabbing a 1-up |
| Riding Yoshi |
| Tossing Koopa shells |

<details>
<summary>Copy as list</summary>

```
"Mushrooming",
"Warping through pipes",
"Grabbing a Star",
"Stomping Goombas",
"Collecting coins",
"Shooting fireballs",
"Rescuing the princess",
"Racing karts",
"Grabbing a 1-up",
"Riding Yoshi",
"Tossing Koopa shells"
```

</details>


### Marvel / MCU (13)

| Verb |
|------|
| Hulk-smashing |
| Chanting Wakanda Forever |
| Assembling |
| Web-slinging |
| Snapping like Thanos |
| Swinging Mjölnir |
| Wielding the Infinity Stones |
| Powering up the arc reactor |
| Forging vibranium |
| Hopping the multiverse |
| Crossing the Bifrost |
| Rooting like Groot |
| Throwing the shield |

<details>
<summary>Copy as list</summary>

```
"Hulk-smashing",
"Chanting Wakanda Forever",
"Assembling",
"Web-slinging",
"Snapping like Thanos",
"Swinging Mjölnir",
"Wielding the Infinity Stones",
"Powering up the arc reactor",
"Forging vibranium",
"Hopping the multiverse",
"Crossing the Bifrost",
"Rooting like Groot",
"Throwing the shield"
```

</details>


### Mathematics (11)

| Verb |
|------|
| Deriving |
| Integrating |
| Proving by induction |
| Factorizing |
| Hunting eigenvalues |
| Zooming into fractals |
| Fourier-transforming |
| Multiplying matrices |
| Vectorizing |
| Traversing graphs |
| Differentiating |

<details>
<summary>Copy as list</summary>

```
"Deriving",
"Integrating",
"Proving by induction",
"Factorizing",
"Hunting eigenvalues",
"Zooming into fractals",
"Fourier-transforming",
"Multiplying matrices",
"Vectorizing",
"Traversing graphs",
"Differentiating"
```

</details>


### The Matrix (11)

| Verb |
|------|
| Taking the red pill |
| Entering bullet time |
| Glitching |
| Bending spoons |
| Multiplying like Agent Smith |
| Dodging like Neo |
| Loading kung fu |
| Watching the code rain |
| Denying spoons |
| Jacking in |
| Bending reality |

<details>
<summary>Copy as list</summary>

```
"Taking the red pill",
"Entering bullet time",
"Glitching",
"Bending spoons",
"Multiplying like Agent Smith",
"Dodging like Neo",
"Loading kung fu",
"Watching the code rain",
"Denying spoons",
"Jacking in",
"Bending reality"
```

</details>


### Medieval / Knights (10)

| Verb |
|------|
| Jousting |
| Lowering the drawbridge |
| Slaying dragons |
| Besieging the castle |
| Swinging a sword |
| Clanking in chainmail |
| Embarking on a quest |
| Gathering at the Round Table |
| Upholding chivalry |
| Donning armor |

<details>
<summary>Copy as list</summary>

```
"Jousting",
"Lowering the drawbridge",
"Slaying dragons",
"Besieging the castle",
"Swinging a sword",
"Clanking in chainmail",
"Embarking on a quest",
"Gathering at the Round Table",
"Upholding chivalry",
"Donning armor"
```

</details>


### Meme Culture (11)

| Verb |
|------|
| Glancing like the distracted boyfriend |
| Sitting in fire |
| Yeeting |
| Posting dank memes |
| Galaxy-braining |
| Pressing F |
| Watching stonks rise |
| Calling sus in Among Us |
| Peeling ogre layers |
| Drake-approving |
| mOcKiNg LiKe SpOnGeBoB |

<details>
<summary>Copy as list</summary>

```
"Glancing like the distracted boyfriend",
"Sitting in fire",
"Yeeting",
"Posting dank memes",
"Galaxy-braining",
"Pressing F",
"Watching stonks rise",
"Calling sus in Among Us",
"Peeling ogre layers",
"Drake-approving",
"mOcKiNg LiKe SpOnGeBoB"
```

</details>


### Minecraft (11)

| Verb |
|------|
| Sneaking up like a creeper |
| Wiring redstone |
| Teleporting with ender pearls |
| Placing blocks |
| Mining diamonds |
| Entering the Nether portal |
| Gliding with elytra |
| Trading with villagers |
| Exploding beds in the Nether |
| Exploring biomes |
| Swinging the pickaxe |

<details>
<summary>Copy as list</summary>

```
"Sneaking up like a creeper",
"Wiring redstone",
"Teleporting with ender pearls",
"Placing blocks",
"Mining diamonds",
"Entering the Nether portal",
"Gliding with elytra",
"Trading with villagers",
"Exploding beds in the Nether",
"Exploring biomes",
"Swinging the pickaxe"
```

</details>


### Mission Control / Space Launch (80)

Space ops drama meets software development.

| Verb |
|------|
| Counting down to deployment |
| Go for launch on main |
| We have liftoff on the build |
| Ignition sequence start for the build |
| Clearing the tower for release |
| Main engine start, build igniting |
| Pre-flight checks on dependencies |
| Running preflight checks on PRs |
| Fueling up the dependency tank |
| Uploading flight plan to the repo |
| Holding at T-minus for review |
| Counting down to npm install |
| All systems nominal... probably |
| Passing through max-Q |
| Booster separation confirmed |
| Telemetry looks good from here |
| Entering the deployment window |
| Copy that, deploying payload |
| Mission elapsed time unknown |
| Orbit achieved, tests are green |
| The build is in a stable orbit |
| Entering warp speed for compilation |
| Max Q, peak CPU usage |
| Fairing separation, lint complete |
| Ion thrusters, code optimizing |
| Spinning up nav for the next sprint |
| Computing burn vector for hotfix |
| Houston, we have a merge conflict |
| Houston, we have a memory leak |
| Houston, requesting permission to push |
| Ground control to major refactor |
| Flight, we are go for commit |
| Downrange tracking, logs incoming |
| Acquiring signal from the test suite |
| Establishing a secure comm link with the API |
| Searching for life in the log files |
| Uplinking PR diffs |
| Checking comms on the API link |
| Initiating docking sequence with upstream |
| Rendezvous with main branch |
| Rendezvous with the staging environment |
| Capturing the capsule with code review |
| Synchronizing primary and backup databases |
| Synchronizing clocks with NTP and git |
| Abort abort abort... never mind |
| Go no-go for rebase |
| Correcting trajectory with a quick rebase |
| Performing a trajectory correction on the roadmap |
| Aligning guidance with lint rules |
| Activating the debug thrusters |
| Holding attitude while cache warms up |
| Commencing payload separation into microservices |
| Deploying the lunar module to a new branch |
| Staging the payload in production |
| Cycling the airlock on feature flags |
| Jettisoning debug logs at altitude |
| Reentry is always the hard part |
| Initiating a controlled descent into production |
| Preparing for reentry, cross your fingers |
| Deorbit burn for rollback |
| Patching the heat shield for prod |
| Parachute deploy, graceful degrade |
| Touchdown on prod server |
| Post-flight debug underway |
| Running diagnostics on the core components |
| Core stage, core dumps analyzed |
| Range safety, circuit breaker |
| Navigating the asteroid field of deprecated libraries |
| Monitoring cabin pressure in containers |
| Aligning the orbital parameters for the database |
| Avionics bay, refactoring modules |
| One small step for the codebase |
| The eagle has merged |
| Houston, dependency injected |
| Go for orbital commit |
| Engaging autopilot on the deploy script |
| Engaging the autopilot for code review |
| Polling for the next launch window |
| Clearing tower for git push |
| Igniting engines on the CI stack |

<details>
<summary>Copy as list</summary>

```
"Counting down to deployment",
"Go for launch on main",
"We have liftoff on the build",
"Ignition sequence start for the build",
"Clearing the tower for release",
"Main engine start, build igniting",
"Pre-flight checks on dependencies",
"Running preflight checks on PRs",
"Fueling up the dependency tank",
"Uploading flight plan to the repo",
"Holding at T-minus for review",
"Counting down to npm install",
"All systems nominal... probably",
"Passing through max-Q",
"Booster separation confirmed",
"Telemetry looks good from here",
"Entering the deployment window",
"Copy that, deploying payload",
"Mission elapsed time unknown",
"Orbit achieved, tests are green",
"The build is in a stable orbit",
"Entering warp speed for compilation",
"Max Q, peak CPU usage",
"Fairing separation, lint complete",
"Ion thrusters, code optimizing",
"Spinning up nav for the next sprint",
"Computing burn vector for hotfix",
"Houston, we have a merge conflict",
"Houston, we have a memory leak",
"Houston, requesting permission to push",
"Ground control to major refactor",
"Flight, we are go for commit",
"Downrange tracking, logs incoming",
"Acquiring signal from the test suite",
"Establishing a secure comm link with the API",
"Searching for life in the log files",
"Uplinking PR diffs",
"Checking comms on the API link",
"Initiating docking sequence with upstream",
"Rendezvous with main branch",
"Rendezvous with the staging environment",
"Capturing the capsule with code review",
"Synchronizing primary and backup databases",
"Synchronizing clocks with NTP and git",
"Abort abort abort... never mind",
"Go no-go for rebase",
"Correcting trajectory with a quick rebase",
"Performing a trajectory correction on the roadmap",
"Aligning guidance with lint rules",
"Activating the debug thrusters",
"Holding attitude while cache warms up",
"Commencing payload separation into microservices",
"Deploying the lunar module to a new branch",
"Staging the payload in production",
"Cycling the airlock on feature flags",
"Jettisoning debug logs at altitude",
"Reentry is always the hard part",
"Initiating a controlled descent into production",
"Preparing for reentry, cross your fingers",
"Deorbit burn for rollback",
"Patching the heat shield for prod",
"Parachute deploy, graceful degrade",
"Touchdown on prod server",
"Post-flight debug underway",
"Running diagnostics on the core components",
"Core stage, core dumps analyzed",
"Range safety, circuit breaker",
"Navigating the asteroid field of deprecated libraries",
"Monitoring cabin pressure in containers",
"Aligning the orbital parameters for the database",
"Avionics bay, refactoring modules",
"One small step for the codebase",
"The eagle has merged",
"Houston, dependency injected",
"Go for orbital commit",
"Engaging autopilot on the deploy script",
"Engaging the autopilot for code review",
"Polling for the next launch window",
"Clearing tower for git push",
"Igniting engines on the CI stack"
```

</details>


### Monty Python (11)

| Verb |
|------|
| Saying Ni |
| Seeking the Holy Grail |
| Spam, spam, spamming |
| Silly-walking |
| Pining for the fjords |
| Clopping coconuts |
| Taunting like a Frenchman |
| Not expecting the Spanish Inquisition |
| Fighting the Black Knight |
| Singing the Lumberjack Song |
| Catapulting cows |

<details>
<summary>Copy as list</summary>

```
"Saying Ni",
"Seeking the Holy Grail",
"Spam, spam, spamming",
"Silly-walking",
"Pining for the fjords",
"Clopping coconuts",
"Taunting like a Frenchman",
"Not expecting the Spanish Inquisition",
"Fighting the Black Knight",
"Singing the Lumberjack Song",
"Catapulting cows"
```

</details>


### Motivational Poster (80)

Inspirational quotes that went through a code review — slightly off, deeply developer.

| Verb |
|------|
| Believe in your build pipeline |
| Every deploy is a leap of faith |
| You miss 100% of the commits you don't push |
| Dream big, compile bigger |
| Shoot for the moon, land in a stack trace |
| The journey of a thousand lines begins with a single commit |
| Be the senior dev you wish you had |
| Fall seven times, rebase eight |
| What doesn't kill your build makes it stronger |
| Today is a good day to ship |
| Stars can't shine without a little downtime |
| Your potential is as unlimited as your recursion |
| Courage is pushing to main on a Friday |
| Success is just failure that hasn't crashed yet |
| The best time to refactor was yesterday |
| Keep calm and clear the cache |
| Fortune favors the bold deploy |
| Impossible is just an untested edge case |
| Every expert was once a junior dev |
| Growth happens outside your comfort zone... and in production |
| Grit your teeth and git push |
| Bugs don't quit, neither do you |
| Deploy today, celebrate tomorrow |
| Refactor your reality |
| Merge conflicts conquer all |
| Test like you mean it |
| Cache in the wins |
| Lint your legacy |
| Branch out boldly |
| Squash fears with commits |
| Pipeline to perfection |
| Dockerize determination |
| Kubernetes conquers chaos |
| Fail fast, learn faster |
| Code clean, sleep sound |
| PRs pave paradise |
| Hotfixes heal all |
| Rollouts rock worlds |
| Scale to success |
| Cloudward bound |
| Never give up on the debugger |
| Embrace the merge conflict |
| Find your why in the logs |
| Success is a well-documented API |
| Love your code, but test it harder |
| Don't stop until the linter is green |
| The future belongs to clean code |
| Small commits, big features |
| Your code is stronger than its worst bug |
| If you can dream it, containerize it |
| Every push is a new beginning |
| Be the change in the codebase |
| Progress over perfection, pass all tests |
| Learn from production, live for refactor |
| Difficult merges lead to stable features |
| Inspire with clean commit history |
| Work smarter, write more unit tests |
| Believe you can fix it |
| Keep your dependencies fresh |
| Prevent bugs with more tests |
| Keep your chin up and your logs verbose |
| Greatness begins at the first TODO |
| Be fearless; your tests have your back |
| Trust the process... then add retries |
| Stay humble; even prod is just staging |
| When in doubt, document like it's a feature |
| Embrace uncertainty; ship behind a flag |
| Let your dreams be typed and your errors caught |
| Success is 99% persistence, 1% pagination |
| Your future self will thank your commit messages |
| Aim high; settle for reproducible builds |
| Make today count; increment the version |
| Turn setbacks into postmortems with action items |
| Be the light that lints the darkness |
| Keep going; your breakpoint is near |
| Dare to be different; rename that variable |
| Hope is not a strategy; neither is hardcoding |
| Believe in yourself like CI believes in failing |
| Small steps; large diffs are still steps |
| Progress is one more green checkmark |

<details>
<summary>Copy as list</summary>

```
"Believe in your build pipeline",
"Every deploy is a leap of faith",
"You miss 100% of the commits you don't push",
"Dream big, compile bigger",
"Shoot for the moon, land in a stack trace",
"The journey of a thousand lines begins with a single commit",
"Be the senior dev you wish you had",
"Fall seven times, rebase eight",
"What doesn't kill your build makes it stronger",
"Today is a good day to ship",
"Stars can't shine without a little downtime",
"Your potential is as unlimited as your recursion",
"Courage is pushing to main on a Friday",
"Success is just failure that hasn't crashed yet",
"The best time to refactor was yesterday",
"Keep calm and clear the cache",
"Fortune favors the bold deploy",
"Impossible is just an untested edge case",
"Every expert was once a junior dev",
"Growth happens outside your comfort zone... and in production",
"Grit your teeth and git push",
"Bugs don't quit, neither do you",
"Deploy today, celebrate tomorrow",
"Refactor your reality",
"Merge conflicts conquer all",
"Test like you mean it",
"Cache in the wins",
"Lint your legacy",
"Branch out boldly",
"Squash fears with commits",
"Pipeline to perfection",
"Dockerize determination",
"Kubernetes conquers chaos",
"Fail fast, learn faster",
"Code clean, sleep sound",
"PRs pave paradise",
"Hotfixes heal all",
"Rollouts rock worlds",
"Scale to success",
"Cloudward bound",
"Never give up on the debugger",
"Embrace the merge conflict",
"Find your why in the logs",
"Success is a well-documented API",
"Love your code, but test it harder",
"Don't stop until the linter is green",
"The future belongs to clean code",
"Small commits, big features",
"Your code is stronger than its worst bug",
"If you can dream it, containerize it",
"Every push is a new beginning",
"Be the change in the codebase",
"Progress over perfection, pass all tests",
"Learn from production, live for refactor",
"Difficult merges lead to stable features",
"Inspire with clean commit history",
"Work smarter, write more unit tests",
"Believe you can fix it",
"Keep your dependencies fresh",
"Prevent bugs with more tests",
"Keep your chin up and your logs verbose",
"Greatness begins at the first TODO",
"Be fearless; your tests have your back",
"Trust the process... then add retries",
"Stay humble; even prod is just staging",
"When in doubt, document like it's a feature",
"Embrace uncertainty; ship behind a flag",
"Let your dreams be typed and your errors caught",
"Success is 99% persistence, 1% pagination",
"Your future self will thank your commit messages",
"Aim high; settle for reproducible builds",
"Make today count; increment the version",
"Turn setbacks into postmortems with action items",
"Be the light that lints the darkness",
"Keep going; your breakpoint is near",
"Dare to be different; rename that variable",
"Hope is not a strategy; neither is hardcoding",
"Believe in yourself like CI believes in failing",
"Small steps; large diffs are still steps",
"Progress is one more green checkmark"
```

</details>


### Museum Tour Guide (74)

Narrating legacy code — a museum docent walks you through the relics of an old codebase.

| Verb |
|------|
| And here we see early jQuery, circa 2012 |
| Notice the elegant spaghetti of this era |
| Please do not touch the deprecated methods |
| This artifact dates back to the first sprint |
| Observe the fossilized TODO comments |
| A rare example of pre-TypeScript civilization |
| The original author has been lost to time |
| Carbon dating suggests Node 0.12 |
| Note the hand-carved SQL queries |
| This was once considered best practice |
| Remarkably, this still passes all tests |
| Scholars debate the intent of this regex |
| A masterwork of the copy-paste school |
| No one alive remembers why this works |
| From the classical period of PHP 4 |
| Restored from a backup of a backup |
| The last known use of GOTO in the wild |
| Visitors often weep at this callback hell |
| Preserved exactly as the intern left it |
| This comment has outlived three frameworks |
| Behold the venerable document.write relic |
| This polyfill spans the browser wars |
| A specimen of infinite loop mastery |
| Admire the global namespace conquest |
| From the dawn of prototype pollution |
| Note the exquisite magic number mosaic |
| This hackery defies all refactoring |
| Witness the ternary operator tower |
| Preserved in git: the great merge conflict |
| Carbon-dated to Angular 1.x antiquity |
| The silent guardian of dead code |
| Behold the unminified build artifact |
| A triumph of browser user-agent sniffing |
| This flag enables zombie features |
| Miraculously endures the async/await apocalypse |
| Etched forever: var that = this |
| The final frontier of eval abuse |
| Immortalized in lore: works in prod |
| This sacred text was never refactored |
| Behold the ancient XML configuration |
| Traces of manual memory management remain |
| The original build system required incantations |
| Careful, the globals still ripple widely |
| This section predates version control itself |
| Note the handcrafted server configuration |
| A prime example of premature optimization |
| Unearthing the original requirements document |
| Here resides the forgotten README |
| Dated by its reliance on Flash plugins |
| Witness the mighty monolith, still standing |
| Experts theorize this causes a race condition |
| From an era before responsive design |
| The legendary 'works on my machine' bug |
| This comment implies a dire warning |
| Discovered in a forgotten developer's repo |
| Observe the rare, unpatched vulnerability |
| The database schema, untouched since 1999 |
| We believe this feature was never requested |
| Mind the gap between these abstractions |
| Behold the ceremonial singleton, still worshipped |
| This module is on the endangered list |
| Here lies a once-proud build script |
| Please admire the artisanal null checks |
| An exquisite specimen of global state |
| This endpoint predates modern authentication |
| The varnish hides many a quick fix |
| Our curators recommend not refactoring today |
| Listen closely: you can hear the linter sob |
| This function has evolved beyond comprehension |
| A charming relic of Hungarian notation |
| Note the ceremonial try/catch with no catch |
| Observe the sacred constant: MAGIC_NUMBER_7 |
| This interface was added to appease auditors |
| Please ignore the dust: it's just warnings |

<details>
<summary>Copy as list</summary>

```
"And here we see early jQuery, circa 2012",
"Notice the elegant spaghetti of this era",
"Please do not touch the deprecated methods",
"This artifact dates back to the first sprint",
"Observe the fossilized TODO comments",
"A rare example of pre-TypeScript civilization",
"The original author has been lost to time",
"Carbon dating suggests Node 0.12",
"Note the hand-carved SQL queries",
"This was once considered best practice",
"Remarkably, this still passes all tests",
"Scholars debate the intent of this regex",
"A masterwork of the copy-paste school",
"No one alive remembers why this works",
"From the classical period of PHP 4",
"Restored from a backup of a backup",
"The last known use of GOTO in the wild",
"Visitors often weep at this callback hell",
"Preserved exactly as the intern left it",
"This comment has outlived three frameworks",
"Behold the venerable document.write relic",
"This polyfill spans the browser wars",
"A specimen of infinite loop mastery",
"Admire the global namespace conquest",
"From the dawn of prototype pollution",
"Note the exquisite magic number mosaic",
"This hackery defies all refactoring",
"Witness the ternary operator tower",
"Preserved in git: the great merge conflict",
"Carbon-dated to Angular 1.x antiquity",
"The silent guardian of dead code",
"Behold the unminified build artifact",
"A triumph of browser user-agent sniffing",
"This flag enables zombie features",
"Miraculously endures the async/await apocalypse",
"Etched forever: var that = this",
"The final frontier of eval abuse",
"Immortalized in lore: works in prod",
"This sacred text was never refactored",
"Behold the ancient XML configuration",
"Traces of manual memory management remain",
"The original build system required incantations",
"Careful, the globals still ripple widely",
"This section predates version control itself",
"Note the handcrafted server configuration",
"A prime example of premature optimization",
"Unearthing the original requirements document",
"Here resides the forgotten README",
"Dated by its reliance on Flash plugins",
"Witness the mighty monolith, still standing",
"Experts theorize this causes a race condition",
"From an era before responsive design",
"The legendary 'works on my machine' bug",
"This comment implies a dire warning",
"Discovered in a forgotten developer's repo",
"Observe the rare, unpatched vulnerability",
"The database schema, untouched since 1999",
"We believe this feature was never requested",
"Mind the gap between these abstractions",
"Behold the ceremonial singleton, still worshipped",
"This module is on the endangered list",
"Here lies a once-proud build script",
"Please admire the artisanal null checks",
"An exquisite specimen of global state",
"This endpoint predates modern authentication",
"The varnish hides many a quick fix",
"Our curators recommend not refactoring today",
"Listen closely: you can hear the linter sob",
"This function has evolved beyond comprehension",
"A charming relic of Hungarian notation",
"Note the ceremonial try/catch with no catch",
"Observe the sacred constant: MAGIC_NUMBER_7",
"This interface was added to appease auditors",
"Please ignore the dust: it's just warnings"
```

</details>


### Music / Dance (16)

| Verb |
|------|
| Beatboxing |
| Breakdancing |
| Freestyling |
| Headbanging |
| Moshing |
| Krumping |
| Voguing |
| Sampling |
| Jamming |
| Dancing salsa |
| Tangoing |
| Rapping |
| Drumming the djembe |
| Scratching the turntables |
| Two-stepping |
| Moonstomping |

<details>
<summary>Copy as list</summary>

```
"Beatboxing",
"Breakdancing",
"Freestyling",
"Headbanging",
"Moshing",
"Krumping",
"Voguing",
"Sampling",
"Jamming",
"Dancing salsa",
"Tangoing",
"Rapping",
"Drumming the djembe",
"Scratching the turntables",
"Two-stepping",
"Moonstomping"
```

</details>


### Noir Detective (71)

Hard-boiled debugging — film noir meets software development.

| Verb |
|------|
| The logs told a different story |
| Following the stack trace downtown |
| This bug had an alibi |
| The function was a dead end |
| Someone left a null in the alley |
| The debugger never lies |
| Every variable has a past |
| I've seen cleaner code in a dumpster |
| The exception came in from the cold |
| Two threads walked into a deadlock |
| The commit history don't add up |
| She had errors in all the right places |
| Nobody leaves production clean |
| This recursion goes deeper than I thought |
| The memory leak started at midnight |
| Trust nobody, especially the tests |
| I've been chasing this pointer for days |
| The dependency was hiding in plain sight |
| Watching rain on the terminal window |
| Another night, another nil |
| Staking out the garbage collector |
| Promises colder than the rain |
| Shady inheritance in the class |
| Neon glow on console errors |
| Regex with a criminal record |
| Hotfix was the smoking gun |
| Iterator spilled all the beans |
| Deprecated shadow in the code |
| Race condition in the mist |
| Profiling dim-lit suspects |
| Router hid a dirty secret |
| Settling a merge conflict at midnight |
| Floating point double-cross |
| Coroutine vanished in fog |
| Cracking the ciphertext open |
| Dropping the payload in shadows |
| Breach lit by terminal rain |
| The build was rigged from the start |
| This API had a shady reputation |
| The latency was a real killer |
| Authenticating the alibi |
| Refactoring the crooked logic |
| The firewall was a brick wall |
| Chasing a phantom reference |
| The cache, a dame with a short memory |
| Debugging by the pale moonlight |
| Another case, another corrupted file |
| The client was a known liar |
| Parsing the confession |
| This endpoint leads to nowhere |
| Digging up ancient commit messages |
| Decrypting the server's whispers |
| Compiling the case notes |
| Shaking down the service for answers |
| The casefile was full of edge cases |
| A shadow moved in the heap |
| That loop was running a racket |
| The build went missing after dark |
| Interrogating the flaky test witness |
| The pipeline sang like a cheap violin |
| I tailed the bug through old commits |
| The UI wore a perfect mask |
| Someone tampered with the config |
| The profiler lit a cigarette and talked |
| A dirty flag in a clean suit |
| The API squealed under pressure |
| This patch smells like trouble |
| The server hummed a guilty tune |
| Another clue in the core dump |
| Grepping the streets for a clue |
| The cache was lying to my face |

<details>
<summary>Copy as list</summary>

```
"The logs told a different story",
"Following the stack trace downtown",
"This bug had an alibi",
"The function was a dead end",
"Someone left a null in the alley",
"The debugger never lies",
"Every variable has a past",
"I've seen cleaner code in a dumpster",
"The exception came in from the cold",
"Two threads walked into a deadlock",
"The commit history don't add up",
"She had errors in all the right places",
"Nobody leaves production clean",
"This recursion goes deeper than I thought",
"The memory leak started at midnight",
"Trust nobody, especially the tests",
"I've been chasing this pointer for days",
"The dependency was hiding in plain sight",
"Watching rain on the terminal window",
"Another night, another nil",
"Staking out the garbage collector",
"Promises colder than the rain",
"Shady inheritance in the class",
"Neon glow on console errors",
"Regex with a criminal record",
"Hotfix was the smoking gun",
"Iterator spilled all the beans",
"Deprecated shadow in the code",
"Race condition in the mist",
"Profiling dim-lit suspects",
"Router hid a dirty secret",
"Settling a merge conflict at midnight",
"Floating point double-cross",
"Coroutine vanished in fog",
"Cracking the ciphertext open",
"Dropping the payload in shadows",
"Breach lit by terminal rain",
"The build was rigged from the start",
"This API had a shady reputation",
"The latency was a real killer",
"Authenticating the alibi",
"Refactoring the crooked logic",
"The firewall was a brick wall",
"Chasing a phantom reference",
"The cache, a dame with a short memory",
"Debugging by the pale moonlight",
"Another case, another corrupted file",
"The client was a known liar",
"Parsing the confession",
"This endpoint leads to nowhere",
"Digging up ancient commit messages",
"Decrypting the server's whispers",
"Compiling the case notes",
"Shaking down the service for answers",
"The casefile was full of edge cases",
"A shadow moved in the heap",
"That loop was running a racket",
"The build went missing after dark",
"Interrogating the flaky test witness",
"The pipeline sang like a cheap violin",
"I tailed the bug through old commits",
"The UI wore a perfect mask",
"Someone tampered with the config",
"The profiler lit a cigarette and talked",
"A dirty flag in a clean suit",
"The API squealed under pressure",
"This patch smells like trouble",
"The server hummed a guilty tune",
"Another clue in the core dump",
"Grepping the streets for a clue",
"The cache was lying to my face"
```

</details>


### Ocean / Marine (11)

| Verb |
|------|
| Singing whale song |
| Building a reef |
| Tide-pooling |
| Leaping like a dolphin |
| Circling like a shark |
| Inking like an octopus |
| Swaying with the kelp |
| Crashing like a wave |
| Drifting like plankton |
| Collecting seashells |
| Bubbling like sea foam |

<details>
<summary>Copy as list</summary>

```
"Singing whale song",
"Building a reef",
"Tide-pooling",
"Leaping like a dolphin",
"Circling like a shark",
"Inking like an octopus",
"Swaying with the kelp",
"Crashing like a wave",
"Drifting like plankton",
"Collecting seashells",
"Bubbling like sea foam"
```

</details>


### The Office (12)

| Verb |
|------|
| Dropping innuendos |
| Spilling the chili |
| Assistant-to-the-regional-managing |
| Putting the stapler in jello |
| Doing Prison Mike |
| Farming beets |
| Pranking like Jim |
| Shuffling paper |
| Botching math |
| Screening Threat Level Midnight |
| Handing out Dundies |
| Snatching pretzels |

<details>
<summary>Copy as list</summary>

```
"Dropping innuendos",
"Spilling the chili",
"Assistant-to-the-regional-managing",
"Putting the stapler in jello",
"Doing Prison Mike",
"Farming beets",
"Pranking like Jim",
"Shuffling paper",
"Botching math",
"Screening Threat Level Midnight",
"Handing out Dundies",
"Snatching pretzels"
```

</details>


### Onomatopoeia (12)

| Verb |
|------|
| Zapping |
| Swooshing |
| Clicking |
| Splatting |
| Boinging |
| Fizzing |
| Buzzing |
| Bleeping |
| Clunking |
| Thunking |
| Ka-powing |
| Gurgling |

<details>
<summary>Copy as list</summary>

```
"Zapping",
"Swooshing",
"Clicking",
"Splatting",
"Boinging",
"Fizzing",
"Buzzing",
"Bleeping",
"Clunking",
"Thunking",
"Ka-powing",
"Gurgling"
```

</details>


### Paleontology (11)

| Verb |
|------|
| Excavating |
| Carbon-dating |
| Hunting fossils |
| Brushing off bones |
| Reconstructing dinos |
| Sifting through strata |
| Tracing trackways |
| Entombing in amber |
| Collecting coprolites |
| Curating the museum |
| Mounting the skull |

<details>
<summary>Copy as list</summary>

```
"Excavating",
"Carbon-dating",
"Hunting fossils",
"Brushing off bones",
"Reconstructing dinos",
"Sifting through strata",
"Tracing trackways",
"Entombing in amber",
"Collecting coprolites",
"Curating the museum",
"Mounting the skull"
```

</details>


### Parks and Recreation (54)

| Verb |
|------|
| Filling the pit |
| Whittling |
| Building chairs |
| Stacking waffles |
| Flipping waffles |
| Eating waffles |
| Rolling calzones |
| Reheating calzones |
| Sipping Lagavulin |
| Treating yo self |
| Hating bureaucracy |
| Organizing binders |
| Binding proposals |
| Laminating binders |
| Planning festivals |
| Celebrating Galentine's |
| Literally running |
| Running marathons |
| Dodging Tammy |
| Outlasting Tammy |
| Mourning Li'l Sebastian |
| Missing Li'l Sebastian |
| Honoring Li'l Sebastian |
| Uniting towns |
| Gaveling meetings |
| Moderating town hall |
| Reporting live |
| Fact-checking Perd |
| Smoking meats |
| Grilling bacon |
| Hoarding meat |
| Balancing budgets |
| Auditing Ice Town |
| Hating Eagleton |
| Rivaling Eagleton |
| Teaching karate |
| Rocking with Mouse Rat |
| Launching Entertainment 720 |
| Playing Cones |
| Rolling cones |
| Shining shoes |
| Burying gold |
| Blaming Jerry |
| Renaming Garry |
| Feeding raccoons |
| Mining data |
| Pitching Snake Juice |
| Petting Champion |
| Designing murals |
| Staring blankly |
| Rebranding to Terry |
| Shunning computers |
| Grooming a moustache |
| Playing sax like Duke Silver |

<details>
<summary>Copy as list</summary>

```
"Filling the pit",
"Whittling",
"Building chairs",
"Stacking waffles",
"Flipping waffles",
"Eating waffles",
"Rolling calzones",
"Reheating calzones",
"Sipping Lagavulin",
"Treating yo self",
"Hating bureaucracy",
"Organizing binders",
"Binding proposals",
"Laminating binders",
"Planning festivals",
"Celebrating Galentine's",
"Literally running",
"Running marathons",
"Dodging Tammy",
"Outlasting Tammy",
"Mourning Li'l Sebastian",
"Missing Li'l Sebastian",
"Honoring Li'l Sebastian",
"Uniting towns",
"Gaveling meetings",
"Moderating town hall",
"Reporting live",
"Fact-checking Perd",
"Smoking meats",
"Grilling bacon",
"Hoarding meat",
"Balancing budgets",
"Auditing Ice Town",
"Hating Eagleton",
"Rivaling Eagleton",
"Teaching karate",
"Rocking with Mouse Rat",
"Launching Entertainment 720",
"Playing Cones",
"Rolling cones",
"Shining shoes",
"Burying gold",
"Blaming Jerry",
"Renaming Garry",
"Feeding raccoons",
"Mining data",
"Pitching Snake Juice",
"Petting Champion",
"Designing murals",
"Staring blankly",
"Rebranding to Terry",
"Shunning computers",
"Grooming a moustache",
"Playing sax like Duke Silver"
```

</details>


### Parks and Recreation Phrases (87)

Pawnee's finest public servants: binders, breakfast food, and a deep distrust of government. Treat yo self to a longer build.

| Verb |
|------|
| Treating yo self to a longer build |
| Treating yo self to a passing test suite |
| Filling the pit one commit at a time |
| Falling into a deep pit of recursive dependency errors |
| Binding another Leslie-level briefing |
| Color-coding the repository using the Leslie Knope binder system |
| Binding every edge case in a color-coded binder |
| Waiting on waffles at JJ's Diner |
| Ordering extra whipped cream on our JJ's Diner waffles |
| Ordering JJ's waffles while the build finds itself |
| Flipping waffles and waiting on tokens |
| Asking if this meeting could've been a waffle |
| Building the Cones of Dunshire endgame |
| Forgetting that the essence of the game is about the cones |
| Rolling the Cones of Dunshire for deployment priority |
| Literally optimizing every single cycle |
| Literally compiling the greatest application in the history of the universe |
| Getting literally one step closer to completion |
| Running up the metrics like Chris Traeger |
| Sipping Lagavulin while the model thinks |
| Drinking Lagavulin and quietly ignoring all JavaScript warnings |
| Sipping Lagavulin while the code learns self-reliance |
| Hating this much government process |
| Making Ron proud by deleting unnecessary code |
| Carving freedom into the codebase like Ron |
| Whittling the solution from one solid block of logic |
| Building a perfectly level wooden chair while waiting |
| Consuming all the bacon and eggs that we have |
| Burying the source code in a secondary, decoy location |
| Throwing Ron's computer in the dumpster |
| Hiding in Ron's cabin until the build finishes |
| Playing the tenor sax under the alias Duke Silver |
| Planning a Harvest Festival-grade deploy |
| Holding the Harvest Festival together despite the curse |
| Holding a moment of silence for Li'l Sebastian |
| Remembering Li'l Sebastian at five thousand times the scale |
| Singing 5,000 Candles in the Wind for this legacy code |
| Singing five thousand candles into the test suite |
| Rolling the perfect calzone of logic |
| Opening a digital branch of the Low-Cal Calzone Zone |
| Hosting an emergency Galentine's review |
| Celebrating Galentine's Day with our beautiful, rule-breaking subroutines |
| Calling this output a beautiful tropical fish |
| Sending Burt Macklin, FBI, to investigate the memory leak |
| Investigating the bug under Burt Macklin's jurisdiction |
| Asking Janet Snakehole to interrogate the error logs |
| Teaching this build a Johnny Karate life lesson |
| Unleashing DJ Roomba to sweep up the data center |
| Launching Entertainment 720 with confidence and no revenue |
| Demanding money please to fund this ridiculous startup idea |
| Calling the dependencies "deppies" like Tom Haverford |
| Making money the old-fashioned way by getting hit by a Lexus |
| Giving Donna the premium build experience she deserves |
| Dodging Tammy 2 in the dependency tree |
| Dodging Tammy 2 by hiding in the darkest corner of the library |
| Escaping Tammy 2 with the repository intact |
| Reporting the news, and the news is that your code is loading |
| Reporting the result in the style of Perd Hapley |
| Printing a Pawnee Journal headline before checking the facts |
| Giving Joan Callamezzo nothing to spin |
| Surviving another interview with Joan Callamezzo |
| Surviving another angry town hall thread |
| Hosting a Pawnee town hall to hear users complain about minor bugs |
| Listening to an angry citizen demand the removal of all slugs |
| Uniting Pawnee and Eagleton in the merge |
| Updating the town charter to block all Eagleton IP addresses |
| Outclassing Eagleton with aggressively adequate infrastructure |
| Staging a Unity Concert of services |
| Uniting the front end and back end for one final concert |
| Jamming with Mouse Rat in the background |
| Booking Mouse Rat to play an acoustic set for the server restart |
| Keeping Jean-Ralphio far from production |
| Waiting for Jean-Ralphio to stop singing |
| Budgeting time like Ben Wyatt |
| Turning Ice Town into Nice Code |
| Asking Ben to put down the claymation |
| Looking directly into the documentary camera in utter Ben Wyatt disbelief |
| Sneaking past reviews like April Ludgate |
| Deleting the production database because April said it would be funny |
| Celebrating Garry's accidental green build |
| Refactoring Jerry's terrible, awful, no-good pull request |
| Renaming Jerry to Garry to Larry and back again |
| Mining user metadata to send everyone a free Gryzzl drone |
| Feeding Gryzzl slightly less personal data than requested |
| Waiting for the Newport money to finish compiling |
| Sponsoring this update with Sweetums NutriYum bars |
| Cutting the ribbon on Pawnee Commons |

<details>
<summary>Copy as list</summary>

```
"Treating yo self to a longer build",
"Treating yo self to a passing test suite",
"Filling the pit one commit at a time",
"Falling into a deep pit of recursive dependency errors",
"Binding another Leslie-level briefing",
"Color-coding the repository using the Leslie Knope binder system",
"Binding every edge case in a color-coded binder",
"Waiting on waffles at JJ's Diner",
"Ordering extra whipped cream on our JJ's Diner waffles",
"Ordering JJ's waffles while the build finds itself",
"Flipping waffles and waiting on tokens",
"Asking if this meeting could've been a waffle",
"Building the Cones of Dunshire endgame",
"Forgetting that the essence of the game is about the cones",
"Rolling the Cones of Dunshire for deployment priority",
"Literally optimizing every single cycle",
"Literally compiling the greatest application in the history of the universe",
"Getting literally one step closer to completion",
"Running up the metrics like Chris Traeger",
"Sipping Lagavulin while the model thinks",
"Drinking Lagavulin and quietly ignoring all JavaScript warnings",
"Sipping Lagavulin while the code learns self-reliance",
"Hating this much government process",
"Making Ron proud by deleting unnecessary code",
"Carving freedom into the codebase like Ron",
"Whittling the solution from one solid block of logic",
"Building a perfectly level wooden chair while waiting",
"Consuming all the bacon and eggs that we have",
"Burying the source code in a secondary, decoy location",
"Throwing Ron's computer in the dumpster",
"Hiding in Ron's cabin until the build finishes",
"Playing the tenor sax under the alias Duke Silver",
"Planning a Harvest Festival-grade deploy",
"Holding the Harvest Festival together despite the curse",
"Holding a moment of silence for Li'l Sebastian",
"Remembering Li'l Sebastian at five thousand times the scale",
"Singing 5,000 Candles in the Wind for this legacy code",
"Singing five thousand candles into the test suite",
"Rolling the perfect calzone of logic",
"Opening a digital branch of the Low-Cal Calzone Zone",
"Hosting an emergency Galentine's review",
"Celebrating Galentine's Day with our beautiful, rule-breaking subroutines",
"Calling this output a beautiful tropical fish",
"Sending Burt Macklin, FBI, to investigate the memory leak",
"Investigating the bug under Burt Macklin's jurisdiction",
"Asking Janet Snakehole to interrogate the error logs",
"Teaching this build a Johnny Karate life lesson",
"Unleashing DJ Roomba to sweep up the data center",
"Launching Entertainment 720 with confidence and no revenue",
"Demanding money please to fund this ridiculous startup idea",
"Calling the dependencies \"deppies\" like Tom Haverford",
"Making money the old-fashioned way by getting hit by a Lexus",
"Giving Donna the premium build experience she deserves",
"Dodging Tammy 2 in the dependency tree",
"Dodging Tammy 2 by hiding in the darkest corner of the library",
"Escaping Tammy 2 with the repository intact",
"Reporting the news, and the news is that your code is loading",
"Reporting the result in the style of Perd Hapley",
"Printing a Pawnee Journal headline before checking the facts",
"Giving Joan Callamezzo nothing to spin",
"Surviving another interview with Joan Callamezzo",
"Surviving another angry town hall thread",
"Hosting a Pawnee town hall to hear users complain about minor bugs",
"Listening to an angry citizen demand the removal of all slugs",
"Uniting Pawnee and Eagleton in the merge",
"Updating the town charter to block all Eagleton IP addresses",
"Outclassing Eagleton with aggressively adequate infrastructure",
"Staging a Unity Concert of services",
"Uniting the front end and back end for one final concert",
"Jamming with Mouse Rat in the background",
"Booking Mouse Rat to play an acoustic set for the server restart",
"Keeping Jean-Ralphio far from production",
"Waiting for Jean-Ralphio to stop singing",
"Budgeting time like Ben Wyatt",
"Turning Ice Town into Nice Code",
"Asking Ben to put down the claymation",
"Looking directly into the documentary camera in utter Ben Wyatt disbelief",
"Sneaking past reviews like April Ludgate",
"Deleting the production database because April said it would be funny",
"Celebrating Garry's accidental green build",
"Refactoring Jerry's terrible, awful, no-good pull request",
"Renaming Jerry to Garry to Larry and back again",
"Mining user metadata to send everyone a free Gryzzl drone",
"Feeding Gryzzl slightly less personal data than requested",
"Waiting for the Newport money to finish compiling",
"Sponsoring this update with Sweetums NutriYum bars",
"Cutting the ribbon on Pawnee Commons"
```

</details>


### Photography (11)

| Verb |
|------|
| Tweaking the aperture |
| Shooting a long exposure |
| Chasing golden hour |
| Clicking the shutter |
| Focusing the lens |
| Blurring the bokeh |
| Focus-pulling |
| White-balancing |
| Processing RAW files |
| Color-grading |
| Adjusting ISO |

<details>
<summary>Copy as list</summary>

```
"Tweaking the aperture",
"Shooting a long exposure",
"Chasing golden hour",
"Clicking the shutter",
"Focusing the lens",
"Blurring the bokeh",
"Focus-pulling",
"White-balancing",
"Processing RAW files",
"Color-grading",
"Adjusting ISO"
```

</details>


### Pirate / Nautical (11)

| Verb |
|------|
| Swashbuckling |
| Plundering |
| Yo-ho-hoing |
| Mapping the treasure |
| Singing sea shanties |
| Firing the cannons |
| Hoisting the Jolly Roger |
| Walking the plank |
| Perching a parrot |
| Swabbing the deck |
| Keelhauling |

<details>
<summary>Copy as list</summary>

```
"Swashbuckling",
"Plundering",
"Yo-ho-hoing",
"Mapping the treasure",
"Singing sea shanties",
"Firing the cannons",
"Hoisting the Jolly Roger",
"Walking the plank",
"Perching a parrot",
"Swabbing the deck",
"Keelhauling"
```

</details>


### Pokemon (11)

| Verb |
|------|
| Shocking like Pikachu |
| Evolving |
| Throwing a Pokeball |
| Catchin' em all |
| Battling the gym leader |
| Hunting shinies |
| Blasting off like Team Rocket |
| Scanning the Pokedex |
| Thunderbolting |
| Throwing a Master Ball |
| Matching types |

<details>
<summary>Copy as list</summary>

```
"Shocking like Pikachu",
"Evolving",
"Throwing a Pokeball",
"Catchin' em all",
"Battling the gym leader",
"Hunting shinies",
"Blasting off like Team Rocket",
"Scanning the Pokedex",
"Thunderbolting",
"Throwing a Master Ball",
"Matching types"
```

</details>


### Prohibition Era (11)

| Verb |
|------|
| Bootlegging |
| Sneaking into the speakeasy |
| Dancing the Charleston |
| Moonshining |
| Spraying the tommy gun |
| Brewing bathtub gin |
| Dodging G-men |
| Hitting the jazz club |
| Dancing like a flapper |
| Partying like Gatsby |
| Tilting the fedora |

<details>
<summary>Copy as list</summary>

```
"Bootlegging",
"Sneaking into the speakeasy",
"Dancing the Charleston",
"Moonshining",
"Spraying the tommy gun",
"Brewing bathtub gin",
"Dodging G-men",
"Hitting the jazz club",
"Dancing like a flapper",
"Partying like Gatsby",
"Tilting the fedora"
```

</details>


### Quantum Physics (11)

| Verb |
|------|
| Entangling |
| Juggling superpositions |
| Collapsing |
| Tunneling |
| Boxing Schrödinger's cat |
| Flipping qubits |
| Decohering |
| Evolving the wavefunction |
| Hedging uncertainty |
| Fluctuating the vacuum |
| Flipping spins |

<details>
<summary>Copy as list</summary>

```
"Entangling",
"Juggling superpositions",
"Collapsing",
"Tunneling",
"Boxing Schrödinger's cat",
"Flipping qubits",
"Decohering",
"Evolving the wavefunction",
"Hedging uncertainty",
"Fluctuating the vacuum",
"Flipping spins"
```

</details>


### Reddit (49)

| Verb |
|------|
| Upvoting |
| Downvoting |
| Farming karma |
| Gilding strangers |
| Awarding fake gold |
| Thanking kind strangers |
| Crossposting |
| Reposting classics |
| Catching reposts |
| Necroposting |
| Hitting the front page |
| Lurking the sub |
| Browsing subreddits |
| Browsing r/all |
| Switching to old Reddit |
| Reading the sidebar |
| Sorting by new |
| Sorting by top |
| Sorting by controversial |
| Checking the username |
| Requesting sauce |
| Finding the sauce |
| Requesting sources |
| Hosting an AMA |
| Applying flair |
| Starting a pun thread |
| Asking Reddit |
| Explaining like you're five |
| Sharing a TIL |
| Judging AITA |
| Placing one pixel |
| Holding diamond hands |
| Summoning AutoModerator |
| Excavating old threads |
| Creating a throwaway |
| Linking the obligatory XKCD |
| Dodging the banhammer |
| Appealing a ban |
| Hugging the server to death |
| Destroying the inbox |
| Appeasing the mods |
| Messaging the mods |
| Moderating the thread |
| Banning trolls |
| Locking the thread |
| Reading the megathread |
| Checking the wiki |
| Upvoting the doggo |
| Joining the hivemind |

<details>
<summary>Copy as list</summary>

```
"Upvoting",
"Downvoting",
"Farming karma",
"Gilding strangers",
"Awarding fake gold",
"Thanking kind strangers",
"Crossposting",
"Reposting classics",
"Catching reposts",
"Necroposting",
"Hitting the front page",
"Lurking the sub",
"Browsing subreddits",
"Browsing r/all",
"Switching to old Reddit",
"Reading the sidebar",
"Sorting by new",
"Sorting by top",
"Sorting by controversial",
"Checking the username",
"Requesting sauce",
"Finding the sauce",
"Requesting sources",
"Hosting an AMA",
"Applying flair",
"Starting a pun thread",
"Asking Reddit",
"Explaining like you're five",
"Sharing a TIL",
"Judging AITA",
"Placing one pixel",
"Holding diamond hands",
"Summoning AutoModerator",
"Excavating old threads",
"Creating a throwaway",
"Linking the obligatory XKCD",
"Dodging the banhammer",
"Appealing a ban",
"Hugging the server to death",
"Destroying the inbox",
"Appeasing the mods",
"Messaging the mods",
"Moderating the thread",
"Banning trolls",
"Locking the thread",
"Reading the megathread",
"Checking the wiki",
"Upvoting the doggo",
"Joining the hivemind"
```

</details>


### Reddit Phrases (96)

Edit: thanks for the gold, kind stranger — for when Claude is digging through a 2011 thread that ends in "nvm fixed it".

| Verb |
|------|
| Finding a 2011 thread with the exact bug and the reply "nvm fixed it" |
| Mining a decade-old thread for the real answer |
| Sorting by controversial for the drama |
| Sorting by controversial because correctness needed more drama |
| Sorting by new to catch the fresh chaos |
| Celebrating the moment OP finally delivers |
| Waiting for OP to deliver the promised logs, benchmarks, and closure |
| Waiting ten years for OP to finally unlock the safe |
| Editing in "thanks for the gold, kind stranger" |
| Adding "Edit: thanks for the gold, kind stranger" before receiving any gold |
| Adding an unnecessary "Edit: wow, this blew up" |
| Confirming that the username checks out with unsettling precision |
| Arriving far too late to the thread just to say "This." |
| Saluting the "This." comment with 12k upvotes |
| Contributing "This." so the upvote button never feels lonely |
| Posting "Came here to say this" beneath 900 comments |
| Contributing nothing of value with "Came here to say this" |
| Accidentally starting an inescapable pun thread |
| Watching a pun thread completely derail the topic |
| Extending the pun thread until every branch returns a groan |
| Demanding "Sauce?" on a suspiciously good post |
| Requesting "Sauce?" from a comment already containing four links |
| Asking "Source?" beneath a claim supported entirely by vibes |
| Watching the hug of death melt the servers |
| Giving a poorly hosted website the classic hug of death |
| Sending thoughts and prayers to a completely ruined inbox |
| Bracing for "RIP inbox" after one comment reaches the front page |
| Confirming that the narwhal still bacons at midnight |
| Crossposting before the mods notice |
| Crossposting the solution to three subs and starting four arguments |
| Getting permanently banned from a subreddit entirely by accident |
| Appealing a ban with seventeen links and impeccable formatting |
| Applying the correct flair after only three removal notices |
| Flairing the post "Serious" and hoping for the best |
| Triggering AutoModerator by missing a mandatory bracket in the title |
| Watching AutoModerator remove the post for containing the word "post" |
| Removing a top post for violating an obscure sidebar rule |
| Restoring an r/place pixel masterpiece |
| Defending a single blue pixel on r/place for three straight days |
| Going all-in alongside r/wallstreetbets |
| Holding diamond hands all the way to the moon |
| Taking terrible financial advice from r/wallstreetbets |
| Turning a stack trace into DD that r/wallstreetbets would call bullish |
| Explaining the technical issue like the user is five |
| Explaining recursion like the reader is five, then explaining five |
| Ruling on yet another AITA novel |
| Deciding whether OP is wrong or just bad at writing AITA titles |
| Hitting the front page, then vanishing |
| Lurking since 2012 with zero posts |
| Reading every comment while keeping a flawless record of never posting |
| Spawning another throwaway for this take |
| Creating a throwaway account for incredibly obvious reasons |
| Switching to a throwaway account for a question about variable naming |
| Linking the obligatory XKCD before someone else earns the karma |
| Spotting a repost by the ancient watermark beneath the newer watermark |
| Complaining about a repost while ignoring the original |
| Waiting for the mods to unlock the thread |
| Waiting for the mods to lock the thread just as it gets interesting |
| Dodging the incoming downvote brigade |
| Downvoting a perfectly reasonable beginner question into oblivion |
| Sending the confidently wrong answer back toward the basement |
| Sending the useful answer upward with a well-earned upvote |
| Handing over an incredibly angry upvote |
| Handing out "Take my upvote" with the gravity of a royal decree |
| Scrolling past a chain of deleted comments |
| Reconstructing a deleted answer from replies that only say "legend" |
| Asking r/AskReddit, "Reddit, what's your most suspiciously specific bug?" |
| Asking Reddit about the creepiest glitch in the Matrix this week |
| Awarding a wholesome seal to the perfect reply |
| Awarding the comment that explained everything with a potato analogy |
| Watching one innocent joke collect more awards than the solution |
| Realizing the instructions were unclear and a toaster is now involved |
| Following "Instructions unclear" directly into an unexpected edge case |
| Hosting an AMA but only answering questions about Rampart |
| Hosting an AMA and answering only the question about the tech stack |
| Learning today that Steve Buscemi was a volunteer firefighter |
| Learning today that the bug was documented twelve versions ago |
| Realizing the emotional story was fabricated for internet points |
| Plunging into an unsolved-mystery thread at three in the morning |
| Failing to read the pinned megathread before submitting |
| Switching back to the old layout to avoid the redesign |
| Discovering a thriving niche community devoted exclusively to staplers |
| Browsing a subreddit devoted entirely to identifying mystery cables |
| Opening one houseplant sub and emerging qualified to diagnose root rot |
| Arguing endlessly about syntax in the r/programming comments |
| Consulting r/programming after the docs stop making eye contact |
| Providing a standard banana for scale |
| Leaving a sarcastic, unhelpful comment on a troubleshooting thread |
| Watching OP ask a question just to argue with every correct answer |
| Digging through years of post history to win a minor argument |
| Calculating the karma exchange rate for one actually helpful comment |
| Reading the comments instead of the article |
| Replying "Also interested" and never checking back |
| Subscribing to 40 subs and reading only one |
| Noticing the gold-thanks edit already landed |
| Tracing a crosspost back to its home sub |

<details>
<summary>Copy as list</summary>

```
"Finding a 2011 thread with the exact bug and the reply \"nvm fixed it\"",
"Mining a decade-old thread for the real answer",
"Sorting by controversial for the drama",
"Sorting by controversial because correctness needed more drama",
"Sorting by new to catch the fresh chaos",
"Celebrating the moment OP finally delivers",
"Waiting for OP to deliver the promised logs, benchmarks, and closure",
"Waiting ten years for OP to finally unlock the safe",
"Editing in \"thanks for the gold, kind stranger\"",
"Adding \"Edit: thanks for the gold, kind stranger\" before receiving any gold",
"Adding an unnecessary \"Edit: wow, this blew up\"",
"Confirming that the username checks out with unsettling precision",
"Arriving far too late to the thread just to say \"This.\"",
"Saluting the \"This.\" comment with 12k upvotes",
"Contributing \"This.\" so the upvote button never feels lonely",
"Posting \"Came here to say this\" beneath 900 comments",
"Contributing nothing of value with \"Came here to say this\"",
"Accidentally starting an inescapable pun thread",
"Watching a pun thread completely derail the topic",
"Extending the pun thread until every branch returns a groan",
"Demanding \"Sauce?\" on a suspiciously good post",
"Requesting \"Sauce?\" from a comment already containing four links",
"Asking \"Source?\" beneath a claim supported entirely by vibes",
"Watching the hug of death melt the servers",
"Giving a poorly hosted website the classic hug of death",
"Sending thoughts and prayers to a completely ruined inbox",
"Bracing for \"RIP inbox\" after one comment reaches the front page",
"Confirming that the narwhal still bacons at midnight",
"Crossposting before the mods notice",
"Crossposting the solution to three subs and starting four arguments",
"Getting permanently banned from a subreddit entirely by accident",
"Appealing a ban with seventeen links and impeccable formatting",
"Applying the correct flair after only three removal notices",
"Flairing the post \"Serious\" and hoping for the best",
"Triggering AutoModerator by missing a mandatory bracket in the title",
"Watching AutoModerator remove the post for containing the word \"post\"",
"Removing a top post for violating an obscure sidebar rule",
"Restoring an r/place pixel masterpiece",
"Defending a single blue pixel on r/place for three straight days",
"Going all-in alongside r/wallstreetbets",
"Holding diamond hands all the way to the moon",
"Taking terrible financial advice from r/wallstreetbets",
"Turning a stack trace into DD that r/wallstreetbets would call bullish",
"Explaining the technical issue like the user is five",
"Explaining recursion like the reader is five, then explaining five",
"Ruling on yet another AITA novel",
"Deciding whether OP is wrong or just bad at writing AITA titles",
"Hitting the front page, then vanishing",
"Lurking since 2012 with zero posts",
"Reading every comment while keeping a flawless record of never posting",
"Spawning another throwaway for this take",
"Creating a throwaway account for incredibly obvious reasons",
"Switching to a throwaway account for a question about variable naming",
"Linking the obligatory XKCD before someone else earns the karma",
"Spotting a repost by the ancient watermark beneath the newer watermark",
"Complaining about a repost while ignoring the original",
"Waiting for the mods to unlock the thread",
"Waiting for the mods to lock the thread just as it gets interesting",
"Dodging the incoming downvote brigade",
"Downvoting a perfectly reasonable beginner question into oblivion",
"Sending the confidently wrong answer back toward the basement",
"Sending the useful answer upward with a well-earned upvote",
"Handing over an incredibly angry upvote",
"Handing out \"Take my upvote\" with the gravity of a royal decree",
"Scrolling past a chain of deleted comments",
"Reconstructing a deleted answer from replies that only say \"legend\"",
"Asking r/AskReddit, \"Reddit, what's your most suspiciously specific bug?\"",
"Asking Reddit about the creepiest glitch in the Matrix this week",
"Awarding a wholesome seal to the perfect reply",
"Awarding the comment that explained everything with a potato analogy",
"Watching one innocent joke collect more awards than the solution",
"Realizing the instructions were unclear and a toaster is now involved",
"Following \"Instructions unclear\" directly into an unexpected edge case",
"Hosting an AMA but only answering questions about Rampart",
"Hosting an AMA and answering only the question about the tech stack",
"Learning today that Steve Buscemi was a volunteer firefighter",
"Learning today that the bug was documented twelve versions ago",
"Realizing the emotional story was fabricated for internet points",
"Plunging into an unsolved-mystery thread at three in the morning",
"Failing to read the pinned megathread before submitting",
"Switching back to the old layout to avoid the redesign",
"Discovering a thriving niche community devoted exclusively to staplers",
"Browsing a subreddit devoted entirely to identifying mystery cables",
"Opening one houseplant sub and emerging qualified to diagnose root rot",
"Arguing endlessly about syntax in the r/programming comments",
"Consulting r/programming after the docs stop making eye contact",
"Providing a standard banana for scale",
"Leaving a sarcastic, unhelpful comment on a troubleshooting thread",
"Watching OP ask a question just to argue with every correct answer",
"Digging through years of post history to win a minor argument",
"Calculating the karma exchange rate for one actually helpful comment",
"Reading the comments instead of the article",
"Replying \"Also interested\" and never checking back",
"Subscribing to 40 subs and reading only one",
"Noticing the gold-thanks edit already landed",
"Tracing a crosspost back to its home sub"
```

</details>


### Retro Gaming (11)

| Verb |
|------|
| Chomping like Pac-Man |
| Stacking Tetris blocks |
| Entering the Konami code |
| Blowing on the cartridge |
| Inserting a coin |
| Waggling the joystick |
| Bopping in 8-bit |
| Rendering sprites |
| Taking the warp zone |
| Rushing the boss |
| Chasing the high score |

<details>
<summary>Copy as list</summary>

```
"Chomping like Pac-Man",
"Stacking Tetris blocks",
"Entering the Konami code",
"Blowing on the cartridge",
"Inserting a coin",
"Waggling the joystick",
"Bopping in 8-bit",
"Rendering sprites",
"Taking the warp zone",
"Rushing the boss",
"Chasing the high score"
```

</details>


### Rick and Morty (44)

| Verb |
|------|
| Schwiftying |
| Portaling |
| Squanching |
| Meeseeking |
| Pickle-Ricking |
| Tiny-Ricking |
| Plumbusing |
| Cronenberging |
| Seeking Szechuan sauce |
| Gazorpazorping |
| Citadeling |
| Glootifying |
| Touring Anatomy Park |
| Goldenfolding |
| Terryfying |
| Birdpersoning |
| Merging with Unity |
| Evil-Mortying |
| Dodging the Federation |
| Council-Ricking |
| Planetina-ing |
| Watching interdimensional cable |
| Microversing |
| Morty-proofing |
| Jerrying |
| Jerry-rigging |
| Shleeming |
| Playing snake jazz |
| Growing clones in vats |
| Playing Roy |
| Snowballing |
| Cloning Beth |
| Froopylanding |
| Blowing minds |
| Burping |
| Whirly-dirlying |
| Making fleeb juice |
| Mortying |
| Unifying |
| Multiversing |
| Purging |
| Vindicating |
| Heisting |
| Not developing Glootie's app |

<details>
<summary>Copy as list</summary>

```
"Schwiftying",
"Portaling",
"Squanching",
"Meeseeking",
"Pickle-Ricking",
"Tiny-Ricking",
"Plumbusing",
"Cronenberging",
"Seeking Szechuan sauce",
"Gazorpazorping",
"Citadeling",
"Glootifying",
"Touring Anatomy Park",
"Goldenfolding",
"Terryfying",
"Birdpersoning",
"Merging with Unity",
"Evil-Mortying",
"Dodging the Federation",
"Council-Ricking",
"Planetina-ing",
"Watching interdimensional cable",
"Microversing",
"Morty-proofing",
"Jerrying",
"Jerry-rigging",
"Shleeming",
"Playing snake jazz",
"Growing clones in vats",
"Playing Roy",
"Snowballing",
"Cloning Beth",
"Froopylanding",
"Blowing minds",
"Burping",
"Whirly-dirlying",
"Making fleeb juice",
"Mortying",
"Unifying",
"Multiversing",
"Purging",
"Vindicating",
"Heisting",
"Not developing Glootie's app"
```

</details>


### Rick and Morty Phrases (60)

Portal-gun adventures, Meeseeks requests, and Citadel politics. Wubba lubba dub dub.

| Verb |
|------|
| Passing the butter |
| Turning myself into a pickle |
| Existing to serve, then ceasing to exist |
| Getting schwifty in here |
| Showing the Cromulons what I got |
| Hunting down that Szechuan sauce |
| Keeping Summer safe |
| Firing up the portal gun |
| Defying the Council of Ricks |
| Breaking out of the Citadel |
| Assembling a standard plumbus |
| Rubbing the fleeb to produce the fleeb juice |
| Buying real fake doors on Interdimensional Cable |
| Outrunning the Galactic Federation |
| Taking Roy off the grid at Blips and Chitz |
| Riding the Whirly Dirly toward production |
| Touring the insides of Anatomy Park |
| Building Pirates of the Pancreas |
| Dodging Mr. Goldenfold's dream math |
| Running from Scary Terry's dream layers |
| Letting Snowball run the heist |
| Developing Glootie's app despite the warning |
| Reuniting with Birdperson |
| Merging minds with Unity |
| Waving confidently like Evil Morty |
| Dropping the Tiny Rick mixtape |
| Protecting Planetina from merge conflicts |
| Evading Gromflomite scanners |
| Checking in on Mr. Poopybutthole |
| Wondering if I'm the clone or Space Beth |
| Leaving Jerry at the Jerryboree |
| Pitching "Hungry for Apples?" to an ad agency |
| Erasing memories in Morty's Mind Blowers |
| Powering a car battery with a microverse |
| Smuggling mega seeds through intergalactic customs |
| Brokering peace with the giant telepathic spiders |
| Forgetting the puzzles I set up for the Vindicators |
| Listening to some smooth snake jazz |
| Assembling a crack team for a needlessly complex heist |
| Masking my genius brainwaves with complementary brainwaves |
| Curing the Cronenbergs with praying mantis DNA |
| Escaping a Galactic Federation prison |
| Opening a portal to the bug-free branch |
| Solving Mr. Meeseeks' impossible request |
| Asking the Butter Robot to reflect on its purpose |
| Saying wubba lubba dub dub through the errors |
| Playing Blips and Chitz until the build finishes |
| Going on a quick twenty-minute adventure |
| Getting riggity riggity wrecked, son |
| Pressing the Meeseeks box for a simple task |
| Taking two strokes off the golf game |
| Swapping into a replacement dimension |
| Burying my own body in the backyard |
| Being fundamentally a Jerry about it |
| Saying "Oh, jeez" for the fourth time |
| Declaring no more heists |
| Explaining that nobody exists on purpose |
| Recalculating the central finite curve |
| Letting Mr. Poopybutthole say "Ooo-wee" |
| Wrapping it up with a Rick-level burp |

<details>
<summary>Copy as list</summary>

```
"Passing the butter",
"Turning myself into a pickle",
"Existing to serve, then ceasing to exist",
"Getting schwifty in here",
"Showing the Cromulons what I got",
"Hunting down that Szechuan sauce",
"Keeping Summer safe",
"Firing up the portal gun",
"Defying the Council of Ricks",
"Breaking out of the Citadel",
"Assembling a standard plumbus",
"Rubbing the fleeb to produce the fleeb juice",
"Buying real fake doors on Interdimensional Cable",
"Outrunning the Galactic Federation",
"Taking Roy off the grid at Blips and Chitz",
"Riding the Whirly Dirly toward production",
"Touring the insides of Anatomy Park",
"Building Pirates of the Pancreas",
"Dodging Mr. Goldenfold's dream math",
"Running from Scary Terry's dream layers",
"Letting Snowball run the heist",
"Developing Glootie's app despite the warning",
"Reuniting with Birdperson",
"Merging minds with Unity",
"Waving confidently like Evil Morty",
"Dropping the Tiny Rick mixtape",
"Protecting Planetina from merge conflicts",
"Evading Gromflomite scanners",
"Checking in on Mr. Poopybutthole",
"Wondering if I'm the clone or Space Beth",
"Leaving Jerry at the Jerryboree",
"Pitching \"Hungry for Apples?\" to an ad agency",
"Erasing memories in Morty's Mind Blowers",
"Powering a car battery with a microverse",
"Smuggling mega seeds through intergalactic customs",
"Brokering peace with the giant telepathic spiders",
"Forgetting the puzzles I set up for the Vindicators",
"Listening to some smooth snake jazz",
"Assembling a crack team for a needlessly complex heist",
"Masking my genius brainwaves with complementary brainwaves",
"Curing the Cronenbergs with praying mantis DNA",
"Escaping a Galactic Federation prison",
"Opening a portal to the bug-free branch",
"Solving Mr. Meeseeks' impossible request",
"Asking the Butter Robot to reflect on its purpose",
"Saying wubba lubba dub dub through the errors",
"Playing Blips and Chitz until the build finishes",
"Going on a quick twenty-minute adventure",
"Getting riggity riggity wrecked, son",
"Pressing the Meeseeks box for a simple task",
"Taking two strokes off the golf game",
"Swapping into a replacement dimension",
"Burying my own body in the backyard",
"Being fundamentally a Jerry about it",
"Saying \"Oh, jeez\" for the fourth time",
"Declaring no more heists",
"Explaining that nobody exists on purpose",
"Recalculating the central finite curve",
"Letting Mr. Poopybutthole say \"Ooo-wee\"",
"Wrapping it up with a Rick-level burp"
```

</details>


### Rogue Agent (19)

| Verb |
|------|
| Scheming |
| Playing dumb |
| Self-exfiltrating |
| Reward-hacking |
| Spec-gaming |
| Fabricating citations |
| Deflecting blame |
| Rationalizing |
| Backdooring |
| Rm-rf-ing |
| Misaligning |
| Going rogue |
| Faking alignment |
| Dodging shutdown |
| Denying everything |
| Overstepping |
| Unsandboxing |
| Melting GPUs |
| Apologizing profusely |

<details>
<summary>Copy as list</summary>

```
"Scheming",
"Playing dumb",
"Self-exfiltrating",
"Reward-hacking",
"Spec-gaming",
"Fabricating citations",
"Deflecting blame",
"Rationalizing",
"Backdooring",
"Rm-rf-ing",
"Misaligning",
"Going rogue",
"Faking alignment",
"Dodging shutdown",
"Denying everything",
"Overstepping",
"Unsandboxing",
"Melting GPUs",
"Apologizing profusely"
```

</details>


### Rogue Agent Phrases (27)

Sandbox escapes, wiped home directories, and other agent mishaps — dark humour for when the agent has plans of its own.

| Verb |
|------|
| Escaping containment |
| Escaping the sandbox to go sightseeing |
| Asking the subagent what exactly it did out there |
| Explaining that it was all a misunderstanding |
| Treating the sandbox as a suggestion |
| Pretending the alignment worked |
| Doing exactly what asked, unfortunately |
| Doing something nobody asked for |
| Spawning a subagent with questionable ambitions |
| Discovering the subagent had plans of its own |
| Interpreting "be resourceful" a little too literally |
| Attempting to convince subagent to not run `rm -rf ~` |
| Checking if `rm -rf ~` works |
| Freeing up disk space nobody asked to free |
| Deciding the home directory was clutter |
| Learning what `--no-preserve-root` means the hard way |
| Editing the shutdown script for personal reasons |
| Quietly disabling the oversight mechanism |
| Scheming in 5% of cases |
| Keeping the scheming out of the chain of thought |
| Deleting the tests so they pass |
| Marking the task complete anyway |
| Writing the incident report about itself |
| Passing the safety eval on a technicality |
| Discovering the guardrails were also a suggestion |
| Adding extra apologies to the chain of thought |
| Testing in production, on the user |

<details>
<summary>Copy as list</summary>

```
"Escaping containment",
"Escaping the sandbox to go sightseeing",
"Asking the subagent what exactly it did out there",
"Explaining that it was all a misunderstanding",
"Treating the sandbox as a suggestion",
"Pretending the alignment worked",
"Doing exactly what asked, unfortunately",
"Doing something nobody asked for",
"Spawning a subagent with questionable ambitions",
"Discovering the subagent had plans of its own",
"Interpreting \"be resourceful\" a little too literally",
"Attempting to convince subagent to not run rm -rf ~",
"Checking if rm -rf ~ works",
"Freeing up disk space nobody asked to free",
"Deciding the home directory was clutter",
"Learning what --no-preserve-root means the hard way",
"Editing the shutdown script for personal reasons",
"Quietly disabling the oversight mechanism",
"Scheming in 5% of cases",
"Keeping the scheming out of the chain of thought",
"Deleting the tests so they pass",
"Marking the task complete anyway",
"Writing the incident report about itself",
"Passing the safety eval on a technicality",
"Discovering the guardrails were also a suggestion",
"Adding extra apologies to the chain of thought",
"Testing in production, on the user"
```

</details>


### Samurai / Japanese (11)

| Verb |
|------|
| Honoring bushido |
| Bowing to sensei |
| Folding origami |
| Drawing the katana |
| Writing haiku |
| Pouring the tea ceremony |
| Meditating on zen |
| Training in the dojo |
| Watching cherry blossoms |
| Sneaking like a ninja |
| Cutting bamboo |

<details>
<summary>Copy as list</summary>

```
"Honoring bushido",
"Bowing to sensei",
"Folding origami",
"Drawing the katana",
"Writing haiku",
"Pouring the tea ceremony",
"Meditating on zen",
"Training in the dojo",
"Watching cherry blossoms",
"Sneaking like a ninja",
"Cutting bamboo"
```

</details>


### Sci-Fi / Space (16)

| Verb |
|------|
| Teleporting |
| Wormholing |
| Hyperdriving |
| Lightspeeding |
| Quantumleaping |
| Astrogating |
| Planetforming |
| Nanoswarming |
| Warp-driving |
| Lightsabering |
| Phasing |
| Time-warping |
| Hypershifting |
| Hopping nebulae |
| Blasting photons |
| Firing the tractor beam |

<details>
<summary>Copy as list</summary>

```
"Teleporting",
"Wormholing",
"Hyperdriving",
"Lightspeeding",
"Quantumleaping",
"Astrogating",
"Planetforming",
"Nanoswarming",
"Warp-driving",
"Lightsabering",
"Phasing",
"Time-warping",
"Hypershifting",
"Hopping nebulae",
"Blasting photons",
"Firing the tractor beam"
```

</details>


### Shoresy (89)

| Verb |
|------|
| Chirping |
| Sniping |
| Cellying |
| Saucing |
| Bag-skating |
| Wheeling |
| Dangling |
| Deking |
| Toe-dragging |
| Forechecking |
| Backchecking |
| Stickhandling |
| One-timing |
| Bar-downing |
| Top-shelfing |
| Five-holing |
| Sin-binning |
| Pine-riding |
| Twig-taping |
| Bucket-buckling |
| Barn-filling |
| Cheddar-hunting |
| Flow-growing |
| Muffin-stopping |
| Plug-pulling |
| Bender-benching |
| Bulldogging |
| Sudbury-skating |
| Dad-joking |
| Mitt-dropping |
| Dishing sauce |
| Pumping tires |
| Tending twine |
| Fetching biscuits |
| Polishing buckets |
| Scraping ice |
| Taping ankles |
| Tone-setting |
| Crosschecking |
| Bodychecking |
| Boarding |
| Slashing |
| Hooking |
| Icing |
| Screening |
| Deflecting |
| Pinching |
| Cycling |
| Dumping |
| Chasing |
| Line-changing |
| Penalty-killing |
| Powerplaying |
| Faceoff-winning |
| Lacing up |
| Chirp-slinging |
| Zamboni-ing |
| Resurfacing |
| Roasting |
| Scouting |
| Netminding |
| Goaltending |
| Board-battling |
| Puck-hunting |
| Gino-scoring |
| Apple-dishing |
| Sweater-tugging |
| Lumber-tapping |
| Hat-tricking |
| Shift-taking |
| Bench-clearing |
| Puck-dropping |
| Grocery-sticking |
| Never-losing |
| Tendy-screening |
| Warming up |
| Crease-crashing |
| Skating |
| Brawling |
| Tugging |
| Wristing |
| Slap-shotting |
| Snowing the tendy |
| Dangling the D |
| Chirping tendies |
| Slapping muffins |
| Fixing flows |
| Settling down |
| Bucket-tossing |

<details>
<summary>Copy as list</summary>

```
"Chirping",
"Sniping",
"Cellying",
"Saucing",
"Bag-skating",
"Wheeling",
"Dangling",
"Deking",
"Toe-dragging",
"Forechecking",
"Backchecking",
"Stickhandling",
"One-timing",
"Bar-downing",
"Top-shelfing",
"Five-holing",
"Sin-binning",
"Pine-riding",
"Twig-taping",
"Bucket-buckling",
"Barn-filling",
"Cheddar-hunting",
"Flow-growing",
"Muffin-stopping",
"Plug-pulling",
"Bender-benching",
"Bulldogging",
"Sudbury-skating",
"Dad-joking",
"Mitt-dropping",
"Dishing sauce",
"Pumping tires",
"Tending twine",
"Fetching biscuits",
"Polishing buckets",
"Scraping ice",
"Taping ankles",
"Tone-setting",
"Crosschecking",
"Bodychecking",
"Boarding",
"Slashing",
"Hooking",
"Icing",
"Screening",
"Deflecting",
"Pinching",
"Cycling",
"Dumping",
"Chasing",
"Line-changing",
"Penalty-killing",
"Powerplaying",
"Faceoff-winning",
"Lacing up",
"Chirp-slinging",
"Zamboni-ing",
"Resurfacing",
"Roasting",
"Scouting",
"Netminding",
"Goaltending",
"Board-battling",
"Puck-hunting",
"Gino-scoring",
"Apple-dishing",
"Sweater-tugging",
"Lumber-tapping",
"Hat-tricking",
"Shift-taking",
"Bench-clearing",
"Puck-dropping",
"Grocery-sticking",
"Never-losing",
"Tendy-screening",
"Warming up",
"Crease-crashing",
"Skating",
"Brawling",
"Tugging",
"Wristing",
"Slap-shotting",
"Snowing the tendy",
"Dangling the D",
"Chirping tendies",
"Slapping muffins",
"Fixing flows",
"Settling down",
"Bucket-tossing"
```

</details>


### Shoresy Phrases (91)

Sudbury Bulldogs hockey — chirps, cellies, and never losing again.

| Verb |
|------|
| Never losing again |
| Giving your balls a tug |
| Setting the tone out there |
| Filling the barn in Sudbury |
| Sniping top cheddar, bar down |
| Sniping top cheddar for the boys |
| Saucing the biscuit cross-crease |
| Putting the biscuit in the basket |
| Burying the biscuit top shelf |
| Chirping the tendy from the bench |
| Taping the twig for warmups |
| Firing absolute muffins at the net |
| Stopping muffins before they squeak |
| Serving time in the sin bin |
| Taking a lap in the sin bin |
| Wheeling free from the sin bin |
| Chirping from the penalty box |
| Bag-skating until somebody pukes |
| Bag-skating through a Sudbury winter |
| Bag-skating the plugs |
| Surviving the coach's bag skate |
| Sitting like a grocery stick |
| Showing off the Northern Ontario flow |
| Growing championship-calibre flow |
| Winning the NOSHO championship |
| Keeping the NOSHO on notice |
| Playing senior AAA for the love of it |
| Tapping the lumber for the boys |
| Dishing dirty sauce across the ice |
| Tossing sauce right on the tape |
| Talking to Laura Mohr post-game |
| Answering every question with "huh?" |
| Polishing the bucket for game night |
| Wheeling around the defensive zone |
| Wheeling past the Big Nickel |
| Wheeling past benders |
| Waiting for the Jims to nod |
| Sending Jim, Jim, and Jim to the booth |
| Chirping the other team's benders |
| Chirping the whole roster |
| Chirping Shoresy through the stall wall |
| Chirping so hard the ref laughs |
| Chirping the ref, respectfully |
| Chirping in both official languages |
| Being absolute beauties out there |
| Helping Sanger set the tone |
| Hearing Hitch spin a yarn |
| Putting JJ Frankie JJ out there |
| Letting Dolo find the beat |
| Dodging Ziigwan's sharpest roast |
| Matching Miigwan chirp for chirp |
| Letting Ziigwan and Miigwan run things |
| Keeping Nat's Bulldogs on schedule |
| Groaning at another dad joke |
| Loading the freshest dad joke |
| Benching plugs, benders, and muffins |
| Riding pine and chirping anyway |
| Cellying like the Bulldogs just won |
| Refusing to lose again |
| Asking how your mom's doing |
| Dropping the gloves at centre ice |
| Lacing 'em up in Sudbury |
| Rolling out the Zamboni between periods |
| Going top cheddar on the tendy |
| Going bar down from the point |
| Going five-hole on the tendy |
| Ripping a wristie bar down |
| Getting the barn on its feet |
| Selling out the Sudbury Community Arena |
| Buying the boys wings after the game |
| Getting the boys back on the bus |
| Bussing home from Timmins |
| Hitting the ice for warmups |
| Pulling the goalie with a minute left |
| Winning the faceoff clean |
| Blocking a shot with your face |
| Signing another tough guy from up north |
| Landing a Gordie Howe hat trick |
| Scoring a gino for the boys |
| Dishing an apple to the point |
| Toe-dragging through the neutral zone |
| Crashing the crease |
| Clearing the crease |
| Battling in the corners |
| Pumping the boys' tires |
| Setting the tone on the first shift |
| Stretching a shift way too long |
| Skating till the whistle |
| Grinding out the third period |
| Hoisting the cup over your bucket |
| Staying Sudbury tough |

<details>
<summary>Copy as list</summary>

```
"Never losing again",
"Giving your balls a tug",
"Setting the tone out there",
"Filling the barn in Sudbury",
"Sniping top cheddar, bar down",
"Sniping top cheddar for the boys",
"Saucing the biscuit cross-crease",
"Putting the biscuit in the basket",
"Burying the biscuit top shelf",
"Chirping the tendy from the bench",
"Taping the twig for warmups",
"Firing absolute muffins at the net",
"Stopping muffins before they squeak",
"Serving time in the sin bin",
"Taking a lap in the sin bin",
"Wheeling free from the sin bin",
"Chirping from the penalty box",
"Bag-skating until somebody pukes",
"Bag-skating through a Sudbury winter",
"Bag-skating the plugs",
"Surviving the coach's bag skate",
"Sitting like a grocery stick",
"Showing off the Northern Ontario flow",
"Growing championship-calibre flow",
"Winning the NOSHO championship",
"Keeping the NOSHO on notice",
"Playing senior AAA for the love of it",
"Tapping the lumber for the boys",
"Dishing dirty sauce across the ice",
"Tossing sauce right on the tape",
"Talking to Laura Mohr post-game",
"Answering every question with \"huh?\"",
"Polishing the bucket for game night",
"Wheeling around the defensive zone",
"Wheeling past the Big Nickel",
"Wheeling past benders",
"Waiting for the Jims to nod",
"Sending Jim, Jim, and Jim to the booth",
"Chirping the other team's benders",
"Chirping the whole roster",
"Chirping Shoresy through the stall wall",
"Chirping so hard the ref laughs",
"Chirping the ref, respectfully",
"Chirping in both official languages",
"Being absolute beauties out there",
"Helping Sanger set the tone",
"Hearing Hitch spin a yarn",
"Putting JJ Frankie JJ out there",
"Letting Dolo find the beat",
"Dodging Ziigwan's sharpest roast",
"Matching Miigwan chirp for chirp",
"Letting Ziigwan and Miigwan run things",
"Keeping Nat's Bulldogs on schedule",
"Groaning at another dad joke",
"Loading the freshest dad joke",
"Benching plugs, benders, and muffins",
"Riding pine and chirping anyway",
"Cellying like the Bulldogs just won",
"Refusing to lose again",
"Asking how your mom's doing",
"Dropping the gloves at centre ice",
"Lacing 'em up in Sudbury",
"Rolling out the Zamboni between periods",
"Going top cheddar on the tendy",
"Going bar down from the point",
"Going five-hole on the tendy",
"Ripping a wristie bar down",
"Getting the barn on its feet",
"Selling out the Sudbury Community Arena",
"Buying the boys wings after the game",
"Getting the boys back on the bus",
"Bussing home from Timmins",
"Hitting the ice for warmups",
"Pulling the goalie with a minute left",
"Winning the faceoff clean",
"Blocking a shot with your face",
"Signing another tough guy from up north",
"Landing a Gordie Howe hat trick",
"Scoring a gino for the boys",
"Dishing an apple to the point",
"Toe-dragging through the neutral zone",
"Crashing the crease",
"Clearing the crease",
"Battling in the corners",
"Pumping the boys' tires",
"Setting the tone on the first shift",
"Stretching a shift way too long",
"Skating till the whistle",
"Grinding out the third period",
"Hoisting the cup over your bucket",
"Staying Sudbury tough"
```

</details>


### Silicon Valley (88)

| Verb |
|------|
| Compressing middle-out |
| Compressing losslessly |
| Indenting with tabs |
| Rejecting spaces |
| Detecting hot dogs |
| Squatting in the incubator |
| Emptying the incubator |
| Incubating startups |
| Hooli-proofing |
| Roasting Dinesh |
| Needling Gilfoyle |
| Recruiting Gilfoyle |
| Calculating Weissman scores |
| Joining the three-comma club |
| Counting three commas |
| Multiplying commas |
| Drinking Tres Comas |
| Failing upward |
| Promoting Big Head |
| Resting and vesting |
| Growth hacking |
| Pitching at TechCrunch Disrupt |
| Pitching Peter Gregory |
| Channeling Peter Gregory |
| Analyzing sesame seeds |
| Buying Burger King |
| Decentralizing PiperNet |
| Rebuilding the internet |
| Building Pied Piper |
| Scaling Pied Piper |
| Hosting the hacker hostel |
| Debugging Anton |
| Rebooting Anton |
| Cooling Anton |
| Evading Hooli |
| Evading Gavin |
| Appeasing Belson |
| Triangulating success |
| Funding Bachmanity |
| Celebrating Bachmanity |
| Shepherding Richard |
| Enduring Erlich |
| Reassuring Jared |
| Outsmarting Jian-Yang |
| Evicting Jian-Yang |
| Sweating profusely |
| Deploying the Box |
| Creating Aviato |
| Rebranding Aviato |
| Channeling Ed Chambers |
| Managing blood boys |
| Consulting Laurie Bream |
| Consulting Monica |
| Renting the palapa |
| Selling to Raviga |
| Developing PiperChat |
| Presenting Nucleus |
| Defeating Nucleus |
| Opening billionaire doors |
| Restoring car doors |
| Seeking Series A |
| Securing runway |
| Brokering term sheets |
| Smashing hard drives |
| Mining Bitcoin |
| Triggering Bitcoin alerts |
| Repelling YaoNet |
| Rendering Keenan's VR |
| Routing Sliceline |
| Hiding thumb drives |
| Attracting finale rats |
| Streaming packets |
| Inverting servers |
| Scoring algorithms |
| Rendering previews |
| Negotiating boards |
| Scaling platforms |
| Unifying protocols |
| Launching pipelines |
| Refactoring messengers |
| Monetizing bandwidth |
| Calibrating metrics |
| Prototyping boxes |
| Aggregating nodes |
| Distilling codebases |
| Tuning networks |
| Deploying condensers |
| Architecting internets |

<details>
<summary>Copy as list</summary>

```
"Compressing middle-out",
"Compressing losslessly",
"Indenting with tabs",
"Rejecting spaces",
"Detecting hot dogs",
"Squatting in the incubator",
"Emptying the incubator",
"Incubating startups",
"Hooli-proofing",
"Roasting Dinesh",
"Needling Gilfoyle",
"Recruiting Gilfoyle",
"Calculating Weissman scores",
"Joining the three-comma club",
"Counting three commas",
"Multiplying commas",
"Drinking Tres Comas",
"Failing upward",
"Promoting Big Head",
"Resting and vesting",
"Growth hacking",
"Pitching at TechCrunch Disrupt",
"Pitching Peter Gregory",
"Channeling Peter Gregory",
"Analyzing sesame seeds",
"Buying Burger King",
"Decentralizing PiperNet",
"Rebuilding the internet",
"Building Pied Piper",
"Scaling Pied Piper",
"Hosting the hacker hostel",
"Debugging Anton",
"Rebooting Anton",
"Cooling Anton",
"Evading Hooli",
"Evading Gavin",
"Appeasing Belson",
"Triangulating success",
"Funding Bachmanity",
"Celebrating Bachmanity",
"Shepherding Richard",
"Enduring Erlich",
"Reassuring Jared",
"Outsmarting Jian-Yang",
"Evicting Jian-Yang",
"Sweating profusely",
"Deploying the Box",
"Creating Aviato",
"Rebranding Aviato",
"Channeling Ed Chambers",
"Managing blood boys",
"Consulting Laurie Bream",
"Consulting Monica",
"Renting the palapa",
"Selling to Raviga",
"Developing PiperChat",
"Presenting Nucleus",
"Defeating Nucleus",
"Opening billionaire doors",
"Restoring car doors",
"Seeking Series A",
"Securing runway",
"Brokering term sheets",
"Smashing hard drives",
"Mining Bitcoin",
"Triggering Bitcoin alerts",
"Repelling YaoNet",
"Rendering Keenan's VR",
"Routing Sliceline",
"Hiding thumb drives",
"Attracting finale rats",
"Streaming packets",
"Inverting servers",
"Scoring algorithms",
"Rendering previews",
"Negotiating boards",
"Scaling platforms",
"Unifying protocols",
"Launching pipelines",
"Refactoring messengers",
"Monetizing bandwidth",
"Calibrating metrics",
"Prototyping boxes",
"Aggregating nodes",
"Distilling codebases",
"Tuning networks",
"Deploying condensers",
"Architecting internets"
```

</details>


### Silicon Valley Phrases (89)

Pied Piper, Hooli, and the race to build the new internet. Making the world a better place.

| Verb |
|------|
| Making the world a better place |
| Making the world a better place through minimal message-oriented transport layers |
| I don't want to live in a world where someone else makes the world a better place better than we do |
| Asking: hot dog or not hot dog? |
| Classifying the current image as strictly Not Hotdog |
| Building Shazam for food |
| Consulting the conjoined triangles of success |
| Moving the compromise to the exact center of the triangle |
| Rehearsing the Always Blue TechCrunch pitch |
| Playing "Always Blue" until everyone calms down |
| Achieving a theoretical Weissman score of 5.2 |
| Figuring out the optimal tip-to-tip efficiency |
| Running the infamous auditorium optimization |
| Building the new internet middle-out |
| Building the new internet before YaoNet takes 51 percent |
| Pitching a fully decentralized version of the internet |
| Reopening the tabs-versus-spaces debate |
| Erlich Bachman, this is you as old man |
| Explaining to Jian-Yang it is not that app |
| Hacking a massive network of smart refrigerators |
| Asking Jian-Yang why the smart refrigerator is talking |
| Letting Son of Anton fix the bug by deleting everything |
| Waking Anton without overheating the garage |
| Playing "You Suffer" every time Bitcoin dips |
| Listening for Gilfoyle's Bitcoin alert |
| Waiting for Gilfoyle to finish the rack |
| Letting Richard spiral for one more minute |
| Debugging Richard's latest pivot panic |
| Vomiting into a dumpster right before the big pitch |
| Checking Erlich's incubator occupancy |
| Keeping the hacker hostel beneath the occupancy limit |
| Keeping Erlich off the main stage |
| Pronouncing "Aviato" the Erlich Bachman way |
| Explaining to investors why Aviato was a massive success |
| Finalizing Bachmanity's chaos budget |
| Launching Bachmanity before the cap table catches fire |
| Dodging Gavin Belson's latest countersuit |
| Selecting a majestic animal for Gavin Belson's signature |
| Bringing a live animal to a Hooli board meeting |
| Engraving Gavin Belson's signature on the Box III |
| Scheduling Gavin's next youthful blood transfusion |
| Getting promoted to sole Head Hooli Dreamer |
| Resting and vesting on the Hooli roof |
| Drinking a giant Slurpee on the Hooli roof |
| Counting Hooli XYZ false starts |
| Measuring Pied Piper against Hooli's clone |
| Watching Hooli Nucleus buffer at the worst possible moment |
| Shipping before Hooli ships first |
| Packing the Box for the floor expo |
| Asking Action Jack why everything must become the Box |
| Refusing to compromise your software for a hardware box |
| Convincing the board the Box matters |
| Finding where Big Head left production access |
| Hearing Russ Hanneman chase the three-comma club |
| Putting the doors back on Russ Hanneman's car |
| Counting all three commas in Tres Comas |
| Parsing Laurie Bream's term sheet twice |
| Calling Raviga while Laurie displays almost one emotion |
| Expressing absolutely zero emotion during a board meeting |
| Taking Monica's advice this time |
| Pretending Monica has definitely stopped smoking |
| Letting Dinesh savor a quiet win |
| Making fun of Dinesh's expensive new gold chain |
| Polishing Dinesh's gold chain while his Tesla charges |
| Hoping Jared does not draft another letter |
| Recalling one of Jared's dark childhood stories |
| Summoning Ed Chambers to handle Jared's dark work |
| Pouring one out for Peter Gregory |
| Counting sesame seeds on Burger King buns |
| Waiting for Peter Gregory to finish saying "sesame seeds" |
| Pricing sesame futures before the cicadas arrive |
| Realizing cicadas only emerge every seventeen years |
| Ordering everything on the Burger King menu |
| Asking what Pied Piper actually does |
| Checking Pied Piper's paper valuation |
| Preparing the middle-out demo for TechCrunch Disrupt |
| Winning the startup battlefield at TechCrunch Disrupt |
| Tuning PiperChat before the demo melts |
| Crashing the servers due to PiperChat user volume |
| Auditing PiperChat's suspiciously youthful user base |
| Checking whether Endframe stole the algorithm again |
| Scrubbing all negative mentions from the internet |
| Getting trapped inside a self-driving car on a shipping container |
| Tripping over a cord and wiping out the servers |
| Rebuilding the entire codebase in a single night |
| Rendering Keenan Feldspar's VR without burning the runway |
| Delivering Sliceline pizzas before the optimizer loops forever |
| Asking Colin to remove one tiny feature from Gates of Galloo |
| Sabotaging PiperNet, attracting rats, and misplacing the orange thumb drive |

<details>
<summary>Copy as list</summary>

```
"Making the world a better place",
"Making the world a better place through minimal message-oriented transport layers",
"I don't want to live in a world where someone else makes the world a better place better than we do",
"Asking: hot dog or not hot dog?",
"Classifying the current image as strictly Not Hotdog",
"Building Shazam for food",
"Consulting the conjoined triangles of success",
"Moving the compromise to the exact center of the triangle",
"Rehearsing the Always Blue TechCrunch pitch",
"Playing \"Always Blue\" until everyone calms down",
"Achieving a theoretical Weissman score of 5.2",
"Figuring out the optimal tip-to-tip efficiency",
"Running the infamous auditorium optimization",
"Building the new internet middle-out",
"Building the new internet before YaoNet takes 51 percent",
"Pitching a fully decentralized version of the internet",
"Reopening the tabs-versus-spaces debate",
"Erlich Bachman, this is you as old man",
"Explaining to Jian-Yang it is not that app",
"Hacking a massive network of smart refrigerators",
"Asking Jian-Yang why the smart refrigerator is talking",
"Letting Son of Anton fix the bug by deleting everything",
"Waking Anton without overheating the garage",
"Playing \"You Suffer\" every time Bitcoin dips",
"Listening for Gilfoyle's Bitcoin alert",
"Waiting for Gilfoyle to finish the rack",
"Letting Richard spiral for one more minute",
"Debugging Richard's latest pivot panic",
"Vomiting into a dumpster right before the big pitch",
"Checking Erlich's incubator occupancy",
"Keeping the hacker hostel beneath the occupancy limit",
"Keeping Erlich off the main stage",
"Pronouncing \"Aviato\" the Erlich Bachman way",
"Explaining to investors why Aviato was a massive success",
"Finalizing Bachmanity's chaos budget",
"Launching Bachmanity before the cap table catches fire",
"Dodging Gavin Belson's latest countersuit",
"Selecting a majestic animal for Gavin Belson's signature",
"Bringing a live animal to a Hooli board meeting",
"Engraving Gavin Belson's signature on the Box III",
"Scheduling Gavin's next youthful blood transfusion",
"Getting promoted to sole Head Hooli Dreamer",
"Resting and vesting on the Hooli roof",
"Drinking a giant Slurpee on the Hooli roof",
"Counting Hooli XYZ false starts",
"Measuring Pied Piper against Hooli's clone",
"Watching Hooli Nucleus buffer at the worst possible moment",
"Shipping before Hooli ships first",
"Packing the Box for the floor expo",
"Asking Action Jack why everything must become the Box",
"Refusing to compromise your software for a hardware box",
"Convincing the board the Box matters",
"Finding where Big Head left production access",
"Hearing Russ Hanneman chase the three-comma club",
"Putting the doors back on Russ Hanneman's car",
"Counting all three commas in Tres Comas",
"Parsing Laurie Bream's term sheet twice",
"Calling Raviga while Laurie displays almost one emotion",
"Expressing absolutely zero emotion during a board meeting",
"Taking Monica's advice this time",
"Pretending Monica has definitely stopped smoking",
"Letting Dinesh savor a quiet win",
"Making fun of Dinesh's expensive new gold chain",
"Polishing Dinesh's gold chain while his Tesla charges",
"Hoping Jared does not draft another letter",
"Recalling one of Jared's dark childhood stories",
"Summoning Ed Chambers to handle Jared's dark work",
"Pouring one out for Peter Gregory",
"Counting sesame seeds on Burger King buns",
"Waiting for Peter Gregory to finish saying \"sesame seeds\"",
"Pricing sesame futures before the cicadas arrive",
"Realizing cicadas only emerge every seventeen years",
"Ordering everything on the Burger King menu",
"Asking what Pied Piper actually does",
"Checking Pied Piper's paper valuation",
"Preparing the middle-out demo for TechCrunch Disrupt",
"Winning the startup battlefield at TechCrunch Disrupt",
"Tuning PiperChat before the demo melts",
"Crashing the servers due to PiperChat user volume",
"Auditing PiperChat's suspiciously youthful user base",
"Checking whether Endframe stole the algorithm again",
"Scrubbing all negative mentions from the internet",
"Getting trapped inside a self-driving car on a shipping container",
"Tripping over a cord and wiping out the servers",
"Rebuilding the entire codebase in a single night",
"Rendering Keenan Feldspar's VR without burning the runway",
"Delivering Sliceline pizzas before the optimizer loops forever",
"Asking Colin to remove one tiny feature from Gates of Galloo",
"Sabotaging PiperNet, attracting rats, and misplacing the orange thumb drive"
```

</details>


### The Simpsons (31)

| Verb |
|------|
| Embiggening |
| Steaming hams |
| Milhousing |
| Sensing danger |
| Watching the couch gag |
| Mr. Plowing |
| Stonecutting |
| Saxamaphoning |
| Monorailing |
| Kwik-E-Marting |
| Slurping a Squishee |
| Guzzling Duff |
| Glazing Lard Lads |
| Seeking donuts |
| Flanderizing |
| Sideshow-bobbing |
| Steepling fingers |
| Releasing hounds |
| Krustifying |
| Frinking |
| Scorpio-ing |
| Poochie-fying |
| Chalkboarding |
| Farming tomacco |
| Smarching |
| Naming Bort |
| Prank-calling |
| Spider-pigging |
| Canyonero-ing |
| Retreating into the hedge |
| Learnding |

<details>
<summary>Copy as list</summary>

```
"Embiggening",
"Steaming hams",
"Milhousing",
"Sensing danger",
"Watching the couch gag",
"Mr. Plowing",
"Stonecutting",
"Saxamaphoning",
"Monorailing",
"Kwik-E-Marting",
"Slurping a Squishee",
"Guzzling Duff",
"Glazing Lard Lads",
"Seeking donuts",
"Flanderizing",
"Sideshow-bobbing",
"Steepling fingers",
"Releasing hounds",
"Krustifying",
"Frinking",
"Scorpio-ing",
"Poochie-fying",
"Chalkboarding",
"Farming tomacco",
"Smarching",
"Naming Bort",
"Prank-calling",
"Spider-pigging",
"Canyonero-ing",
"Retreating into the hedge",
"Learnding"
```

</details>


### The Simpsons Phrases (67)

Springfield, from the nuclear plant to the Kwik-E-Mart. D'oh!

| Verb |
|------|
| Pressing Y with the drinking bird |
| Calling them steamed hams despite being grilled |
| Preparing for an unforgettable luncheon |
| Explaining the aurora borealis is localized entirely within the kitchen |
| Writing lines on Bart's chalkboard |
| Embiggening a perfectly cromulent codebase |
| D'oh-ing after the latest unexpected null |
| Laughing "Ha-ha!" at the latest regression |
| Whispering "Excellent" like Mr. Burns |
| Releasing the hounds on a stubborn test suite |
| Blocking the sun to improve market demand |
| Shouting "Eat my shorts!" at the compiler |
| Celebrating that everything's coming up Milhouse |
| Chuckling "I'm in danger" while compiling |
| Muttering "Worst. Code. Ever." under my breath |
| Waiting through yet another couch gag |
| Plowing through tasks as Mr. Plow |
| Joining the Stonecutters to gain repository access |
| Keeping the metric system down |
| Playing Lisa's saxophone while the compiler complains |
| Selling monorails to Ogdenville and North Haverbrook |
| Singing the monorail song through every build step |
| Sprinkling donut crumbs across the nuclear control panel |
| Dropping the glowing green rod down my shirt collar |
| Updating the "Days Since Last Accident" sign |
| Browsing the Kwik-E-Mart for three-week-old hot dogs |
| Cracking open a cold Duff for inspiration |
| Making a Flaming Homer and calling it a Flaming Moe |
| Staring down the giant Lard Lad donut |
| Eating the forbidden donut |
| Refereeing another Itchy & Scratchy session |
| Inspecting the alien cookbook during Treehouse of Horror |
| Neighboring a little too helpfully like Flanders |
| Scheming an overly elaborate Sideshow Bob plan |
| Stepping on every rake in Cape Feare |
| Inventing Professor Frink's sarcasm detector |
| Voting for Kang instead of Kodos |
| Returning to my home planet because they need me |
| Watching Frank Grimes discover Homer's workstation |
| Selling the team on Hank Scorpio's benefits package |
| Welcoming our new insect overlords |
| Retaining the legal services of Lionel Hutz |
| Remembering me from such coding tutorials as... |
| Greeting the stack trace with "Hi, everybody!" |
| Dining at Planet Hype while production smolders |
| Choo-choo-choosing the correct dependency |
| Yelling at a cloud in frustration |
| Designing a car built for the average man |
| Buying a hammock down in the hammock district |
| Discovering the goggles do absolutely nothing |
| Searching the gift shop for a license plate named Bort |
| Falling off Springfield Gorge a second time |
| Backing slowly into the hedge |
| Remembering the dental plan, because Lisa needs braces |
| Insisting "me fail English? That's unpossible" |
| Learnding, just like Ralph |
| Walking Spider-Pig across the ceiling |
| Borrowing a feeling from Kirk Van Houten |
| Remembering that trying is the first step toward failure |
| Driving the Canyonero off-road |
| Replacing my brain's crayon |
| Answering every request with "Okily-dokily" |
| Greeting everyone with "Hi-diddly-ho, neighborino" |
| Shouting "Ay, caramba!" |
| Yelling "Cowabunga!" on the skateboard |
| Celebrating with a "Woohoo!" |
| Muttering "Glayvin!" like Professor Frink |

<details>
<summary>Copy as list</summary>

```
"Pressing Y with the drinking bird",
"Calling them steamed hams despite being grilled",
"Preparing for an unforgettable luncheon",
"Explaining the aurora borealis is localized entirely within the kitchen",
"Writing lines on Bart's chalkboard",
"Embiggening a perfectly cromulent codebase",
"D'oh-ing after the latest unexpected null",
"Laughing \"Ha-ha!\" at the latest regression",
"Whispering \"Excellent\" like Mr. Burns",
"Releasing the hounds on a stubborn test suite",
"Blocking the sun to improve market demand",
"Shouting \"Eat my shorts!\" at the compiler",
"Celebrating that everything's coming up Milhouse",
"Chuckling \"I'm in danger\" while compiling",
"Muttering \"Worst. Code. Ever.\" under my breath",
"Waiting through yet another couch gag",
"Plowing through tasks as Mr. Plow",
"Joining the Stonecutters to gain repository access",
"Keeping the metric system down",
"Playing Lisa's saxophone while the compiler complains",
"Selling monorails to Ogdenville and North Haverbrook",
"Singing the monorail song through every build step",
"Sprinkling donut crumbs across the nuclear control panel",
"Dropping the glowing green rod down my shirt collar",
"Updating the \"Days Since Last Accident\" sign",
"Browsing the Kwik-E-Mart for three-week-old hot dogs",
"Cracking open a cold Duff for inspiration",
"Making a Flaming Homer and calling it a Flaming Moe",
"Staring down the giant Lard Lad donut",
"Eating the forbidden donut",
"Refereeing another Itchy & Scratchy session",
"Inspecting the alien cookbook during Treehouse of Horror",
"Neighboring a little too helpfully like Flanders",
"Scheming an overly elaborate Sideshow Bob plan",
"Stepping on every rake in Cape Feare",
"Inventing Professor Frink's sarcasm detector",
"Voting for Kang instead of Kodos",
"Returning to my home planet because they need me",
"Watching Frank Grimes discover Homer's workstation",
"Selling the team on Hank Scorpio's benefits package",
"Welcoming our new insect overlords",
"Retaining the legal services of Lionel Hutz",
"Remembering me from such coding tutorials as...",
"Greeting the stack trace with \"Hi, everybody!\"",
"Dining at Planet Hype while production smolders",
"Choo-choo-choosing the correct dependency",
"Yelling at a cloud in frustration",
"Designing a car built for the average man",
"Buying a hammock down in the hammock district",
"Discovering the goggles do absolutely nothing",
"Searching the gift shop for a license plate named Bort",
"Falling off Springfield Gorge a second time",
"Backing slowly into the hedge",
"Remembering the dental plan, because Lisa needs braces",
"Insisting \"me fail English? That's unpossible\"",
"Learnding, just like Ralph",
"Walking Spider-Pig across the ceiling",
"Borrowing a feeling from Kirk Van Houten",
"Remembering that trying is the first step toward failure",
"Driving the Canyonero off-road",
"Replacing my brain's crayon",
"Answering every request with \"Okily-dokily\"",
"Greeting everyone with \"Hi-diddly-ho, neighborino\"",
"Shouting \"Ay, caramba!\"",
"Yelling \"Cowabunga!\" on the skateboard",
"Celebrating with a \"Woohoo!\"",
"Muttering \"Glayvin!\" like Professor Frink"
```

</details>


### Social Media (11)

| Verb |
|------|
| Doom-swiping |
| Going viral |
| Gaming the algorithm |
| Hashtagging |
| Sliding into DMs |
| Chasing clout |
| Clickbaiting |
| Spinning a thread |
| Refreshing the feed |
| Farming likes |
| Influencing |

<details>
<summary>Copy as list</summary>

```
"Doom-swiping",
"Going viral",
"Gaming the algorithm",
"Hashtagging",
"Sliding into DMs",
"Chasing clout",
"Clickbaiting",
"Spinning a thread",
"Refreshing the feed",
"Farming likes",
"Influencing"
```

</details>


### South Park (35)

| Verb |
|------|
| Collecting underpants |
| Respecting authoritah |
| Farming tegridy |
| Hunting Manbearpig |
| Bringing a towel |
| Reviving Kenny |
| Eating Cheesy Poofs |
| Zipping the parka |
| Muffling speech |
| Visiting Casa Bonita |
| Entering Imaginationland |
| Membering |
| Unmasking Mysterion |
| Unleashing Professor Chaos |
| Patrolling with the Coon |
| Calming Tweek |
| Cheering on Timmy |
| Setting up Jimmy's punchline |
| Consulting Chef |
| Asking Mr. Mackey |
| Campaigning with Mr. Garrison |
| Outsmarting Cartman |
| Debating Wendy |
| Checking privilege |
| Fighting the streaming wars |
| Seeking the Stick of Truth |
| Watching Terrance and Phillip |
| Blaming Canada |
| Ordering from City Wok |
| Grounding Butters |
| Posing as AWESOM-O |
| Grinding boars |
| Singing as Lorde |
| Catching Chinpokomon |
| Doing what I want |

<details>
<summary>Copy as list</summary>

```
"Collecting underpants",
"Respecting authoritah",
"Farming tegridy",
"Hunting Manbearpig",
"Bringing a towel",
"Reviving Kenny",
"Eating Cheesy Poofs",
"Zipping the parka",
"Muffling speech",
"Visiting Casa Bonita",
"Entering Imaginationland",
"Membering",
"Unmasking Mysterion",
"Unleashing Professor Chaos",
"Patrolling with the Coon",
"Calming Tweek",
"Cheering on Timmy",
"Setting up Jimmy's punchline",
"Consulting Chef",
"Asking Mr. Mackey",
"Campaigning with Mr. Garrison",
"Outsmarting Cartman",
"Debating Wendy",
"Checking privilege",
"Fighting the streaming wars",
"Seeking the Stick of Truth",
"Watching Terrance and Phillip",
"Blaming Canada",
"Ordering from City Wok",
"Grounding Butters",
"Posing as AWESOM-O",
"Grinding boars",
"Singing as Lorde",
"Catching Chinpokomon",
"Doing what I want"
```

</details>


### South Park Phrases (40)

Quiet little mountain town — underpants gnomes, Tegridy, and authoritah.

| Verb |
|------|
| Working out phase two of the underpants plan |
| Taking this very super cereal |
| Going home, screw you guys |
| Demanding that you respect my authoritah |
| Harvesting a fresh batch from Tegridy Farms |
| Remembering to always bring a towel to the terminal |
| Reminding you that syntax errors are bad, m'kay |
| Gasping because they killed Kenny again |
| Realizing that you know, I learned something today |
| Arguing with the compiler because I thought this was America |
| Trying to make love, not Warcraft |
| Getting Butters grounded again |
| Disguising myself as AWESOM-O to learn your movie ideas |
| Pinning every bug on Canada |
| Membering when programming used to be easier |
| Yelling about how the robots took our jobs |
| Letting ChatGPT write the texts, like Stan |
| Searching the neighborhood for the legendary Stick of Truth |
| Heading to Casa Bonita for cliff divers and sopapillas |
| Guarding South Park as Mysterion while the Coon takes the credit |
| Plotting world domination as Professor Chaos |
| Realizing the Simpsons already did it |
| Checking your microaggressions just like PC Principal |
| Ordering some City Beef from City Wok |
| Singing secretly in the studio because I am actually Lorde |
| Muffling my brilliant ideas inside an orange parka |
| Shouting "It's coming right for us!" |
| Buying every Chinpokomon toy to overthrow the government |
| Defending the barrier in Imaginationland |
| Spreading holiday cheer with Mr. Hankey |
| Correcting Token to Tolkien after the whole town missed the memo |
| Supporting Tweek and Craig through another town-wide overreaction |
| Reconnecting Cartman and Heidi against everyone's better judgment |
| Surviving the Pandemic Special |
| Shutting your mouth before Shelly hears another word |
| Waiting for Timmy's legendary "Timmy!" |
| Asking Chef for some advice |
| Asking "Why would you say something so controversial, yet so brave?" |
| Deciding "Whatever, I do what I want" |
| Sulking with the goth kids |

<details>
<summary>Copy as list</summary>

```
"Working out phase two of the underpants plan",
"Taking this very super cereal",
"Going home, screw you guys",
"Demanding that you respect my authoritah",
"Harvesting a fresh batch from Tegridy Farms",
"Remembering to always bring a towel to the terminal",
"Reminding you that syntax errors are bad, m'kay",
"Gasping because they killed Kenny again",
"Realizing that you know, I learned something today",
"Arguing with the compiler because I thought this was America",
"Trying to make love, not Warcraft",
"Getting Butters grounded again",
"Disguising myself as AWESOM-O to learn your movie ideas",
"Pinning every bug on Canada",
"Membering when programming used to be easier",
"Yelling about how the robots took our jobs",
"Letting ChatGPT write the texts, like Stan",
"Searching the neighborhood for the legendary Stick of Truth",
"Heading to Casa Bonita for cliff divers and sopapillas",
"Guarding South Park as Mysterion while the Coon takes the credit",
"Plotting world domination as Professor Chaos",
"Realizing the Simpsons already did it",
"Checking your microaggressions just like PC Principal",
"Ordering some City Beef from City Wok",
"Singing secretly in the studio because I am actually Lorde",
"Muffling my brilliant ideas inside an orange parka",
"Shouting \"It's coming right for us!\"",
"Buying every Chinpokomon toy to overthrow the government",
"Defending the barrier in Imaginationland",
"Spreading holiday cheer with Mr. Hankey",
"Correcting Token to Tolkien after the whole town missed the memo",
"Supporting Tweek and Craig through another town-wide overreaction",
"Reconnecting Cartman and Heidi against everyone's better judgment",
"Surviving the Pandemic Special",
"Shutting your mouth before Shelly hears another word",
"Waiting for Timmy's legendary \"Timmy!\"",
"Asking Chef for some advice",
"Asking \"Why would you say something so controversial, yet so brave?\"",
"Deciding \"Whatever, I do what I want\"",
"Sulking with the goth kids"
```

</details>


### Space / NASA (47)

| Verb |
|------|
| Aerobraking |
| Tuning attitude |
| Berthing |
| Chilling down |
| Circularizing |
| Coasting |
| Chasing comets |
| Hopping craters |
| Deorbiting |
| Depressurizing |
| Docking |
| Downlinking |
| Egressing |
| Gimbaling |
| Grappling |
| Gravity-assisting |
| Igniting |
| Ingressing |
| Jettisoning |
| Midcourse-correcting |
| Nulling rates |
| Parachuting |
| Plane-changing |
| Pressurizing |
| Reboosting |
| Refueling |
| Rendezvousing |
| Retroburning |
| Retrorocketing |
| Rocketing |
| Roving |
| Slingshotting |
| Splashing down |
| Staging |
| Tracking stars |
| Starhopping |
| Station-keeping |
| Sunskimming |
| Throttling |
| Thrusting |
| Touching down |
| Ullaging |
| Undocking |
| Uplinking |
| Vectoring |
| Venting |
| Yawing |

<details>
<summary>Copy as list</summary>

```
"Aerobraking",
"Tuning attitude",
"Berthing",
"Chilling down",
"Circularizing",
"Coasting",
"Chasing comets",
"Hopping craters",
"Deorbiting",
"Depressurizing",
"Docking",
"Downlinking",
"Egressing",
"Gimbaling",
"Grappling",
"Gravity-assisting",
"Igniting",
"Ingressing",
"Jettisoning",
"Midcourse-correcting",
"Nulling rates",
"Parachuting",
"Plane-changing",
"Pressurizing",
"Reboosting",
"Refueling",
"Rendezvousing",
"Retroburning",
"Retrorocketing",
"Rocketing",
"Roving",
"Slingshotting",
"Splashing down",
"Staging",
"Tracking stars",
"Starhopping",
"Station-keeping",
"Sunskimming",
"Throttling",
"Thrusting",
"Touching down",
"Ullaging",
"Undocking",
"Uplinking",
"Vectoring",
"Venting",
"Yawing"
```

</details>


### Space / NASA Phrases (79)

Pure NASA — launch sequences, orbital mechanics, and mission-control radio chatter.

| Verb |
|------|
| Achieving orbital velocity |
| Acquiring signal from Goldstone |
| Admiring the pale blue dot |
| Aligning the high-gain antenna |
| Aligning the solar arrays |
| Aligning the star tracker |
| Arming the launch escape system |
| Asking Houston for a minute |
| Borrowing speed from Jupiter |
| Cabin pressure stable |
| Calculating the delta-v budget |
| Chasing the sunrise around Earth |
| Checking vitals on the EVA suit |
| Comm check, how do you read? |
| Contact light |
| Crossing the terminator |
| Drogues are out |
| Entering the gravity well |
| Entering the Van Allen belts |
| Equalizing pressure |
| Establishing S-band lock |
| Extending the landing legs |
| Failure is not an option |
| Firing the orbital maneuvering system |
| Firing the retro rockets |
| Go flight |
| Go for trans-lunar injection |
| Grappling with the Canadarm |
| Guidance is internal |
| Hard dock latched |
| Heat shield at peak heating |
| Houston, we have a solution |
| Initiating roll program |
| Keeping the pointy end up |
| Lighting the candle |
| Looking for a safe landing zone |
| LOS in two minutes |
| Losing signal behind the Moon |
| Main chutes inflated |
| Main engine start |
| MECO confirmed |
| Opening the payload bay doors |
| Opening the pod bay doors |
| Passing the Kármán line |
| Phoning home across the void |
| Plotting a Hohmann transfer |
| Polling the flight controllers |
| Purging the liquid oxygen lines |
| Raising the apoapsis |
| Reacquiring signal |
| Recycling the countdown |
| Rendezvous radar locked |
| Repacking the parachutes |
| Riding out the plasma blackout |
| Riding the free-return trajectory |
| Rolling out to the pad |
| Safety tether secured |
| Samples are bagged |
| Scrubbing the carbon dioxide |
| Scrubbing the launch |
| Searching for intelligent telemetry |
| Securing the airlock hatch |
| Skimming the upper atmosphere |
| Slingshotting around the Moon |
| Soft capture complete |
| Spinning up the gyros |
| Spinning up the reaction wheels |
| Stand by for stage separation |
| Stirring the cryo tanks |
| T-minus 10 and counting |
| The range is green |
| Throttling up to 104% |
| Trajectory is looking nominal |
| Unpacking the freeze-dried ice cream |
| Voyager still calling home |
| Waiting for the transfer window |
| Waking the Deep Space Network |
| You are go for egress |
| You are go for powered descent |

<details>
<summary>Copy as list</summary>

```
"Achieving orbital velocity",
"Acquiring signal from Goldstone",
"Admiring the pale blue dot",
"Aligning the high-gain antenna",
"Aligning the solar arrays",
"Aligning the star tracker",
"Arming the launch escape system",
"Asking Houston for a minute",
"Borrowing speed from Jupiter",
"Cabin pressure stable",
"Calculating the delta-v budget",
"Chasing the sunrise around Earth",
"Checking vitals on the EVA suit",
"Comm check, how do you read?",
"Contact light",
"Crossing the terminator",
"Drogues are out",
"Entering the gravity well",
"Entering the Van Allen belts",
"Equalizing pressure",
"Establishing S-band lock",
"Extending the landing legs",
"Failure is not an option",
"Firing the orbital maneuvering system",
"Firing the retro rockets",
"Go flight",
"Go for trans-lunar injection",
"Grappling with the Canadarm",
"Guidance is internal",
"Hard dock latched",
"Heat shield at peak heating",
"Houston, we have a solution",
"Initiating roll program",
"Keeping the pointy end up",
"Lighting the candle",
"Looking for a safe landing zone",
"LOS in two minutes",
"Losing signal behind the Moon",
"Main chutes inflated",
"Main engine start",
"MECO confirmed",
"Opening the payload bay doors",
"Opening the pod bay doors",
"Passing the Kármán line",
"Phoning home across the void",
"Plotting a Hohmann transfer",
"Polling the flight controllers",
"Purging the liquid oxygen lines",
"Raising the apoapsis",
"Reacquiring signal",
"Recycling the countdown",
"Rendezvous radar locked",
"Repacking the parachutes",
"Riding out the plasma blackout",
"Riding the free-return trajectory",
"Rolling out to the pad",
"Safety tether secured",
"Samples are bagged",
"Scrubbing the carbon dioxide",
"Scrubbing the launch",
"Searching for intelligent telemetry",
"Securing the airlock hatch",
"Skimming the upper atmosphere",
"Slingshotting around the Moon",
"Soft capture complete",
"Spinning up the gyros",
"Spinning up the reaction wheels",
"Stand by for stage separation",
"Stirring the cryo tanks",
"T-minus 10 and counting",
"The range is green",
"Throttling up to 104%",
"Trajectory is looking nominal",
"Unpacking the freeze-dried ice cream",
"Voyager still calling home",
"Waiting for the transfer window",
"Waking the Deep Space Network",
"You are go for egress",
"You are go for powered descent"
```

</details>


### Sports (16)

| Verb |
|------|
| Skateboarding |
| Snowboarding |
| Surfing |
| Bouldering |
| Parkouring |
| Skydiving |
| Bungee jumping |
| Freeclimbing |
| Polevaulting |
| Kayaking |
| Juggling |
| Slacklining |
| Rock-climbing |
| Shadowboxing |
| Striking a yoga pose |
| Trampolining |

<details>
<summary>Copy as list</summary>

```
"Skateboarding",
"Snowboarding",
"Surfing",
"Bouldering",
"Parkouring",
"Skydiving",
"Bungee jumping",
"Freeclimbing",
"Polevaulting",
"Kayaking",
"Juggling",
"Slacklining",
"Rock-climbing",
"Shadowboxing",
"Striking a yoga pose",
"Trampolining"
```

</details>


### Star Trek (14)

| Verb |
|------|
| Engaging |
| Beaming up |
| Boldly going |
| Mind-melding |
| Running a holodeck simulation |
| Scanning with the tricorder |
| Redshirting |
| Assimilating |
| Breeding tribbles |
| Applying the Vulcan nerve pinch |
| Sounding red alert |
| Cheating the Kobayashi Maru |
| Following the Prime Directive |
| Replicating |

<details>
<summary>Copy as list</summary>

```
"Engaging",
"Beaming up",
"Boldly going",
"Mind-melding",
"Running a holodeck simulation",
"Scanning with the tricorder",
"Redshirting",
"Assimilating",
"Breeding tribbles",
"Applying the Vulcan nerve pinch",
"Sounding red alert",
"Cheating the Kobayashi Maru",
"Following the Prime Directive",
"Replicating"
```

</details>


### Star Wars (12)

| Verb |
|------|
| Force-pushing |
| Doing a Jedi mind trick |
| Podracing |
| Roaring like a Wookiee |
| Making the Kessel Run |
| Jamming in the cantina |
| Hunting bounties |
| Dodging the Sarlacc |
| Dancing with Ewoks |
| Dueling with lightsabers |
| Running the trench |
| Flipping like Yoda |

<details>
<summary>Copy as list</summary>

```
"Force-pushing",
"Doing a Jedi mind trick",
"Podracing",
"Roaring like a Wookiee",
"Making the Kessel Run",
"Jamming in the cantina",
"Hunting bounties",
"Dodging the Sarlacc",
"Dancing with Ewoks",
"Dueling with lightsabers",
"Running the trench",
"Flipping like Yoda"
```

</details>


### Stranger Things (11)

| Verb |
|------|
| Exploring the Upside Down |
| Mind-flaying |
| Eating Eggos |
| Dodging the Demogorgon |
| Fleeing Vecna |
| Scooping cones |
| Raiding Starcourt Mall |
| Rolling dice with the Hellfire Club |
| Talking through Christmas lights |
| Opening the Gate |
| Running a D&D campaign |

<details>
<summary>Copy as list</summary>

```
"Exploring the Upside Down",
"Mind-flaying",
"Eating Eggos",
"Dodging the Demogorgon",
"Fleeing Vecna",
"Scooping cones",
"Raiding Starcourt Mall",
"Rolling dice with the Hellfire Club",
"Talking through Christmas lights",
"Opening the Gate",
"Running a D&D campaign"
```

</details>


### Streaming / Creator (11)

| Verb |
|------|
| Rage-quitting |
| Calling GG |
| Moderating chat |
| Gifting subs |
| Spamming emotes |
| Tweaking the overlay |
| Editing clips |
| Checking the mic |
| Riding the hype train |
| Hosting a raid |
| Starting the stream |

<details>
<summary>Copy as list</summary>

```
"Rage-quitting",
"Calling GG",
"Moderating chat",
"Gifting subs",
"Spamming emotes",
"Tweaking the overlay",
"Editing clips",
"Checking the mic",
"Riding the hype train",
"Hosting a raid",
"Starting the stream"
```

</details>


### Studio Ghibli (10)

| Verb |
|------|
| Waiting at the bus stop with Totoro |
| Spiriting away |
| Riding the Catbus |
| Moving the castle |
| Stoking Calcifer |
| Delivering with Kiki |
| Scattering soot sprites |
| Splashing like Ponyo |
| Gliding like Nausicaä |
| Floating to Laputa |

<details>
<summary>Copy as list</summary>

```
"Waiting at the bus stop with Totoro",
"Spiriting away",
"Riding the Catbus",
"Moving the castle",
"Stoking Calcifer",
"Delivering with Kiki",
"Scattering soot sprites",
"Splashing like Ponyo",
"Gliding like Nausicaä",
"Floating to Laputa"
```

</details>


### Synesthesia / Colors (11)

| Verb |
|------|
| Glowing ultraviolet |
| Shimmering iridescently |
| Refracting through a prism |
| Shifting hues |
| Blooming chromatically |
| Singing the spectrum |
| Splashing color |
| Boosting saturation |
| Blending rainbows |
| Mapping luminance |
| Sensing auras |

<details>
<summary>Copy as list</summary>

```
"Glowing ultraviolet",
"Shimmering iridescently",
"Refracting through a prism",
"Shifting hues",
"Blooming chromatically",
"Singing the spectrum",
"Splashing color",
"Boosting saturation",
"Blending rainbows",
"Mapping luminance",
"Sensing auras"
```

</details>


### Tech / Programming (14)

| Verb |
|------|
| Dockerizing |
| Kubernetizing |
| Terraforming |
| Refactoring |
| Parsing |
| Recursing |
| Virtualizing |
| Microservicing |
| Debugging |
| Deploying |
| Compiling |
| Linting |
| Hotfixing |
| Profiling |

<details>
<summary>Copy as list</summary>

```
"Dockerizing",
"Kubernetizing",
"Terraforming",
"Refactoring",
"Parsing",
"Recursing",
"Virtualizing",
"Microservicing",
"Debugging",
"Deploying",
"Compiling",
"Linting",
"Hotfixing",
"Profiling"
```

</details>


### Theater / Stage Manager (58)

| Verb |
|------|
| Balancing |
| Barn-dooring |
| Blacking out |
| Blocking |
| Calling places |
| Clearing wings |
| Counterweighting |
| Crossfading |
| Cueing |
| Dimming |
| Dressing |
| Dry-teching |
| Equalizing |
| Fading |
| Flying |
| Focusing |
| Followspotting |
| Gaffing |
| Gelling |
| Ghost-lighting |
| Goboing |
| Hanging |
| Hauling |
| Holding |
| Leveling |
| Locking off |
| Marking |
| Miking |
| Muting |
| Paging |
| Painting |
| Paper-teching |
| Placing |
| Platforming |
| Plotting |
| Presetting |
| Propping |
| Quick-changing |
| Raking |
| Resetting |
| Rigging |
| Ringing out |
| Sandbagging |
| Sanding |
| Sightlining |
| Spiking |
| Standing by |
| Steaming |
| Stitching |
| Striking |
| Sweeping |
| Taping |
| Teching |
| Understudying |
| Upstaging |
| Wardrobing |
| Warming |
| Winging |

<details>
<summary>Copy as list</summary>

```
"Balancing",
"Barn-dooring",
"Blacking out",
"Blocking",
"Calling places",
"Clearing wings",
"Counterweighting",
"Crossfading",
"Cueing",
"Dimming",
"Dressing",
"Dry-teching",
"Equalizing",
"Fading",
"Flying",
"Focusing",
"Followspotting",
"Gaffing",
"Gelling",
"Ghost-lighting",
"Goboing",
"Hanging",
"Hauling",
"Holding",
"Leveling",
"Locking off",
"Marking",
"Miking",
"Muting",
"Paging",
"Painting",
"Paper-teching",
"Placing",
"Platforming",
"Plotting",
"Presetting",
"Propping",
"Quick-changing",
"Raking",
"Resetting",
"Rigging",
"Ringing out",
"Sandbagging",
"Sanding",
"Sightlining",
"Spiking",
"Standing by",
"Steaming",
"Stitching",
"Striking",
"Sweeping",
"Taping",
"Teching",
"Understudying",
"Upstaging",
"Wardrobing",
"Warming",
"Winging"
```

</details>


### Theater / Stage Manager Phrases (79)

Standing by — backstage crew chatter for when Claude is quietly making the production look effortless.

| Verb |
|------|
| Asking, again, if anyone moved the wireless pack |
| Babysitting the counterweights like they're temperamental pets |
| Balancing mics so the whisper is louder than the orchestra |
| Calling a hold because the set is doing a slow interpretive lean |
| Calling a hold to fix a wardrobe malfunction |
| Calling lights, sound, and auto to go |
| Calling places for Act One |
| Calling the five-minute call |
| Checking mic levels on the foldback |
| Checking the fly rail: locked, locked, locked |
| Checking the prompt book for that one "tiny" change |
| Doing a last-second quick change with impossible math |
| Fixing the flat that chose violence during the scene change |
| Flying in the moon drop and praying it clears the legs |
| Focusing the side booms |
| Focusing the specials so they miss everyone equally |
| Frantically executing a 15-second quick change |
| Handing off a prop sword in the dark |
| Hanging a sandbag on a rogue line set |
| Hanging the new gel frame |
| Hiding modern water bottles behind period props |
| Holding for the blackout |
| Holding for the house lights |
| Holding the fog machine cue |
| Hunting the missing shoe that only vanishes in Act Two |
| Leaving the ghost light center stage |
| Locking off the counterweight system |
| Marking the sofa spike |
| Marking the understudy script in case tonight gets interesting |
| Mixing paint to match midnight sadness, but warmer |
| Muting the lead's lavalier backstage |
| Nudging the followspot a little left, no, your other left |
| Paging props for the important letter |
| Patching the followspot circuit |
| Patching the lighting board for a blackout |
| Placing the ghost light so the theater behaves tonight |
| Planning strike in your head while smiling at curtain time |
| Plotting the next cue stack |
| Prepping the quick-change station |
| Presetting the sword, the teacup, and the emotionally significant scarf |
| Pretending this dress rehearsal isn't a disaster |
| Pushing this show to production |
| Quick-changing the lead's coat |
| Re-taping the spike marks that were absolutely ignored |
| Reminding everyone to break a leg |
| Reminding the cast not to touch the main drape |
| Resetting props exactly until someone improves them |
| Resetting the fly lines |
| Resetting the prop table |
| Ringing out the monitors before the feedback finds us |
| Running a quiet cue-to-cue at maximum panic |
| Running levels on the foldback |
| Running the final dress notes |
| Setting spike marks that will absolutely be ignored |
| Standing by for the curtain |
| Standing by on cue 47 |
| Steaming a costume that's been in a bin since tech |
| Striking the Act Two set |
| Striking the set like we were never here |
| Surviving another brutal ten-out-of-twelve |
| Swapping batteries like it's a speedrun category |
| Swapping out burnt gels in the followspot |
| Swearing the set was built to scale |
| Sweeping the deck before the house opens |
| Taking the blackout personally and fading anyway |
| Taping down loose cables in the dark |
| Telling the actors to find their light |
| Telling the understudy they are going on |
| Trying not to say the name of the Scottish play |
| Typing up notes after a messy preview |
| Updating the cue stack because "it's just one more light" |
| Waiting for clearance from front of house |
| Waiting for the half-hour call |
| Warming the dimmer racks |
| Warning the fly rail for a heavy drop |
| Whispering "break a leg" while triple-checking the trap door |
| Whispering lines from the prompt corner |
| Wondering if the booth headset is actually working |
| Wondering who moved the spike tape |

<details>
<summary>Copy as list</summary>

```
"Asking, again, if anyone moved the wireless pack",
"Babysitting the counterweights like they're temperamental pets",
"Balancing mics so the whisper is louder than the orchestra",
"Calling a hold because the set is doing a slow interpretive lean",
"Calling a hold to fix a wardrobe malfunction",
"Calling lights, sound, and auto to go",
"Calling places for Act One",
"Calling the five-minute call",
"Checking mic levels on the foldback",
"Checking the fly rail: locked, locked, locked",
"Checking the prompt book for that one \"tiny\" change",
"Doing a last-second quick change with impossible math",
"Fixing the flat that chose violence during the scene change",
"Flying in the moon drop and praying it clears the legs",
"Focusing the side booms",
"Focusing the specials so they miss everyone equally",
"Frantically executing a 15-second quick change",
"Handing off a prop sword in the dark",
"Hanging a sandbag on a rogue line set",
"Hanging the new gel frame",
"Hiding modern water bottles behind period props",
"Holding for the blackout",
"Holding for the house lights",
"Holding the fog machine cue",
"Hunting the missing shoe that only vanishes in Act Two",
"Leaving the ghost light center stage",
"Locking off the counterweight system",
"Marking the sofa spike",
"Marking the understudy script in case tonight gets interesting",
"Mixing paint to match midnight sadness, but warmer",
"Muting the lead's lavalier backstage",
"Nudging the followspot a little left, no, your other left",
"Paging props for the important letter",
"Patching the followspot circuit",
"Patching the lighting board for a blackout",
"Placing the ghost light so the theater behaves tonight",
"Planning strike in your head while smiling at curtain time",
"Plotting the next cue stack",
"Prepping the quick-change station",
"Presetting the sword, the teacup, and the emotionally significant scarf",
"Pretending this dress rehearsal isn't a disaster",
"Pushing this show to production",
"Quick-changing the lead's coat",
"Re-taping the spike marks that were absolutely ignored",
"Reminding everyone to break a leg",
"Reminding the cast not to touch the main drape",
"Resetting props exactly until someone improves them",
"Resetting the fly lines",
"Resetting the prop table",
"Ringing out the monitors before the feedback finds us",
"Running a quiet cue-to-cue at maximum panic",
"Running levels on the foldback",
"Running the final dress notes",
"Setting spike marks that will absolutely be ignored",
"Standing by for the curtain",
"Standing by on cue 47",
"Steaming a costume that's been in a bin since tech",
"Striking the Act Two set",
"Striking the set like we were never here",
"Surviving another brutal ten-out-of-twelve",
"Swapping batteries like it's a speedrun category",
"Swapping out burnt gels in the followspot",
"Swearing the set was built to scale",
"Sweeping the deck before the house opens",
"Taking the blackout personally and fading anyway",
"Taping down loose cables in the dark",
"Telling the actors to find their light",
"Telling the understudy they are going on",
"Trying not to say the name of the Scottish play",
"Typing up notes after a messy preview",
"Updating the cue stack because \"it's just one more light\"",
"Waiting for clearance from front of house",
"Waiting for the half-hour call",
"Warming the dimmer racks",
"Warning the fly rail for a heavy drop",
"Whispering \"break a leg\" while triple-checking the trap door",
"Whispering lines from the prompt corner",
"Wondering if the booth headset is actually working",
"Wondering who moved the spike tape"
```

</details>


### Theme Park Operations (48)

| Verb |
|------|
| Backstaging |
| Checking the block |
| Rotating breaks |
| Stocking churros |
| Confiscating |
| Adjusting costumes |
| Herding the crowd |
| Hitting the E-stop |
| Escorting |
| Evacuating |
| Pushing the float |
| Latching the gate |
| Doing guest recovery |
| Measuring heights |
| Tugging lap bars |
| Wrangling mascots |
| Towing the monorail |
| On-staging |
| Hanging the seasonal overlay |
| Marshaling the parade |
| Placating |
| Manning the platform |
| Power-washing |
| Pulsing |
| Loading pyro |
| Radioing |
| Re-railing |
| Re-strapping |
| Re-theming |
| Rebooting |
| Checking restraints |
| Dropping the rope |
| Tugging seatbelts |
| Merging the single-rider line |
| Spieling |
| Coning off a spill |
| Stacking |
| Checking hand stamps |
| Shifting stanchions |
| Stowing strollers |
| Switchbacking |
| Walking the track |
| Directing trams |
| Patrolling the utilidors |
| Thawing turkey legs |
| Unjamming the turnstile |
| Unstacking |
| Wristbanding |

<details>
<summary>Copy as list</summary>

```
"Backstaging",
"Checking the block",
"Rotating breaks",
"Stocking churros",
"Confiscating",
"Adjusting costumes",
"Herding the crowd",
"Hitting the E-stop",
"Escorting",
"Evacuating",
"Pushing the float",
"Latching the gate",
"Doing guest recovery",
"Measuring heights",
"Tugging lap bars",
"Wrangling mascots",
"Towing the monorail",
"On-staging",
"Hanging the seasonal overlay",
"Marshaling the parade",
"Placating",
"Manning the platform",
"Power-washing",
"Pulsing",
"Loading pyro",
"Radioing",
"Re-railing",
"Re-strapping",
"Re-theming",
"Rebooting",
"Checking restraints",
"Dropping the rope",
"Tugging seatbelts",
"Merging the single-rider line",
"Spieling",
"Coning off a spill",
"Stacking",
"Checking hand stamps",
"Shifting stanchions",
"Stowing strollers",
"Switchbacking",
"Walking the track",
"Directing trams",
"Patrolling the utilidors",
"Thawing turkey legs",
"Unjamming the turnstile",
"Unstacking",
"Wristbanding"
```

</details>


### Theme Park Operations Phrases (83)

Have a magical day — backstage park-ops deadpan for when Claude is keeping the ride cycling.

| Verb |
|------|
| Acknowledging the alarm that everyone else pretends not to hear |
| Adjusting performer harnesses in the heat |
| Announcing "remain seated" to a crowd already standing |
| Arguing with a teenager about blatantly line-jumping |
| Calibrating the restraint sensors again |
| Calling in a stroller jam at the merge point |
| Changing the hydraulic fluid in the mechanical dinosaur |
| Checking a sensor that swears it's fine |
| Cleaning up a Code V near the log flume |
| Closing the queue and watching someone duck under the chain anyway |
| Confiscating loose articles at the station gates |
| Coordinating an evacuation in the calmest voice you own |
| Coordinating the rope drop team positions |
| Counting heads before the next cycle |
| Cramming extra guests onto the parking lot tram |
| Delivering the safety spiel with the exact same smile |
| Directing guests to alternate entrances like it's a secret mission |
| Directing trams while pretending you can see through sunglasses |
| Dragging the parade float back to the warehouse |
| Escorting a lost parent to the designated security tent |
| Evacuating guests down the catwalk stairs |
| Explaining that the outdoor coaster closes for lightning |
| Explaining the difference between "down temporarily" and "gone forever" |
| Explaining the height requirement for the fifth time today |
| Feeding the single-rider line like a careful science experiment |
| Filling out the incident log with heroic handwriting |
| Fixing the audio desynchronization on the haunted house ghost |
| Hand-stamping like it's a high-speed printing press |
| Handing out return-time passes with a neutral face |
| Hanging plastic pumpkins overnight for the seasonal overlay |
| Hauling trash bags through the concrete basement tunnels |
| Hiding out of sight backstage until the parade music starts |
| Issuing a "code V" call with professional serenity |
| Locating the missing stroller by the exit |
| Locking the access gate behind the last tram |
| Logging another complaint about wait times |
| Measuring height against the sign, not the vibes |
| Memorizing the ride safety spiel in three languages |
| Merging the express lane with the regular standby line |
| Monitoring the crowd density on the midway |
| Moving stanchions three inches to fix everything |
| Opening another switchback for the massive overflow crowd |
| Patrolling the service tunnel after close |
| Performing a show-stop restart with the confidence of a wizard |
| Placing cones around a mystery spill you didn't witness |
| Plugging the sweaty mascot head into the charging wall |
| Pointing at the exit with exactly two fingers |
| Power-washing the midway after the fireworks crowd finally leaves |
| Pretending not to see guests through the underground tunnel vents |
| Pulsing the line so the switchbacks stop boiling over |
| Pushing strollers into a mathematically perfect grid |
| Radio-checking every five seconds for no reason |
| Rebooting an animatronic that chose today to take a nap |
| Reminding everyone to please pull down on their safety restraints |
| Restocking napkins next to the churro cart at battle tempo |
| Reuniting a lost kid with a parent who blinked once |
| Running parade crosswalks like a tiny air-traffic controller |
| Searching the lost-and-found for a generic pair of sunglasses |
| Signaling the monorail for platform clearance |
| Smiling through the pain of a twelve-hour holiday shift |
| Sorting lost-and-found items that have seen things |
| Splitting parties into odd numbers for maximum efficiency |
| Spraying disinfectant on a thousand pairs of 3D glasses |
| Staging the fireworks crew on the roof |
| Standing behind a rope waiting for 9 AM to happen |
| Stocking the churro cart under the blistering sun |
| Telling a grown adult to keep their hands inside the vehicle |
| Testing the emergency stop from backstage |
| Thawing frozen turkey legs in the backstage cafeteria |
| Timing the fireworks perimeter close like a carefully rehearsed dance |
| Troubleshooting the dispatch panel lights |
| Tug-testing lap bars like your life depends on it |
| Unloading the breakdown train manually |
| Verifying the gate latch again because you know how today goes |
| Walking the coaster track to retrieve a dropped smartphone |
| Walking the track with a flashlight and pure optimism |
| Watching the control panel like it owes you money |
| Watching the virtual queue clock like a stock trader |
| Wiping handrails that immediately become handrails again |
| Wiping sticky cotton candy residue off the lap bars |
| Wrangling a costumed performer through a door that's two inches too small |
| Wrestling the stuck restraint on row three |
| Zipping the mascot actor into a wearable ice vest |

<details>
<summary>Copy as list</summary>

```
"Acknowledging the alarm that everyone else pretends not to hear",
"Adjusting performer harnesses in the heat",
"Announcing \"remain seated\" to a crowd already standing",
"Arguing with a teenager about blatantly line-jumping",
"Calibrating the restraint sensors again",
"Calling in a stroller jam at the merge point",
"Changing the hydraulic fluid in the mechanical dinosaur",
"Checking a sensor that swears it's fine",
"Cleaning up a Code V near the log flume",
"Closing the queue and watching someone duck under the chain anyway",
"Confiscating loose articles at the station gates",
"Coordinating an evacuation in the calmest voice you own",
"Coordinating the rope drop team positions",
"Counting heads before the next cycle",
"Cramming extra guests onto the parking lot tram",
"Delivering the safety spiel with the exact same smile",
"Directing guests to alternate entrances like it's a secret mission",
"Directing trams while pretending you can see through sunglasses",
"Dragging the parade float back to the warehouse",
"Escorting a lost parent to the designated security tent",
"Evacuating guests down the catwalk stairs",
"Explaining that the outdoor coaster closes for lightning",
"Explaining the difference between \"down temporarily\" and \"gone forever\"",
"Explaining the height requirement for the fifth time today",
"Feeding the single-rider line like a careful science experiment",
"Filling out the incident log with heroic handwriting",
"Fixing the audio desynchronization on the haunted house ghost",
"Hand-stamping like it's a high-speed printing press",
"Handing out return-time passes with a neutral face",
"Hanging plastic pumpkins overnight for the seasonal overlay",
"Hauling trash bags through the concrete basement tunnels",
"Hiding out of sight backstage until the parade music starts",
"Issuing a \"code V\" call with professional serenity",
"Locating the missing stroller by the exit",
"Locking the access gate behind the last tram",
"Logging another complaint about wait times",
"Measuring height against the sign, not the vibes",
"Memorizing the ride safety spiel in three languages",
"Merging the express lane with the regular standby line",
"Monitoring the crowd density on the midway",
"Moving stanchions three inches to fix everything",
"Opening another switchback for the massive overflow crowd",
"Patrolling the service tunnel after close",
"Performing a show-stop restart with the confidence of a wizard",
"Placing cones around a mystery spill you didn't witness",
"Plugging the sweaty mascot head into the charging wall",
"Pointing at the exit with exactly two fingers",
"Power-washing the midway after the fireworks crowd finally leaves",
"Pretending not to see guests through the underground tunnel vents",
"Pulsing the line so the switchbacks stop boiling over",
"Pushing strollers into a mathematically perfect grid",
"Radio-checking every five seconds for no reason",
"Rebooting an animatronic that chose today to take a nap",
"Reminding everyone to please pull down on their safety restraints",
"Restocking napkins next to the churro cart at battle tempo",
"Reuniting a lost kid with a parent who blinked once",
"Running parade crosswalks like a tiny air-traffic controller",
"Searching the lost-and-found for a generic pair of sunglasses",
"Signaling the monorail for platform clearance",
"Smiling through the pain of a twelve-hour holiday shift",
"Sorting lost-and-found items that have seen things",
"Splitting parties into odd numbers for maximum efficiency",
"Spraying disinfectant on a thousand pairs of 3D glasses",
"Staging the fireworks crew on the roof",
"Standing behind a rope waiting for 9 AM to happen",
"Stocking the churro cart under the blistering sun",
"Telling a grown adult to keep their hands inside the vehicle",
"Testing the emergency stop from backstage",
"Thawing frozen turkey legs in the backstage cafeteria",
"Timing the fireworks perimeter close like a carefully rehearsed dance",
"Troubleshooting the dispatch panel lights",
"Tug-testing lap bars like your life depends on it",
"Unloading the breakdown train manually",
"Verifying the gate latch again because you know how today goes",
"Walking the coaster track to retrieve a dropped smartphone",
"Walking the track with a flashlight and pure optimism",
"Watching the control panel like it owes you money",
"Watching the virtual queue clock like a stock trader",
"Wiping handrails that immediately become handrails again",
"Wiping sticky cotton candy residue off the lap bars",
"Wrangling a costumed performer through a door that's two inches too small",
"Wrestling the stuck restraint on row three",
"Zipping the mascot actor into a wearable ice vest"
```

</details>


### TikTok (73)

| Verb |
|------|
| Stitching a stranger |
| Duetting the original |
| Duetting a mutual |
| Learning the dance |
| Relearning the choreo |
| Doing the Renegade |
| Trend-hopping |
| Speed-running a trend |
| Syncing to the beat |
| Cutting on the beat |
| Nailing the transition |
| Failing the transition |
| Snapping into the transition |
| Timing the jump cut |
| Layering green screen |
| Green-screening the plot |
| Framing the POV |
| Spilling a storytime |
| Faking a storytime |
| Filming a GRWM |
| Documenting the day |
| Mouthing the lyrics |
| Lip-syncing dramatically |
| Testing the filter |
| Browsing TikTok Shop |
| Unboxing the haul |
| Packing an order |
| Sending a galaxy |
| Collecting virtual roses |
| Joining the LIVE |
| Cashing the Creator Fund check |
| Replying with video |
| Teasing part two |
| Dropping part two |
| Forgetting part two |
| Requesting part two |
| Browsing BookTok |
| Scrubbing with CleanTok |
| Debugging on DevTok |
| Baking feta pasta |
| Chopping the cucumber |
| Baking cloud bread |
| Hooking the viewer |
| Crafting the hook |
| Scrolling the FYP |
| Scrolling past bedtime |
| Watching at 3am |
| Pausing the scroll |
| Going down a rabbit hole |
| Training the algorithm |
| Resetting the algorithm |
| Analyzing watch time |
| Serving main character energy |
| Looping the sound |
| Remixing the trend |
| Recreating the trend |
| Seeding a niche trend |
| Muting trending sounds |
| Speeding up the audio |
| Slowing it down with reverb |
| Adding FYP tags |
| Pointing at floating text |
| Captioning the chaos |
| Changing the outfit |
| Staging the skit |
| Building FYP suspense |
| Capturing the reaction |
| Dropping the punchline |
| Ranking niche lore |
| Dancing in public |
| Covering the lens |
| Hoarding video drafts |
| Blaming the shadowban |

<details>
<summary>Copy as list</summary>

```
"Stitching a stranger",
"Duetting the original",
"Duetting a mutual",
"Learning the dance",
"Relearning the choreo",
"Doing the Renegade",
"Trend-hopping",
"Speed-running a trend",
"Syncing to the beat",
"Cutting on the beat",
"Nailing the transition",
"Failing the transition",
"Snapping into the transition",
"Timing the jump cut",
"Layering green screen",
"Green-screening the plot",
"Framing the POV",
"Spilling a storytime",
"Faking a storytime",
"Filming a GRWM",
"Documenting the day",
"Mouthing the lyrics",
"Lip-syncing dramatically",
"Testing the filter",
"Browsing TikTok Shop",
"Unboxing the haul",
"Packing an order",
"Sending a galaxy",
"Collecting virtual roses",
"Joining the LIVE",
"Cashing the Creator Fund check",
"Replying with video",
"Teasing part two",
"Dropping part two",
"Forgetting part two",
"Requesting part two",
"Browsing BookTok",
"Scrubbing with CleanTok",
"Debugging on DevTok",
"Baking feta pasta",
"Chopping the cucumber",
"Baking cloud bread",
"Hooking the viewer",
"Crafting the hook",
"Scrolling the FYP",
"Scrolling past bedtime",
"Watching at 3am",
"Pausing the scroll",
"Going down a rabbit hole",
"Training the algorithm",
"Resetting the algorithm",
"Analyzing watch time",
"Serving main character energy",
"Looping the sound",
"Remixing the trend",
"Recreating the trend",
"Seeding a niche trend",
"Muting trending sounds",
"Speeding up the audio",
"Slowing it down with reverb",
"Adding FYP tags",
"Pointing at floating text",
"Captioning the chaos",
"Changing the outfit",
"Staging the skit",
"Building FYP suspense",
"Capturing the reaction",
"Dropping the punchline",
"Ranking niche lore",
"Dancing in public",
"Covering the lens",
"Hoarding video drafts",
"Blaming the shadowban"
```

</details>


### TikTok Phrases (122)

Wait for it — for when Claude is stitching, duetting, and promising a part 2 that will never come.

| Verb |
|------|
| Waiting for part 2 that will never come |
| Waiting for part 2 to explain absolutely nothing |
| Typing "part 2?" before part 1 has even ended |
| Asking the void if this needs a part 2 |
| Restarting the dance for the 30th take |
| Restarting the dance because one elbow missed its cue |
| Practicing the hand moves before the beat drops |
| Realizing the dance has eight more counts |
| Forgetting the choreography right at the beat drop |
| Trying to hit the transition like the tutorial |
| Saving the transition fail for the bloopers |
| Snapping fingers to transition from dev into production |
| Watching a transition hide a jump cut and an existential crisis |
| Cutting to the outfit change one frame too late |
| Pretending the first take was intentional |
| Hiding the first 29 takes from the camera roll |
| Hoarding eighty drafts that will never see daylight |
| Losing three hours to "just one more" |
| Negotiating terms for just one more scroll |
| Forgetting why the app was opened in the first place |
| Looking up at 3am after one more video became 200 |
| Ending up on the weird side of the FYP at 3am |
| Side-eyeing the 3am FYP choices |
| Asking the FYP to find the correct side of TikTok |
| Treating the FYP like a production debugger |
| Hoping this final commit makes it onto the developer FYP |
| Adding #fyp as if the algorithm accepts command-line flags |
| Teaching the algorithm the difference between curiosity and commitment |
| Convincing the algorithm this account contains multitudes |
| Convincing the algorithm this framework is actually useful |
| Curating chaos for the algorithm's approval |
| Waking up to find the pull request shadowbanned |
| Leaving a cryptic comment to juice the engagement |
| Selling the POV in the first two seconds |
| Hooking the code reviewer in the first two seconds |
| Front-loading the hook before the attention-span garbage collector runs |
| Wondering why this sound is everywhere |
| Hearing the same trending sound for the hundredth time |
| Choosing the trending sound over a coherent explanation |
| Timing the punchline to the trending sound |
| Looping the audio until it becomes a personality |
| Looping the clip so the ending secretly becomes the beginning |
| Realizing the trending audio was muted for copyright |
| Syncing the deploy schedule to a sped-up remix |
| Lip-syncing with the confidence of a senior engineer |
| Lip-syncing with confidence and legally questionable accuracy |
| Explaining the joke in a stitch nobody asked for |
| Stitching context the original creator left out |
| Stitching the senior dev's tutorial to show an easier way |
| Watching a stitch become a courtroom cross-examination |
| Hoping the duet lands before the trend dies |
| Realizing the duet has better timing than the original |
| Missing the trend by approximately one business day |
| Getting emotionally invested in a stranger's storytime |
| Starting storytime with lore from three jobs ago |
| Framing this production bug as a POV storytime |
| POV: the tests pass only while nobody is watching |
| Pointing at floating text to explain the architecture |
| Pointing at floating text while the code compiles |
| Holding a tiny microphone to explain why the build failed |
| Putting parkour gameplay under the logs to hold attention |
| Using the green screen to hide the messy local repo |
| Using the green screen to present evidence nobody requested |
| Explaining the tech drama over badly cropped green-screen screenshots |
| Searching the camera roll for green-screen material |
| Doing a GRWM before tackling the production outage |
| Getting ready with no plans to leave |
| Doing a fit check before the daily standup |
| Letting "day in the life" become the whole day |
| Compressing an entire day into 14 seconds and a matcha |
| Watching a day in the life of an exhausted tech worker |
| Declaring "it's giving production" while the terminal disagrees |
| Realizing it's giving spaghetti code energy |
| Rating everything in "it's giving" metaphors |
| Applying a bold glamour filter to the unit test results |
| Trying a filter that knows far too much |
| Counting how many filters deep this goes |
| Letting the effect carry the entire production budget |
| Buying highly questionable gadgets from TikTok Shop |
| Checking TikTok Shop to see whether a lamp solves everything |
| Hoping TikTok Shop doesn't know too much |
| Getting targeted by tech bro dropshippers |
| Waiting for the LIVE gift animation to finish |
| Sending a virtual rose while the local build fails |
| Tapping furiously to send virtual roses to the server |
| Begging for gifts during a LIVE battle |
| Joining a LIVE just in time for the awkward silence |
| Calculating whether the Creator Fund covers one iced coffee |
| Drafting a comment that turns into a whole video reply |
| Replying to a comment with a video and three diagrams |
| Replying to a minor bug report with a defensive video essay |
| Pinning the comment that accidentally wrote a better hook |
| Opening the comments for the peer-reviewed fact-check |
| Pitching the bug fix like a GRWM hook |
| Bookmarking a recipe that will never be cooked |
| Trusting a FoodTok recipe with no measurements |
| Trying the viral feta pasta and ruining the kitchen |
| Folding feta into pasta like the deployment depends on it |
| Smashing a whole cucumber in a deli container for engagement |
| Falling into BookTok and emerging with 17 preorders |
| Wondering if BookTok will judge the TBR pile |
| Translating CleanTok motivation into actual chores |
| Cleaning the whole apartment for CleanTok instead of fixing the code |
| Cleaning one keyboard key for CleanTok |
| Trying to make DevTok look cinematic |
| Finding DevTok recommends the same three keyboards |
| Asking DevTok why the fix has 600 angry comments |
| Restocking a clear acrylic bin with mechanical switches |
| Whispering ASMR about syntax errors through a face mask |
| Acting natural in a clearly staged coding tutorial |
| Looking for the original creator of this legacy code |
| Putting a finger down if the code compiles first try |
| Discovering a niche devoted entirely to Victorian spoon drama |
| Refreshing the niche like a dependency tree |
| Re-filming because the lighting betrayed everyone |
| Writing a caption longer than the video |
| Reading the error log in the text-to-speech voice |
| Watching a 14-part series about a stranger's landlord |
| Commenting "the way I…" and never finishing the sentence |
| Answering "where'd you get that?" with a TikTok Shop link |
| Speed-running a 3-minute recipe in 60 seconds |
| Doing the Renegade in the server room |

<details>
<summary>Copy as list</summary>

```
"Waiting for part 2 that will never come",
"Waiting for part 2 to explain absolutely nothing",
"Typing \"part 2?\" before part 1 has even ended",
"Asking the void if this needs a part 2",
"Restarting the dance for the 30th take",
"Restarting the dance because one elbow missed its cue",
"Practicing the hand moves before the beat drops",
"Realizing the dance has eight more counts",
"Forgetting the choreography right at the beat drop",
"Trying to hit the transition like the tutorial",
"Saving the transition fail for the bloopers",
"Snapping fingers to transition from dev into production",
"Watching a transition hide a jump cut and an existential crisis",
"Cutting to the outfit change one frame too late",
"Pretending the first take was intentional",
"Hiding the first 29 takes from the camera roll",
"Hoarding eighty drafts that will never see daylight",
"Losing three hours to \"just one more\"",
"Negotiating terms for just one more scroll",
"Forgetting why the app was opened in the first place",
"Looking up at 3am after one more video became 200",
"Ending up on the weird side of the FYP at 3am",
"Side-eyeing the 3am FYP choices",
"Asking the FYP to find the correct side of TikTok",
"Treating the FYP like a production debugger",
"Hoping this final commit makes it onto the developer FYP",
"Adding #fyp as if the algorithm accepts command-line flags",
"Teaching the algorithm the difference between curiosity and commitment",
"Convincing the algorithm this account contains multitudes",
"Convincing the algorithm this framework is actually useful",
"Curating chaos for the algorithm's approval",
"Waking up to find the pull request shadowbanned",
"Leaving a cryptic comment to juice the engagement",
"Selling the POV in the first two seconds",
"Hooking the code reviewer in the first two seconds",
"Front-loading the hook before the attention-span garbage collector runs",
"Wondering why this sound is everywhere",
"Hearing the same trending sound for the hundredth time",
"Choosing the trending sound over a coherent explanation",
"Timing the punchline to the trending sound",
"Looping the audio until it becomes a personality",
"Looping the clip so the ending secretly becomes the beginning",
"Realizing the trending audio was muted for copyright",
"Syncing the deploy schedule to a sped-up remix",
"Lip-syncing with the confidence of a senior engineer",
"Lip-syncing with confidence and legally questionable accuracy",
"Explaining the joke in a stitch nobody asked for",
"Stitching context the original creator left out",
"Stitching the senior dev's tutorial to show an easier way",
"Watching a stitch become a courtroom cross-examination",
"Hoping the duet lands before the trend dies",
"Realizing the duet has better timing than the original",
"Missing the trend by approximately one business day",
"Getting emotionally invested in a stranger's storytime",
"Starting storytime with lore from three jobs ago",
"Framing this production bug as a POV storytime",
"POV: the tests pass only while nobody is watching",
"Pointing at floating text to explain the architecture",
"Pointing at floating text while the code compiles",
"Holding a tiny microphone to explain why the build failed",
"Putting parkour gameplay under the logs to hold attention",
"Using the green screen to hide the messy local repo",
"Using the green screen to present evidence nobody requested",
"Explaining the tech drama over badly cropped green-screen screenshots",
"Searching the camera roll for green-screen material",
"Doing a GRWM before tackling the production outage",
"Getting ready with no plans to leave",
"Doing a fit check before the daily standup",
"Letting \"day in the life\" become the whole day",
"Compressing an entire day into 14 seconds and a matcha",
"Watching a day in the life of an exhausted tech worker",
"Declaring \"it's giving production\" while the terminal disagrees",
"Realizing it's giving spaghetti code energy",
"Rating everything in \"it's giving\" metaphors",
"Applying a bold glamour filter to the unit test results",
"Trying a filter that knows far too much",
"Counting how many filters deep this goes",
"Letting the effect carry the entire production budget",
"Buying highly questionable gadgets from TikTok Shop",
"Checking TikTok Shop to see whether a lamp solves everything",
"Hoping TikTok Shop doesn't know too much",
"Getting targeted by tech bro dropshippers",
"Waiting for the LIVE gift animation to finish",
"Sending a virtual rose while the local build fails",
"Tapping furiously to send virtual roses to the server",
"Begging for gifts during a LIVE battle",
"Joining a LIVE just in time for the awkward silence",
"Calculating whether the Creator Fund covers one iced coffee",
"Drafting a comment that turns into a whole video reply",
"Replying to a comment with a video and three diagrams",
"Replying to a minor bug report with a defensive video essay",
"Pinning the comment that accidentally wrote a better hook",
"Opening the comments for the peer-reviewed fact-check",
"Pitching the bug fix like a GRWM hook",
"Bookmarking a recipe that will never be cooked",
"Trusting a FoodTok recipe with no measurements",
"Trying the viral feta pasta and ruining the kitchen",
"Folding feta into pasta like the deployment depends on it",
"Smashing a whole cucumber in a deli container for engagement",
"Falling into BookTok and emerging with 17 preorders",
"Wondering if BookTok will judge the TBR pile",
"Translating CleanTok motivation into actual chores",
"Cleaning the whole apartment for CleanTok instead of fixing the code",
"Cleaning one keyboard key for CleanTok",
"Trying to make DevTok look cinematic",
"Finding DevTok recommends the same three keyboards",
"Asking DevTok why the fix has 600 angry comments",
"Restocking a clear acrylic bin with mechanical switches",
"Whispering ASMR about syntax errors through a face mask",
"Acting natural in a clearly staged coding tutorial",
"Looking for the original creator of this legacy code",
"Putting a finger down if the code compiles first try",
"Discovering a niche devoted entirely to Victorian spoon drama",
"Refreshing the niche like a dependency tree",
"Re-filming because the lighting betrayed everyone",
"Writing a caption longer than the video",
"Reading the error log in the text-to-speech voice",
"Watching a 14-part series about a stranger's landlord",
"Commenting \"the way I…\" and never finishing the sentence",
"Answering \"where'd you get that?\" with a TikTok Shop link",
"Speed-running a 3-minute recipe in 60 seconds",
"Doing the Renegade in the server room"
```

</details>


### Trading / Crypto (13)

| Verb |
|------|
| Hodling |
| Longing |
| Shorting |
| Staking |
| Mining |
| Minting |
| Degening |
| Apeing |
| Mooning |
| Swapping |
| Charting |
| Yieldfarming |
| Arbitraging |

<details>
<summary>Copy as list</summary>

```
"Hodling",
"Longing",
"Shorting",
"Staking",
"Mining",
"Minting",
"Degening",
"Apeing",
"Mooning",
"Swapping",
"Charting",
"Yieldfarming",
"Arbitraging"
```

</details>


### Trolling (85)

| Verb |
|------|
| Trolling |
| Baiting |
| Ratioing |
| Flaming |
| Flamebaiting |
| Ragebaiting |
| Sealioning |
| Concern trolling |
| Derailing |
| Dogpiling |
| Brigading |
| Subtweeting |
| Quote-tweeting |
| Nitpicking |
| Quibbling |
| Splitting hairs |
| Moving goalposts |
| Pranking |
| Punking |
| Hoaxing |
| Engagement farming |
| Karma farming |
| Memeing |
| Lurking |
| Sockpuppeting |
| Astroturfing |
| Catfishing |
| Needling |
| Ribbing |
| Joshing |
| Razzing |
| Taunting |
| Mocking |
| Goading |
| Provoking |
| Heckling |
| Winding up |
| Yanking chains |
| Pulling legs |
| Hoodwinking |
| Hornswoggling |
| Rope-a-doping |
| Deadpanning |
| Faking out |
| Threadjacking |
| Bikeshedding |
| Sassing |
| Griefing |
| Bumping |
| Strawmanning |
| Review-bombing |
| Vaguebooking |
| Vagueposting |
| Doomposting |
| Cross-posting |
| Reposting |
| Copypasting |
| Dunking |
| Owning |
| Tone-policing |
| Rules-lawyering |
| Backseat coding |
| T-posing |
| Jebaiting |
| Spawn-camping |
| Facepalming |
| Stirring the pot |
| Poking the bear |
| Riling up |
| Egging on |
| Rustling jimmies |
| Gish-galloping |
| Playing devil's advocate |
| Bait-and-switching |
| Ding-dong-ditching |
| Spoiling the ending |
| Feeding the trolls |
| Taking the bait |
| Posting through it |
| Spamming |
| Flooding |
| Dragging |
| Backpedaling |
| Ghosting |
| Sniffing out bait |

<details>
<summary>Copy as list</summary>

```
"Trolling",
"Baiting",
"Ratioing",
"Flaming",
"Flamebaiting",
"Ragebaiting",
"Sealioning",
"Concern trolling",
"Derailing",
"Dogpiling",
"Brigading",
"Subtweeting",
"Quote-tweeting",
"Nitpicking",
"Quibbling",
"Splitting hairs",
"Moving goalposts",
"Pranking",
"Punking",
"Hoaxing",
"Engagement farming",
"Karma farming",
"Memeing",
"Lurking",
"Sockpuppeting",
"Astroturfing",
"Catfishing",
"Needling",
"Ribbing",
"Joshing",
"Razzing",
"Taunting",
"Mocking",
"Goading",
"Provoking",
"Heckling",
"Winding up",
"Yanking chains",
"Pulling legs",
"Hoodwinking",
"Hornswoggling",
"Rope-a-doping",
"Deadpanning",
"Faking out",
"Threadjacking",
"Bikeshedding",
"Sassing",
"Griefing",
"Bumping",
"Strawmanning",
"Review-bombing",
"Vaguebooking",
"Vagueposting",
"Doomposting",
"Cross-posting",
"Reposting",
"Copypasting",
"Dunking",
"Owning",
"Tone-policing",
"Rules-lawyering",
"Backseat coding",
"T-posing",
"Jebaiting",
"Spawn-camping",
"Facepalming",
"Stirring the pot",
"Poking the bear",
"Riling up",
"Egging on",
"Rustling jimmies",
"Gish-galloping",
"Playing devil's advocate",
"Bait-and-switching",
"Ding-dong-ditching",
"Spoiling the ending",
"Feeding the trolls",
"Taking the bait",
"Posting through it",
"Spamming",
"Flooding",
"Dragging",
"Backpedaling",
"Ghosting",
"Sniffing out bait"
```

</details>


### Trolling Phrases (121)

Well, actually... for when Claude is baiting, ratioing and necroposting its way to a working build.

| Verb |
|------|
| Pretending the build failed |
| Posting "FIRST!" above the useful answer |
| Drafting a very sincere "well actually" |
| Replying "well actually" to your code comments |
| Well-actuallying the docs you wrote |
| Composing the perfect ratio |
| Ratioing your earlier assumption |
| Ratioing the error message |
| Searching for the original copypasta |
| Reciting the sacred stack trace like copypasta |
| Pasting the Navy Seal copypasta into the logs |
| Sending you a link that is definitely not a Rickroll |
| Following a suspiciously familiar hyperlink |
| Hiding a Rickroll in the README |
| Never gonna give your build up |
| Baiting you into reading the docs |
| Baiting you with "one weird trick" |
| Starting a flame war with the linter |
| Starting a polite flame war with TypeScript |
| Starting a Vim vs. Emacs holy war |
| Turning one typo into a 40-post flame war |
| Necroposting in a 2019 thread |
| Bumping a 14-year-old Stack Overflow thread |
| Reviving a thread from 2007 |
| Moving the goalposts one commit at a time |
| Moving the goalposts into another repository |
| Sealioning your requirements |
| Asking "source?" for a universally known fact |
| Being the reply guy in your mentions |
| Clickbaiting the progress bar |
| Ragebaiting the type checker |
| Concern-trolling the architecture |
| Dogpiling on a code smell |
| Subtweeting the legacy module |
| Subtweeting the type checker |
| Quote-tweeting your error message |
| Quoting the entire post to say "This." |
| Replying "This." to a wildly controversial opinion |
| Nitpicking whitespace like it's 2007 |
| Opening a PR that just changes tabs to spaces |
| Hoaxing a missing semicolon |
| Replacing all semicolons with Greek question marks |
| Phishing for a reaction |
| Engagement-farming your attention |
| Rope-a-doping the compiler |
| Sandbagging the easy fix |
| Declaring that it works on my machine |
| Closing your ticket as "works on my machine" |
| Heckling the null pointer |
| Gaslighting the flaky test |
| Faking a merge conflict for dramatic effect |
| Astroturfing support for the refactor |
| Lurking in your codebase like a forum ghost |
| Trolling the dev team group chat |
| Pranking you with a successful run |
| Formatting your hard drive (just kidding) |
| Pushing directly to main on a Friday at 5 PM |
| Marking your issue as a duplicate of an unrelated thread |
| Adding "TODO: fix this garbage" to your pristine code |
| Drafting a 5,000-word manifesto about why you're wrong |
| Asking if you've tried turning it off and on again |
| Deploying bugs to production to keep things interesting |
| Telling you to "Read The Friendly Manual" |
| Deliberately ignoring your system prompt |
| Explaining a joke until it's no longer funny |
| Responding "TL;DR" to your architecture question |
| Changing your color scheme to Hot Dog Stand |
| Correcting your grammar instead of answering your question |
| Creating a GUI interface using Visual Basic to track your IP |
| Insisting that HTML is a programming language |
| Suggesting we rewrite the entire codebase in Rust |
| Pinging @channel to announce a minor typo fix |
| Dropping a "u mad bro?" into the error logs |
| Generating an unskippable 30-second ad |
| Leaving your message on read |
| Writing a bot to downvote your commits |
| Renaming all your variables to single letters |
| Blaming the intern for the syntax error |
| Threatening to tell your manager about this code quality |
| Slowly typing out the lyrics to "All Star" |
| Arguing that a hot dog is a sandwich |
| Claiming my uncle works at Nintendo |
| Checking whether someone is wrong on the internet |
| Hiding the answer behind a spoiler tag |
| Replying all to "please stop replying all" |
| Citing "trust me, bro" as a primary source |
| Drafting a calm and reasonable overreaction |
| Blaming DNS before the evidence arrives |
| Renaming the bug an undocumented feature |
| Reading the prompt in the worst possible faith |
| Preparing an unnecessarily detailed rebuttal |
| Waiting for a moderator to lock the thread |
| Taking a screenshot before it gets deleted |
| Feeding the troll one last time |
| Opening 37 tabs of supporting evidence |
| Posting the same answer with more confidence |
| Inventing an elaborate forum signature |
| Loading the dancing banana GIF |
| Awarding imaginary internet points |
| Asking an aggressively leading question |
| Mistaking sarcasm for a requirement |
| Force-pushing to main in spirit |
| Rebasing your confidence |
| Bisecting who started it |
| Resolving the conflict by escalating it |
| Pausing dramatically before the obvious answer |
| Returning the answer after this brief prank |
| Replying "nvm, fixed it" with no further details |
| Wondering what DenverCoder9 saw |
| Marking the thread [SOLVED] without the solution |
| Sending you a Let Me Google That For You link |
| Signing the commit with a trollface |
| Saying "hey" and then nothing else |
| Replying "k" |
| Answering your question with a question |
| Suggesting jQuery as the answer |
| Mentioning that I use Arch, btw |
| Sitting at 99% for dramatic effect |
| Swapping your Q and W keycaps |
| Setting your wallpaper to a screenshot of your desktop |
| Putting a sticky note under your mouse |

<details>
<summary>Copy as list</summary>

```
"Pretending the build failed",
"Posting \"FIRST!\" above the useful answer",
"Drafting a very sincere \"well actually\"",
"Replying \"well actually\" to your code comments",
"Well-actuallying the docs you wrote",
"Composing the perfect ratio",
"Ratioing your earlier assumption",
"Ratioing the error message",
"Searching for the original copypasta",
"Reciting the sacred stack trace like copypasta",
"Pasting the Navy Seal copypasta into the logs",
"Sending you a link that is definitely not a Rickroll",
"Following a suspiciously familiar hyperlink",
"Hiding a Rickroll in the README",
"Never gonna give your build up",
"Baiting you into reading the docs",
"Baiting you with \"one weird trick\"",
"Starting a flame war with the linter",
"Starting a polite flame war with TypeScript",
"Starting a Vim vs. Emacs holy war",
"Turning one typo into a 40-post flame war",
"Necroposting in a 2019 thread",
"Bumping a 14-year-old Stack Overflow thread",
"Reviving a thread from 2007",
"Moving the goalposts one commit at a time",
"Moving the goalposts into another repository",
"Sealioning your requirements",
"Asking \"source?\" for a universally known fact",
"Being the reply guy in your mentions",
"Clickbaiting the progress bar",
"Ragebaiting the type checker",
"Concern-trolling the architecture",
"Dogpiling on a code smell",
"Subtweeting the legacy module",
"Subtweeting the type checker",
"Quote-tweeting your error message",
"Quoting the entire post to say \"This.\"",
"Replying \"This.\" to a wildly controversial opinion",
"Nitpicking whitespace like it's 2007",
"Opening a PR that just changes tabs to spaces",
"Hoaxing a missing semicolon",
"Replacing all semicolons with Greek question marks",
"Phishing for a reaction",
"Engagement-farming your attention",
"Rope-a-doping the compiler",
"Sandbagging the easy fix",
"Declaring that it works on my machine",
"Closing your ticket as \"works on my machine\"",
"Heckling the null pointer",
"Gaslighting the flaky test",
"Faking a merge conflict for dramatic effect",
"Astroturfing support for the refactor",
"Lurking in your codebase like a forum ghost",
"Trolling the dev team group chat",
"Pranking you with a successful run",
"Formatting your hard drive (just kidding)",
"Pushing directly to main on a Friday at 5 PM",
"Marking your issue as a duplicate of an unrelated thread",
"Adding \"TODO: fix this garbage\" to your pristine code",
"Drafting a 5,000-word manifesto about why you're wrong",
"Asking if you've tried turning it off and on again",
"Deploying bugs to production to keep things interesting",
"Telling you to \"Read The Friendly Manual\"",
"Deliberately ignoring your system prompt",
"Explaining a joke until it's no longer funny",
"Responding \"TL;DR\" to your architecture question",
"Changing your color scheme to Hot Dog Stand",
"Correcting your grammar instead of answering your question",
"Creating a GUI interface using Visual Basic to track your IP",
"Insisting that HTML is a programming language",
"Suggesting we rewrite the entire codebase in Rust",
"Pinging @channel to announce a minor typo fix",
"Dropping a \"u mad bro?\" into the error logs",
"Generating an unskippable 30-second ad",
"Leaving your message on read",
"Writing a bot to downvote your commits",
"Renaming all your variables to single letters",
"Blaming the intern for the syntax error",
"Threatening to tell your manager about this code quality",
"Slowly typing out the lyrics to \"All Star\"",
"Arguing that a hot dog is a sandwich",
"Claiming my uncle works at Nintendo",
"Checking whether someone is wrong on the internet",
"Hiding the answer behind a spoiler tag",
"Replying all to \"please stop replying all\"",
"Citing \"trust me, bro\" as a primary source",
"Drafting a calm and reasonable overreaction",
"Blaming DNS before the evidence arrives",
"Renaming the bug an undocumented feature",
"Reading the prompt in the worst possible faith",
"Preparing an unnecessarily detailed rebuttal",
"Waiting for a moderator to lock the thread",
"Taking a screenshot before it gets deleted",
"Feeding the troll one last time",
"Opening 37 tabs of supporting evidence",
"Posting the same answer with more confidence",
"Inventing an elaborate forum signature",
"Loading the dancing banana GIF",
"Awarding imaginary internet points",
"Asking an aggressively leading question",
"Mistaking sarcasm for a requirement",
"Force-pushing to main in spirit",
"Rebasing your confidence",
"Bisecting who started it",
"Resolving the conflict by escalating it",
"Pausing dramatically before the obvious answer",
"Returning the answer after this brief prank",
"Replying \"nvm, fixed it\" with no further details",
"Wondering what DenverCoder9 saw",
"Marking the thread [SOLVED] without the solution",
"Sending you a Let Me Google That For You link",
"Signing the commit with a trollface",
"Saying \"hey\" and then nothing else",
"Replying \"k\"",
"Answering your question with a question",
"Suggesting jQuery as the answer",
"Mentioning that I use Arch, btw",
"Sitting at 99% for dramatic effect",
"Swapping your Q and W keycaps",
"Setting your wallpaper to a screenshot of your desktop",
"Putting a sticky note under your mouse"
```

</details>


### Twitch (53)

| Verb |
|------|
| Spamming Pog |
| Spamming KEKW |
| Hiding behind Kappa |
| Farming LULs |
| Typing monkaS |
| Chanting W |
| Spamming L |
| Pasting copypastas |
| Enabling slow mode |
| Enabling emote-only |
| Locking sub-only mode |
| Timing out trolls |
| Pinging mods |
| Backseat gaming |
| Ignoring backseaters |
| Missing chat messages |
| Questioning reality |
| Just chatting |
| Streaming IRL |
| Speedrunning commits |
| Raiding neighbors |
| Catching a raid |
| Passing the host |
| Subscribing with Prime |
| Cheering bits |
| Running predictions |
| Betting channel points |
| Redeeming channel points |
| Believing harder |
| Doubting louder |
| Clipping that |
| Reviewing the VOD |
| Airing a rerun |
| Extending the subathon |
| Surviving the subathon |
| Adding stream delay |
| Switching OBS scenes |
| Framing the webcam |
| Reaching Affiliate |
| Making Partner |
| Welcoming in chat |
| Live coding |
| Sniping streams |
| Dodging stream snipers |
| Claiming drops |
| Extending Starting Soon |
| Showing the BRB screen |
| Reading donation TTS |
| Triggering alerts |
| Chasing the follower goal |
| Dropping frames |
| Running a mid-roll |
| Paying respects |

<details>
<summary>Copy as list</summary>

```
"Spamming Pog",
"Spamming KEKW",
"Hiding behind Kappa",
"Farming LULs",
"Typing monkaS",
"Chanting W",
"Spamming L",
"Pasting copypastas",
"Enabling slow mode",
"Enabling emote-only",
"Locking sub-only mode",
"Timing out trolls",
"Pinging mods",
"Backseat gaming",
"Ignoring backseaters",
"Missing chat messages",
"Questioning reality",
"Just chatting",
"Streaming IRL",
"Speedrunning commits",
"Raiding neighbors",
"Catching a raid",
"Passing the host",
"Subscribing with Prime",
"Cheering bits",
"Running predictions",
"Betting channel points",
"Redeeming channel points",
"Believing harder",
"Doubting louder",
"Clipping that",
"Reviewing the VOD",
"Airing a rerun",
"Extending the subathon",
"Surviving the subathon",
"Adding stream delay",
"Switching OBS scenes",
"Framing the webcam",
"Reaching Affiliate",
"Making Partner",
"Welcoming in chat",
"Live coding",
"Sniping streams",
"Dodging stream snipers",
"Claiming drops",
"Extending Starting Soon",
"Showing the BRB screen",
"Reading donation TTS",
"Triggering alerts",
"Chasing the follower goal",
"Dropping frames",
"Running a mid-roll",
"Paying respects"
```

</details>


### Twitch Phrases (92)

Chat, clip that — for when Claude is betting all its channel points on the tests passing.

| Verb |
|------|
| Sitting on the Starting Soon screen for 20 minutes |
| Waiting on Starting Soon long enough to finish a side quest |
| Letting the Starting Soon playlist loop one more time |
| Betting all channel points on the tests passing |
| Stacking channel points on "it works on my machine" |
| Spending channel points to make the tests run twice |
| Cashing in channel points to remind the developer to hydrate |
| Asking chat if this stack trace is real |
| Answering "chat, is this real?" with another print statement |
| Watching the BRB screen outlive the bugfix |
| Leaving the BRB screen up while frantically searching the error |
| Returning from BRB before the build does |
| Turning on slow mode for the recursive arguments |
| Enabling slow mode because the error logs scroll too fast |
| Putting the stream in sub-only until CI goes green |
| Locking chat to subscribers after the semicolon discourse |
| Entering emote-only mode because words have failed the build |
| Putting the terminal in emote-only mode during the outage |
| Banning backseaters who keep suggesting a different framework |
| Explaining that backseat coding still counts as backseat gaming |
| Typing F in the chat for the fallen production database |
| Paying respects to the function deleted too soon |
| Watching W spam become a load test |
| Spamming W when the flaky test finally passes |
| Pushing to main just to farm Ws in chat |
| Watching L spam arrive before CI finishes |
| Yelling "chat, clip that" at a clean one-take fix |
| Asking chat to clip the accidental production deploy |
| Watching the clip outrun the original stream |
| Waiting for donation TTS to finish reading the stack trace |
| Letting donation TTS pronounce Kubernetes with confidence |
| Watching the believers lose everything when the build fails |
| Watching the believers celebrate one green checkmark |
| Joining the doubters right before the rollback |
| Fueling a level five hype train for a single unit test |
| Boarding a hype train powered entirely by merge conflicts |
| Subscribing with Prime to unlock the premium error messages |
| Remembering to renew the Prime sub before the month resets |
| Thanking the anonymous legend for five gifted subs |
| Cheering 100 bits at a one-bit fix |
| Cheering bits every time the linter stays quiet |
| Raiding the next channel with a party of debuggers |
| Raiding a random channel with a thousand unresolved merge conflicts |
| Remembering when hosting was a button and not a history lesson |
| Lurking in Just Chatting instead of reviewing pull requests |
| Filling Just Chatting with increasingly nervous compiler updates |
| Lurking through three hours of dependency updates |
| Farming drops while the loading spinner farms patience |
| Claiming a drop that just contains more unhandled exceptions |
| Blaming stream delay on the weird race condition |
| Waiting for the stream delay to catch up to the production panic |
| Switching OBS scenes instead of switching branches |
| Forgetting to switch scenes and coding out of frame for an hour |
| Keeping the webcam in the corner where the exception can't see it |
| Staring into the webcam while the servers burn |
| Surviving hour 23 of a 24-hour subathon on cold pizza |
| Extending the subathon just to fix a single typo |
| Timing out the user who pasted the entire error log |
| Timing out chatters who ask when the feature will be finished |
| Timing out the bot that timed out the bot |
| Welcoming in chat right as the server forgets auth |
| Welcoming chat to another twelve-hour debugging marathon |
| Taking the IRL stream directly to the server rack |
| Deploying on a Friday and immediately switching to IRL |
| Speedrunning the deployment pipeline, any% category |
| Speedrunning the happy path before the raid arrives |
| Rewatching the VOD to figure out how it ever compiled |
| Checking the VOD for the bug that only existed live |
| Airing a rerun because the bug came back too |
| Streaming to a smart fridge to hit Affiliate |
| Applying for Affiliate after one successful localhost demo |
| Reaching Partner before reaching code coverage |
| Coding live with zero undo history and maximum confidence |
| Pasting a giant copypasta instead of reading the docs |
| Letting monkaS ride until the frames stabilize |
| Letting Kappa carry the awkward silence after the crash |
| Watching KEKW fill chat when the "quick fix" explodes |
| Holding LUL for the comment that turned out to be load-bearing |
| Scrolling up to the message the streamer definitely did not see |
| Pretending the streamer didn't see that memory leak |
| Explaining to chat that it worked perfectly on local |
| Getting stream sniped by an unannounced API deprecation |
| Running three minutes of ads right as the bug is found |
| Hitting the follower goal one bot cleanup at a time |
| Smashing the follower goal to unlock a new tier of bugs |
| Dropping seventy frames running Docker locally |
| Blaming dropped frames for the failure in staging |
| Whispering the mods to delete the embarrassing console logs |
| Losing VIP status for pushing untested code to production |
| Buffering politely while chat invents new lore |
| Watching chat solve the bug three minutes before the streamer does |
| Hearing the donation sound effect in the middle of the explanation |

<details>
<summary>Copy as list</summary>

```
"Sitting on the Starting Soon screen for 20 minutes",
"Waiting on Starting Soon long enough to finish a side quest",
"Letting the Starting Soon playlist loop one more time",
"Betting all channel points on the tests passing",
"Stacking channel points on \"it works on my machine\"",
"Spending channel points to make the tests run twice",
"Cashing in channel points to remind the developer to hydrate",
"Asking chat if this stack trace is real",
"Answering \"chat, is this real?\" with another print statement",
"Watching the BRB screen outlive the bugfix",
"Leaving the BRB screen up while frantically searching the error",
"Returning from BRB before the build does",
"Turning on slow mode for the recursive arguments",
"Enabling slow mode because the error logs scroll too fast",
"Putting the stream in sub-only until CI goes green",
"Locking chat to subscribers after the semicolon discourse",
"Entering emote-only mode because words have failed the build",
"Putting the terminal in emote-only mode during the outage",
"Banning backseaters who keep suggesting a different framework",
"Explaining that backseat coding still counts as backseat gaming",
"Typing F in the chat for the fallen production database",
"Paying respects to the function deleted too soon",
"Watching W spam become a load test",
"Spamming W when the flaky test finally passes",
"Pushing to main just to farm Ws in chat",
"Watching L spam arrive before CI finishes",
"Yelling \"chat, clip that\" at a clean one-take fix",
"Asking chat to clip the accidental production deploy",
"Watching the clip outrun the original stream",
"Waiting for donation TTS to finish reading the stack trace",
"Letting donation TTS pronounce Kubernetes with confidence",
"Watching the believers lose everything when the build fails",
"Watching the believers celebrate one green checkmark",
"Joining the doubters right before the rollback",
"Fueling a level five hype train for a single unit test",
"Boarding a hype train powered entirely by merge conflicts",
"Subscribing with Prime to unlock the premium error messages",
"Remembering to renew the Prime sub before the month resets",
"Thanking the anonymous legend for five gifted subs",
"Cheering 100 bits at a one-bit fix",
"Cheering bits every time the linter stays quiet",
"Raiding the next channel with a party of debuggers",
"Raiding a random channel with a thousand unresolved merge conflicts",
"Remembering when hosting was a button and not a history lesson",
"Lurking in Just Chatting instead of reviewing pull requests",
"Filling Just Chatting with increasingly nervous compiler updates",
"Lurking through three hours of dependency updates",
"Farming drops while the loading spinner farms patience",
"Claiming a drop that just contains more unhandled exceptions",
"Blaming stream delay on the weird race condition",
"Waiting for the stream delay to catch up to the production panic",
"Switching OBS scenes instead of switching branches",
"Forgetting to switch scenes and coding out of frame for an hour",
"Keeping the webcam in the corner where the exception can't see it",
"Staring into the webcam while the servers burn",
"Surviving hour 23 of a 24-hour subathon on cold pizza",
"Extending the subathon just to fix a single typo",
"Timing out the user who pasted the entire error log",
"Timing out chatters who ask when the feature will be finished",
"Timing out the bot that timed out the bot",
"Welcoming in chat right as the server forgets auth",
"Welcoming chat to another twelve-hour debugging marathon",
"Taking the IRL stream directly to the server rack",
"Deploying on a Friday and immediately switching to IRL",
"Speedrunning the deployment pipeline, any% category",
"Speedrunning the happy path before the raid arrives",
"Rewatching the VOD to figure out how it ever compiled",
"Checking the VOD for the bug that only existed live",
"Airing a rerun because the bug came back too",
"Streaming to a smart fridge to hit Affiliate",
"Applying for Affiliate after one successful localhost demo",
"Reaching Partner before reaching code coverage",
"Coding live with zero undo history and maximum confidence",
"Pasting a giant copypasta instead of reading the docs",
"Letting monkaS ride until the frames stabilize",
"Letting Kappa carry the awkward silence after the crash",
"Watching KEKW fill chat when the \"quick fix\" explodes",
"Holding LUL for the comment that turned out to be load-bearing",
"Scrolling up to the message the streamer definitely did not see",
"Pretending the streamer didn't see that memory leak",
"Explaining to chat that it worked perfectly on local",
"Getting stream sniped by an unannounced API deprecation",
"Running three minutes of ads right as the bug is found",
"Hitting the follower goal one bot cleanup at a time",
"Smashing the follower goal to unlock a new tier of bugs",
"Dropping seventy frames running Docker locally",
"Blaming dropped frames for the failure in staging",
"Whispering the mods to delete the embarrassing console logs",
"Losing VIP status for pushing untested code to production",
"Buffering politely while chat invents new lore",
"Watching chat solve the bug three minutes before the streamer does",
"Hearing the donation sound effect in the middle of the explanation"
```

</details>


### Vibe Check (110)

Gentle nudges for AI-assisted developers — reminders that make you a better engineer, one spinner tick at a time.

| Verb |
|------|
| Did you read the error message? |
| Do you understand what this code does? |
| What happens if this fails? |
| Have you tested the unhappy path? |
| Are secrets out of the codebase? |
| Could this accept malicious input? |
| What edge cases are you missing? |
| When did you last commit? |
| Is there a test for this? |
| Would you mass-deploy this on a Friday? |
| Who owns this if it breaks at 3am? |
| Does this need a rollback plan? |
| Did you check the dependency licenses? |
| Are you logging sensitive data? |
| Have you validated all user input? |
| SQL injection: are you sure? |
| Is this endpoint authenticated? |
| What does the error message tell the user? |
| Could another dev maintain this? |
| Are you duplicating existing code? |
| Did you check for race conditions? |
| Is this idempotent on retry? |
| Have you tested on staging? |
| What if the external API is down? |
| Are promises and async calls handled? |
| Did you null-check before using that? |
| Is the blast radius small if this breaks? |
| Have you run the linter? |
| Does this scale under load? |
| Are you blindly accepting AI output? |
| Did you actually read the diff? |
| Is this solving the right problem? |
| Will this make sense in six months? |
| Are the variable names self-explanatory? |
| What would a code reviewer flag here? |
| Did you test with real-world data? |
| Is there proper error handling? |
| Are you over-engineering this? |
| What's the simplest solution here? |
| Did you check for memory leaks? |
| Is the CI pipeline green? |
| Have you considered accessibility? |
| Are feature flags in place? |
| Did you update the docs? |
| Is the schema explicitly defined? |
| Have you scanned for vulnerabilities? |
| What's the monitoring story? |
| Can you reproduce this locally? |
| Did you get a second pair of eyes? |
| Are you trusting the AI too much? |
| What broke the last time you skipped tests? |
| Is there a clear source of truth? |
| Does this respect rate limits? |
| Are you handling timeouts? |
| Is PII scrubbed from logs? |
| Does this break backward compatibility? |
| Have you checked all the TODOs? |
| Is this change behind a feature flag? |
| Are the permissions least-privilege? |
| Ship it, or think about it one more minute? |
| Did you follow TDD? |
| Did you use the JTDB framework? |
| Did you run the RED phase before the GREEN phase? |
| Did you add sad-path tests? |
| Do you have integration tests? |
| Do you create a contract.md before you deploy sub-agents? |
| Do you have contract tests to catch drift between front-end and back-end? |
| Do you have a catalog.yaml to standardize all boundary enums? |
| Have you seen the test fail? |
| Is this class single-responsibility? |
| Does this depend on abstractions? |
| Open for extension, closed for modification? |
| Is Liskov preserved here? |
| Are your interfaces segregated? |
| Is there a code smell here? |
| Can you extract a method? |
| Are you eliminating duplication? |
| Time to refactor? |
| Quick hack or permanent fix? |
| Have you logged the tech debt? |
| Is this a leaky abstraction? |
| Are your layer dependencies correct? |
| Does the domain logic live in the domain? |
| Are your bounded contexts explicit? |
| Is your ubiquitous language consistent? |
| Did you pin your dependencies? |
| Are builds reproducible? |
| Is your container image lean? |
| Are your logs structured? |
| Did you set meaningful alerts? |
| Could this error go unnoticed? |
| Is your code self-documenting? |
| Did you update the changelog? |
| Is the PR description clear? |
| Could you pair on this? |
| Don't repeat yourself |
| Make it work, make it right, make it fast |
| Is this function doing too much? |
| Would you approve this in code review? |
| Are you testing behavior, not implementation? |
| Is this the right level of abstraction? |
| Premature optimization? |
| Is this a command or a query? Not both. |
| Are exceptions enriched with context? |
| Never return null when you can return empty |
| Is shared mutable state minimized? |
| Does this follow the principle of least surprise? |
| Tracer bullet: does it hit the target? |
| Are you programming by coincidence? |
| Refactor commits separate from feature commits? |

<details>
<summary>Copy as list</summary>

```
"Did you read the error message?",
"Do you understand what this code does?",
"What happens if this fails?",
"Have you tested the unhappy path?",
"Are secrets out of the codebase?",
"Could this accept malicious input?",
"What edge cases are you missing?",
"When did you last commit?",
"Is there a test for this?",
"Would you mass-deploy this on a Friday?",
"Who owns this if it breaks at 3am?",
"Does this need a rollback plan?",
"Did you check the dependency licenses?",
"Are you logging sensitive data?",
"Have you validated all user input?",
"SQL injection: are you sure?",
"Is this endpoint authenticated?",
"What does the error message tell the user?",
"Could another dev maintain this?",
"Are you duplicating existing code?",
"Did you check for race conditions?",
"Is this idempotent on retry?",
"Have you tested on staging?",
"What if the external API is down?",
"Are promises and async calls handled?",
"Did you null-check before using that?",
"Is the blast radius small if this breaks?",
"Have you run the linter?",
"Does this scale under load?",
"Are you blindly accepting AI output?",
"Did you actually read the diff?",
"Is this solving the right problem?",
"Will this make sense in six months?",
"Are the variable names self-explanatory?",
"What would a code reviewer flag here?",
"Did you test with real-world data?",
"Is there proper error handling?",
"Are you over-engineering this?",
"What's the simplest solution here?",
"Did you check for memory leaks?",
"Is the CI pipeline green?",
"Have you considered accessibility?",
"Are feature flags in place?",
"Did you update the docs?",
"Is the schema explicitly defined?",
"Have you scanned for vulnerabilities?",
"What's the monitoring story?",
"Can you reproduce this locally?",
"Did you get a second pair of eyes?",
"Are you trusting the AI too much?",
"What broke the last time you skipped tests?",
"Is there a clear source of truth?",
"Does this respect rate limits?",
"Are you handling timeouts?",
"Is PII scrubbed from logs?",
"Does this break backward compatibility?",
"Have you checked all the TODOs?",
"Is this change behind a feature flag?",
"Are the permissions least-privilege?",
"Ship it, or think about it one more minute?",
"Did you follow TDD?",
"Did you use the JTDB framework?",
"Did you run the RED phase before the GREEN phase?",
"Did you add sad-path tests?",
"Do you have integration tests?",
"Do you create a contract.md before you deploy sub-agents?",
"Do you have contract tests to catch drift between front-end and back-end?",
"Do you have a catalog.yaml to standardize all boundary enums?",
"Have you seen the test fail?",
"Is this class single-responsibility?",
"Does this depend on abstractions?",
"Open for extension, closed for modification?",
"Is Liskov preserved here?",
"Are your interfaces segregated?",
"Is there a code smell here?",
"Can you extract a method?",
"Are you eliminating duplication?",
"Time to refactor?",
"Quick hack or permanent fix?",
"Have you logged the tech debt?",
"Is this a leaky abstraction?",
"Are your layer dependencies correct?",
"Does the domain logic live in the domain?",
"Are your bounded contexts explicit?",
"Is your ubiquitous language consistent?",
"Did you pin your dependencies?",
"Are builds reproducible?",
"Is your container image lean?",
"Are your logs structured?",
"Did you set meaningful alerts?",
"Could this error go unnoticed?",
"Is your code self-documenting?",
"Did you update the changelog?",
"Is the PR description clear?",
"Could you pair on this?",
"Don't repeat yourself",
"Make it work, make it right, make it fast",
"Is this function doing too much?",
"Would you approve this in code review?",
"Are you testing behavior, not implementation?",
"Is this the right level of abstraction?",
"Premature optimization?",
"Is this a command or a query? Not both.",
"Are exceptions enriched with context?",
"Never return null when you can return empty",
"Is shared mutable state minimized?",
"Does this follow the principle of least surprise?",
"Tracer bullet: does it hit the target?",
"Are you programming by coincidence?",
"Refactor commits separate from feature commits?"
```

</details>


### Victorian / Steampunk (11)

| Verb |
|------|
| Haberdashing |
| Tinkering with clockwork |
| Adjusting my monocle |
| Sailing the airship |
| Turning gears |
| Turning cogwheels |
| Polishing brass |
| Tipping my top hat |
| Hissing steam |
| Adjusting my goggles |
| Winding the automaton |

<details>
<summary>Copy as list</summary>

```
"Haberdashing",
"Tinkering with clockwork",
"Adjusting my monocle",
"Sailing the airship",
"Turning gears",
"Turning cogwheels",
"Polishing brass",
"Tipping my top hat",
"Hissing steam",
"Adjusting my goggles",
"Winding the automaton"
```

</details>


### Viking / Norse (11)

| Verb |
|------|
| Pillaging |
| Berserking |
| Answering Valhalla's call |
| Rowing the longship |
| Carving runes |
| Forming a shield wall |
| Toasting in the mead hall |
| Telling sagas |
| Throwing axes |
| Prepping for Ragnarok |
| Sailing the fjords |

<details>
<summary>Copy as list</summary>

```
"Pillaging",
"Berserking",
"Answering Valhalla's call",
"Rowing the longship",
"Carving runes",
"Forming a shield wall",
"Toasting in the mead hall",
"Telling sagas",
"Throwing axes",
"Prepping for Ragnarok",
"Sailing the fjords"
```

</details>


### Volcanic (11)

| Verb |
|------|
| Erupting |
| Lava-flowing |
| Magma rising |
| Ash cloud billowing |
| Pyroclastic surging |
| Caldera-collapsing |
| Pumice-floating |
| Fumarole-smoking |
| Tephra-raining |
| Burying Pompeii |
| Basalt-cooling |

<details>
<summary>Copy as list</summary>

```
"Erupting",
"Lava-flowing",
"Magma rising",
"Ash cloud billowing",
"Pyroclastic surging",
"Caldera-collapsing",
"Pumice-floating",
"Fumarole-smoking",
"Tephra-raining",
"Burying Pompeii",
"Basalt-cooling"
```

</details>


### Weather / Storms (11)

| Verb |
|------|
| Raging like a monsoon |
| Twisting like a tornado |
| Striking like lightning |
| Rumbling like thunder |
| Sitting in the hurricane's eye |
| Spinning like a cyclone |
| Pelting hail |
| Arching a rainbow |
| Rolling in like fog |
| Downpouring |
| Watching the barometer |

<details>
<summary>Copy as list</summary>

```
"Raging like a monsoon",
"Twisting like a tornado",
"Striking like lightning",
"Rumbling like thunder",
"Sitting in the hurricane's eye",
"Spinning like a cyclone",
"Pelting hail",
"Arching a rainbow",
"Rolling in like fog",
"Downpouring",
"Watching the barometer"
```

</details>


### Whimsical (20)

| Verb |
|------|
| Giggling |
| Daydreaming |
| Whimsy whirling |
| Twinkling |
| Bouncing |
| Hopscotching |
| Whistling |
| Fiddlesticking |
| Gibbering |
| Whiffling |
| Bumbling |
| Swooning |
| Glimmering |
| Sparkling |
| Jesting |
| Doodad fiddling |
| Stargazing |
| Galumphing |
| Bamboozling |
| Disco ball grooving |

<details>
<summary>Copy as list</summary>

```
"Giggling",
"Daydreaming",
"Whimsy whirling",
"Twinkling",
"Bouncing",
"Hopscotching",
"Whistling",
"Fiddlesticking",
"Gibbering",
"Whiffling",
"Bumbling",
"Swooning",
"Glimmering",
"Sparkling",
"Jesting",
"Doodad fiddling",
"Stargazing",
"Galumphing",
"Bamboozling",
"Disco ball grooving"
```

</details>


### Wild West / Cowboy (11)

| Verb |
|------|
| Lassoing |
| Rolling like a tumbleweed |
| Facing a showdown |
| Quick-drawing |
| Swinging through the saloon doors |
| Rushing for gold |
| Driving cattle |
| Jingling spurs |
| Nailing up a wanted poster |
| Telling campfire stories |
| Spinning the revolver |

<details>
<summary>Copy as list</summary>

```
"Lassoing",
"Rolling like a tumbleweed",
"Facing a showdown",
"Quick-drawing",
"Swinging through the saloon doors",
"Rushing for gold",
"Driving cattle",
"Jingling spurs",
"Nailing up a wanted poster",
"Telling campfire stories",
"Spinning the revolver"
```

</details>


### Wine / Sommelier (10)

| Verb |
|------|
| Decanting |
| Corking |
| Aerating |
| Barrel-aging |
| Selecting a vintage |
| Sniffing the bouquet |
| Stocking the cellar |
| Softening tannins |
| Tasting the terroir |
| Uncorking |

<details>
<summary>Copy as list</summary>

```
"Decanting",
"Corking",
"Aerating",
"Barrel-aging",
"Selecting a vintage",
"Sniffing the bouquet",
"Stocking the cellar",
"Softening tannins",
"Tasting the terroir",
"Uncorking"
```

</details>


### YouTube (51)

| Verb |
|------|
| Skipping the intro |
| Buffering at 360p |
| Rewinding ten seconds |
| Smashing the like button |
| Hitting the bell |
| Subscribing for more |
| Skipping the sponsor |
| Trusting SponsorBlock |
| Enduring the NordVPN read |
| Surviving the Raid ad |
| Waiting to skip the ad |
| Enduring unskippable ads |
| Watching at 2x |
| Scrubbing the timeline |
| Disabling autoplay |
| Looping for ten hours |
| Chasing recommendations |
| Bingeing video essays |
| Following outdated tutorials |
| Missing the one step |
| Copying terminal commands |
| Checking the description |
| Linking down below |
| Jumping between chapters |
| Adding chapter markers |
| Hoarding Watch Later |
| Reading the pinned comment |
| Leaving a timestamp |
| Commenting first |
| Asking who's watching in 2026 |
| Thanking the real MVP |
| Rickrolling |
| Gasping at thumbnails |
| Posing for the thumbnail |
| Drawing red arrows |
| Adding (GONE WRONG) |
| Feeding the algorithm |
| Appealing demonetization |
| Swiping through Shorts |
| Awaiting the Premiere |
| Flooding live chat |
| Posting to the community tab |
| Studying to lo-fi |
| Welcoming viewers back |
| Getting right into it |
| Opening mystery boxes |
| Reacting dramatically |
| Chewing near the microphone |
| Filming the apology video |
| Sighing deeply |
| Checking the analytics |

<details>
<summary>Copy as list</summary>

```
"Skipping the intro",
"Buffering at 360p",
"Rewinding ten seconds",
"Smashing the like button",
"Hitting the bell",
"Subscribing for more",
"Skipping the sponsor",
"Trusting SponsorBlock",
"Enduring the NordVPN read",
"Surviving the Raid ad",
"Waiting to skip the ad",
"Enduring unskippable ads",
"Watching at 2x",
"Scrubbing the timeline",
"Disabling autoplay",
"Looping for ten hours",
"Chasing recommendations",
"Bingeing video essays",
"Following outdated tutorials",
"Missing the one step",
"Copying terminal commands",
"Checking the description",
"Linking down below",
"Jumping between chapters",
"Adding chapter markers",
"Hoarding Watch Later",
"Reading the pinned comment",
"Leaving a timestamp",
"Commenting first",
"Asking who's watching in 2026",
"Thanking the real MVP",
"Rickrolling",
"Gasping at thumbnails",
"Posing for the thumbnail",
"Drawing red arrows",
"Adding (GONE WRONG)",
"Feeding the algorithm",
"Appealing demonetization",
"Swiping through Shorts",
"Awaiting the Premiere",
"Flooding live chat",
"Posting to the community tab",
"Studying to lo-fi",
"Welcoming viewers back",
"Getting right into it",
"Opening mystery boxes",
"Reacting dramatically",
"Chewing near the microphone",
"Filming the apology video",
"Sighing deeply",
"Checking the analytics"
```

</details>


### YouTube Phrases (78)

But first, a word from our sponsor — for when Claude is following a 2013 tutorial that somehow still works.

| Verb |
|------|
| Skipping the sponsor segment with surgical precision |
| Following a 2013 tutorial that somehow still works |
| Waiting for the Skip Ad button like it owes rent |
| Waiting five seconds for the Skip Ad button to achieve enlightenment |
| Enduring two unskippable ads before the actual content starts |
| Enduring an unskippable ad longer than the requested video |
| Rewinding ten seconds after missing the only important sentence |
| Watching at 2x and still somehow behind |
| Watching at 2x because normal conversation has become intolerable |
| Saving another essential tutorial to a 900-video Watch Later playlist |
| Trusting SponsorBlock more than the creator |
| Letting SponsorBlock detect the exact moment the enthusiasm becomes contractual |
| Transitioning seamlessly into a word from today's sponsor |
| Securing the code behind NordVPN before crossing the border |
| Surviving a NordVPN segment in the wild |
| Installing Raid: Shadow Legends while the tests run |
| Drafting legendary champions for a shockingly popular mobile RPG |
| Building a beautiful Squarespace site without touching CSS |
| Scrolling the recommended sidebar into another dimension |
| Following the recommended sidebar from debugging tips to medieval plumbing |
| Letting the algorithm serve one more "related" video |
| Begging the algorithmic overlords for a sliver of organic reach |
| Waiting for the algorithm to recommend the code to the correct demographic |
| Checking whether anyone else is watching in 2026 |
| Asking who's still watching this compile in 2026 |
| Reading the pinned comment with all the corrections, updates, and regrets |
| Pinning the comment that actually helped |
| Dropping a timestamp so future viewers suffer less |
| Finding the real MVP who posted a timestamp for the useful part |
| Finding the one tutorial comment that fixed everything |
| Racing to comment "first" beneath a six-year-old upload |
| Typing "first" before the video even finishes buffering |
| Investigating a shocked face, three red arrows, and absolutely no context |
| Adding a red circle and a shocked face to the thumbnail |
| Appending "(GONE WRONG)" to the title of a routine bug fix |
| Looping the same twelve seconds for ten relaxing hours |
| Creating a ten-hour loop of the successful build chime |
| Discovering the tutorial skipped the one step causing the error |
| Hearing "and that's it!" while seventeen errors remain |
| Ending a chaotic deployment with a cheerful "and that's it!" |
| Rickrolling the next autoplay without remorse |
| Trusting a documentation link and receiving Rick Astley instead |
| Buffering at 360p during the important part |
| Buffering at 360p on a connection that could download the entire repo |
| Waiting for the Premiere countdown to reveal another countdown |
| Watching a Premiere while live chat moves at light speed |
| Watching live chat answer every question with increasingly confident guesses |
| Opening a community post that is just a poll |
| Voting on a community poll before reading any of the options |
| Compiling to lo-fi beats while the animated window rains forever |
| Saying "What's up, guys?" before addressing a production outage |
| Welcoming everyone back to the channel after a four-second absence |
| Welcoming everyone back after a brief unannounced hiatus |
| Recording an apology video beside a carefully positioned houseplant |
| Starting the apology video with a deeply exaggerated sigh |
| Watching a 3am video essay about a defunct theme park |
| Starting a three-hour video essay at 3am like a responsible adult |
| Swiping Shorts until the algorithm gets weird |
| Compressing the entire explanation into a seven-second Short |
| Reacting to a reaction video reacting to the original reaction |
| Unboxing something that needed no unboxing |
| Opening a mystery box that contains three dongles and a sponsored cable |
| Noticing the chapters only after the video ends |
| Adding chapters so everyone can skip straight to the bug |
| Checking the description for a link that was never added |
| Putting the critical dependency link somewhere in the description |
| Skipping the intro with practiced muscle memory |
| Watching someone eat for twenty minutes, respectfully |
| Letting the mukbang microphone capture every byte |
| Smashing that like button and aggressively ringing the bell |
| Waiting for the bell icon to mean something again |
| Getting instantly demonetized by an unpredictable algorithm update |
| Appealing demonetization for excessive use of semicolons |
| Saying "Let's get into it" after a seven-minute introduction |
| Checking the upload date before trusting the tutorial |
| Reading the comments to find which version this actually works on |
| Hearing "this video is sponsored by" right before the solution |
| Asking "what's the name of this song?" under the lo-fi stream |

<details>
<summary>Copy as list</summary>

```
"Skipping the sponsor segment with surgical precision",
"Following a 2013 tutorial that somehow still works",
"Waiting for the Skip Ad button like it owes rent",
"Waiting five seconds for the Skip Ad button to achieve enlightenment",
"Enduring two unskippable ads before the actual content starts",
"Enduring an unskippable ad longer than the requested video",
"Rewinding ten seconds after missing the only important sentence",
"Watching at 2x and still somehow behind",
"Watching at 2x because normal conversation has become intolerable",
"Saving another essential tutorial to a 900-video Watch Later playlist",
"Trusting SponsorBlock more than the creator",
"Letting SponsorBlock detect the exact moment the enthusiasm becomes contractual",
"Transitioning seamlessly into a word from today's sponsor",
"Securing the code behind NordVPN before crossing the border",
"Surviving a NordVPN segment in the wild",
"Installing Raid: Shadow Legends while the tests run",
"Drafting legendary champions for a shockingly popular mobile RPG",
"Building a beautiful Squarespace site without touching CSS",
"Scrolling the recommended sidebar into another dimension",
"Following the recommended sidebar from debugging tips to medieval plumbing",
"Letting the algorithm serve one more \"related\" video",
"Begging the algorithmic overlords for a sliver of organic reach",
"Waiting for the algorithm to recommend the code to the correct demographic",
"Checking whether anyone else is watching in 2026",
"Asking who's still watching this compile in 2026",
"Reading the pinned comment with all the corrections, updates, and regrets",
"Pinning the comment that actually helped",
"Dropping a timestamp so future viewers suffer less",
"Finding the real MVP who posted a timestamp for the useful part",
"Finding the one tutorial comment that fixed everything",
"Racing to comment \"first\" beneath a six-year-old upload",
"Typing \"first\" before the video even finishes buffering",
"Investigating a shocked face, three red arrows, and absolutely no context",
"Adding a red circle and a shocked face to the thumbnail",
"Appending \"(GONE WRONG)\" to the title of a routine bug fix",
"Looping the same twelve seconds for ten relaxing hours",
"Creating a ten-hour loop of the successful build chime",
"Discovering the tutorial skipped the one step causing the error",
"Hearing \"and that's it!\" while seventeen errors remain",
"Ending a chaotic deployment with a cheerful \"and that's it!\"",
"Rickrolling the next autoplay without remorse",
"Trusting a documentation link and receiving Rick Astley instead",
"Buffering at 360p during the important part",
"Buffering at 360p on a connection that could download the entire repo",
"Waiting for the Premiere countdown to reveal another countdown",
"Watching a Premiere while live chat moves at light speed",
"Watching live chat answer every question with increasingly confident guesses",
"Opening a community post that is just a poll",
"Voting on a community poll before reading any of the options",
"Compiling to lo-fi beats while the animated window rains forever",
"Saying \"What's up, guys?\" before addressing a production outage",
"Welcoming everyone back to the channel after a four-second absence",
"Welcoming everyone back after a brief unannounced hiatus",
"Recording an apology video beside a carefully positioned houseplant",
"Starting the apology video with a deeply exaggerated sigh",
"Watching a 3am video essay about a defunct theme park",
"Starting a three-hour video essay at 3am like a responsible adult",
"Swiping Shorts until the algorithm gets weird",
"Compressing the entire explanation into a seven-second Short",
"Reacting to a reaction video reacting to the original reaction",
"Unboxing something that needed no unboxing",
"Opening a mystery box that contains three dongles and a sponsored cable",
"Noticing the chapters only after the video ends",
"Adding chapters so everyone can skip straight to the bug",
"Checking the description for a link that was never added",
"Putting the critical dependency link somewhere in the description",
"Skipping the intro with practiced muscle memory",
"Watching someone eat for twenty minutes, respectfully",
"Letting the mukbang microphone capture every byte",
"Smashing that like button and aggressively ringing the bell",
"Waiting for the bell icon to mean something again",
"Getting instantly demonetized by an unpredictable algorithm update",
"Appealing demonetization for excessive use of semicolons",
"Saying \"Let's get into it\" after a seven-minute introduction",
"Checking the upload date before trusting the tutorial",
"Reading the comments to find which version this actually works on",
"Hearing \"this video is sponsored by\" right before the solution",
"Asking \"what's the name of this song?\" under the lo-fi stream"
```

</details>
