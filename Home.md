Welcome to the code wiki!

I'm using this to store code that will work in Integral once I publish it:

### [Clearing the most significant bit from an integer](https://codegolf.stackexchange.com/q/148049/61563)

    b2kb10

Explanation:

    b2      read integer, convert to base 2
      k     knock the first number off
       b10  convert to base 10

Alternate version using Integral+OEIS:

    [A53645]

Explanation:

    [A53645]    integer input, push A053645[input]

I'm actually not sure about this syntax. It might be `` `A53645` `` or `'A53645'`.