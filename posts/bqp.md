---
title: BQP and the Rumor Mill
published_at: 2026-11-29T14:43:00.000Z
tags: prose,bqp
---

About a week ago, in the wake of Riemann Hypothesis hype, someone posted about AI + cryptography [rumors on LessWrong](https://www.lesswrong.com/posts/hNsPFqdYtjKguaSmv/what-if-the-rsa-rumors-are-true). The next day was a blog comment, and now this rumor is oozing out into conventional tech media. The latest development is the appearance of CIRG.org, which is either announcing itself as an academic group or evidence that a crypto announcement is coming?

Unfortunately there is no consensus on what the rumor is even about? We don't know enough about the AI labs to know when and how leaks happen. The Riemann Hypothesis seems to have been locked down up until the informal announcement, but it didn't break any live cryptography protocols so it was easier to release. Anthropic and Google employees have also posted factoring work which didn't hint at a more advanced breakthrough (https://saweis.net/posts/rsa-896.html , https://www.anthropic.com/research/discovering-cryptographic-weaknesses , https://github.com/google-research/google-research/tree/master/cogentic_research_papers/integer_factorization ).

AI haters and doubters collected early criticisms of the Riemann Hypothesis proof. Aside from philosophical/ontological questions of an incomprehensible proof, some have found advanced objections such as the flaws discovered in Lean this summer. But at this point it seems legit, and mathematicians aren't the ones leading this pushback. From this world I see reasonable pushback on who is willing to pass on unfounded rumors, but for some it's a conspiracy to rescue Anthropic stock and the future value of OpenAI. For example they 'revealed' that Scott Aaronson worked for OpenAI before. At some point I'm seeing that these subreddits are illiterate in both finance and tech.

The LessWrong post gives us two rumors: that RSA is weakened, and that lattices (leading candidate for post-quantum cryptography) are flawed in some way. More recently I am seeing the second rumor evolve into P = BQP, meaning that the class of problems which benefit from quantum computing, also have classical polynomial-time  algorithms. <br/>
This doesn't necessarily make all cryptography easy - if the problem is strictly RSA we can prefer other existing systems, if the new algorithms do not scale practically (a so-called [galactic algorithm](https://en.wikipedia.org/wiki/Galactic_algorithm)) then we have less reason to give up on RSA, quantum computers, or PQC.

If the rumors are based on a new breakthrough, perhaps a hint is that the lab(s) have not announced it? In response to [breaking the Exponential Time Hypothesis](https://openai.com/index/building-scientific-understanding-with-academic-communities/) a month ago, OpenAI engaged with experts on the problem, started organizing a special conference, and donated to the Simons Foundation. This gives me a few possible interpretations:

- The 'nothing' option, straightforward.
- The 'simple' option, is that RSA has issues where they are thinking about what tech infrastructure can't switch to a non-RSA algorithm or larger keys. When I first got into TLS certificates I remember that a company wanted to keep issuing SHA-1 certificates to keep their ATMs online, so I assume there are IoT devices and web server defaults where this is a problem.
- The 'partial' option would be that there is a proof, but it's currently missing a speedy algorithm. This would make the AI corps reluctant to announce impractical or imcomplete work, especially if they think bad actors could continue and get a better algorithm.
- The 'jagged' option would be finding P = BQP with a usable algorithm. This would compel cryptographers to abandon RSA and ECC, and jump over to lattice cryptography ahead of schedule. We need to work on some finer details of cryptography. But more significantly, it could be a nuclear winter for the quantum computing industry.
- The 'revolutionary' option would be multiple finds weakening RSA, ECC, lattices, maybe Signal. Whether the US labs release this result or not, they understand there's a ticking clock before it's discovered by others. We then need AI's help on new cryptography, then deprecating any existing keys and installing new libraries on every device in the world. This will energize AI doomers and be difficult to convince skeptics.
- The 'apocalyptic' option would be a discovery that any public-key/asymmetric cryptography will have an efficient algorithm to unravel it. I don't know what you do about this to keep the internet normal and usable over the next 5-10 years. Maybe everyone needs a VPN node type thing which keeps up-to-date with key exchanges and systems and they have an app on your phone which helps encrypt your conversations with them.

<br/>
<br/>
<br/>
