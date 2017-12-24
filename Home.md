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

### [Alternating bit smearing](https://codegolf.stackexchange.com/q/151537/61563)

    Pn&/3_+p

Explanation:

    ip: P        stack: (empty)
    ip:  n       stack: (i, -i)
    ip:   &      stack: (i, -i, i&-i)
    ip:    /3    stack: (i, -i, i&-i, (i&-i)/3)
    ip:      _   stack: (i, -i, i&-i, (i&-i)/3, i)
    ip:       +  stack: (i, -i, i&-i, (i&-i)/3, i, (i&-i)/3+i)
    ip:        p stack: (...)
    No implicit output; last operation was a print.

Alternate, shorter, less complicated version:

    ddn&/3+

Explanation:

    ip: d        stack: (i, i)
    ip:  d       stack: (i, i, i)
    ip:   n      stack: (i, i, -i)
    ip:    &     stack: (i, i&-i)
    ip:     /3   stack: (i, (i&-i)/3)
    ip:       +  stack: (i+(i&-i)/3)
    (implicit output)