# anyone have any advice on question 4, i’m confused on how to start off

> For Question 4, the best way to start is to break it down into smaller pieces.
> In part (a), don’t jump straight to the full calculation (You’ll overwhelm yourself quickly). Instead first list out all the components of the Enigma that contribute to the key space and ask yourself which of these are independent choices you need to multiply together.
> Once you have that you should move forward with the other parts. If there’s a specific part you dont understand, feel free to ask

# I have a question on 4c from the assignment. Do we assume that the rotor, plug board, and reflector settings are the same as in the example script in 4b? Or do we have to iterate over the entire key space? Thank you.

> For 4c, you should NOT try to brute force the entire Enigma key space. The challenge is to determine the initial rotor display position (machine.set_display(xxx)) for the given ciphertext–plaintext pair.
> That means you should assume the rotor order, plugboard, and reflector are the same as in the 4b example script, and only treat the starting display as the unknown.

# Why can’t we use Brute force analysis ?

> I guess you may mean brute force to the set-display only. Then you are fine. CA is trying to tell you do not do brute in general understanding, try all possible key in key space (including all others in addition to the set-display)

# for project 1 Question 4A, how do we figure out the number of choices for rotor steppings and reflector choices? I know it was discussed that 26^3 is the number for ring settings and initial position of rotors, but I can't find the rotor steppings and reflector choices in the lecture calculation slides. Thank you.

> For Problem 4A, the idea is to think carefully about which parts of the Enigma setup actually expand the key space and which ones are already determined once you’ve made a choice. You’re asked to include rotor wiring, ring settings, stepping, reflectors, plugboard, and initial positions but notice that not all of these behave in the same way. Some are fixed properties of the machine’s design while others are true configuration variables that the operator could set differently each day (as seen in the movie where they reset it daily).
> A good way to approach this is to list each factor, ask yourself “do I get to choose this, or is it already baked into the design once I’ve chosen the component?“, and then decide whether it should be multiplied into your key space.

# For question 2C, do we have to manually show our work for finding the keys (a,b), or do we have to also manually show the work for decrypting the entire ciphertext?

> You should manually show two things for 2c: first, how you derive the keys from the two given mappings by setting up the congruences and solving them.
> second, how you obtain and apply the decryption function to the intercepted ciphertext. You don’t need to write out every single character’s arithmetic if it’s repetitive show a few worked characters to demonstrate your method, then present the full recovered plaintext and a quick verification that your function maps the given pairs correctly.
> If you also script it, include the code/output in the notebook, but the key derivation must be shown by hand as requested.

# I have a question about problem 4a in assignment 1. Slide 36 from the week2 handout packet says, "Internal wiring of each rotor – 26! It does not change once wired." That makes sense for the first rotor. But wouldn't each rotor have one less choice than the previous rotor? So the second rotor has one less than the first, and the third rotor has one less than the second -- which is two fewer than the first rotor? Thank you.

> You’re thinking along the right lines about rotor choices. The 26 refers to the fixed internal wiring of a single rotor (thats how it permutes the alphabet), which doesn’t change once manufactured.
> We don’t actually rewire the rotors ourselves becase each rotor already has its wiring fixed. The only choice we make is which 3 rotors go into the machine, and in what order. That’s why we calculate the number of permutations of 3 from 5, instead of subtracting “one less” each time. The idea of “one less” would only apply if we were creating new wirings from scratch, which we’re not doing here.

# can you please confirm, for question 4 part c all we need to do is to determine the initial rotor display position that was used to encrypt the ciphertext "WVUVJCSQBFLEJGFNIZNIGYGOCWSUVNCIIIA" into the plaintext "ATTACKXATXXXXXXATXATLANTICXZXISLAND"as well as show our code and the output? Thank you, and sorry if this was already answered.
> For part 4c, your task is to keep the configuration from 4b and search over all possible three-letter rotor starting positions to find which one produces the given ciphertext from the provided plaintext. The write-up should include your code that tests each starting display, the output showing the match, and a brief explanation of your approach

# 