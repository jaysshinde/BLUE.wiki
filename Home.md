# Welcome to the BLUE wiki!

***

To prevent increasing packet loss rates, algorithms like RED were developed. Although active queue management techniques can potentially reduce packet loss, the paper showed that these current techniques aren't very effective. These queue management algorithms use queue length as indicator for congestion. BLUE is a new algorithm that works fundamentally different. BLUE uses packet loss and link idle events to manage congestion.

***

BLUE algorithm:

`Upon packet loss (or Qlen > L) event:`
    `if ( (now - last update) > freeze time ) then`
         `pm = pm + d1`
         `last update = now`
`Upon link idle event:`
    `if ( (now - last update) > freeze time ) then`
         `pm = pm - d2`
         `last update = now`