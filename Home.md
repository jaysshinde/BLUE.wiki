<h1>Welcome to the Blue AQM wiki!</h1>
<h2>About Blue</h2> 
The increasing packet loss rates caused by an exponential increase in network traffic 
The IETF has been considering the deployment of active queue management techniques such as RED. 
While active queue management can potentially reduce packet loss rates in the Internet, 
we show that current techniques are ineffective in preventing high loss rates.

* The inherent problem with these queue management algorithms is that they use queue lengths 
  as the indicator of the severity of congestion. In light of this observation, a fundamentally different active queue management algorithm, called BLUE, is proposed, implemented, and evaluated. 

* BLUE uses packet loss and link idle events to manage congestion. Using both simulation and controlled 
  experiments, BLUE is shown to perform significantly better than RED, both in terms of packet loss rates
  and buffer size requirements in the network. 

* As an extension to BLUE, a novel technique based on Bloom filters is described for enforcing fairness among 
  a large number of flows. In particular, we propose and evaluate Stochastic Fair BLUE (SFB), a queue management algorithm which can identify and rate-limit nonresponsive flows using a very small amount of state information.
 <br>
<h2>Upgrade the existing BLUE code and validating it </h2>
Write about what kind upgrade and validation we are trying. <br>

<h2>Resources:</h2>
<p> Add all the related links here <\p>
 <li> <a href="https://www.nsnam.org/docs/dce/manual/html/index.html">ns3 Manual</a> 
<P>
<h2><a href="https://github.com/darshanv6/tcp-veno-dce/wiki/Week-1">Week 1</a></h2>
<li> Understanding BLUE AQM Algorithm
<li> Understanding BLUE Implementation in ns-3.25
<li> Understanding changes Implementated in ns-3.29 W.R.T to old version


<h2><a href="https://github.com/darshanv6/tcp-veno-dce/wiki/Week-1">Week 2</a></h2>
<li> Implementating changes in BLUE AQM which is in ns-3.25 version to current ns-3.29
<li> Implementating changes in old test files according to the newer version
<li> Testing the implemented changes 
</P> Comparing results with the older implementation of BLUE AQM

