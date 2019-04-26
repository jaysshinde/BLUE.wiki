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
<p> All the links realted to the BLUE AQM <\p>
 <li> <a href="https://www.nsnam.org/docs/dce/manual/html/index.html">ns3 Manual</a> 
 <li><a href="http://delivery.acm.org/10.1145/590000/581869/01026008.pdf?ip=218.248.46.107&id=581869&acc=ACTIVE%20SERVICE&key=045416EF4DDA69D9%2E4A4590D5C9BCB165%2E4D4702B0C3E38B35%2E4D4702B0C3E38B35&__acm__=1553793326_f144610210e6e2ba6bf76a4c9031e981">BLUE: A new class of active queue management algorithms</a>
 <li><a href="https://www.icir.org/floyd/papers/early.twocolumn.pdf">Random early detection gateways for congestion 
<li><a href="https://github.com/Vivek-anand-jain/Implementation-of-BLUE-in-ns-3">BLUE AQM ns-3.25</a>
<P>
<h2><a href="https://github.com/darshanv6/tcp-veno-dce/wiki/Week-1">Week 1</a></h2>
<li> Understanding BLUE AQM Algorithm
<li> Understanding BLUE Implementation in ns-3.25
<li> Understanding changes Implementated in ns-3 dev W.R.T to old version


<h2><a href="https://github.com/darshanv6/tcp-veno-dce/wiki/Week-2">Week 2</a></h2>
<li> Implemented changes in blue-queue-disc.cc and blue-queue-disc.h files of ns-3.25 version to ns-3 dev version.
<li> Implemented changes in red-vs-blue.cc file of ns-3.25 version with reference to red-vs-ared.cc file. 
<li> Run the red-vs-blue.cc file to test the implemented changes by comparing the drops due to probability mark and queue_limit in both versions.
</P> 

<h2><a href="https://github.com/darshanv6/tcp-veno-dce/wiki/Week-3">Week 3</a></h2>
<li> Implemented changes in pfifo-vs-blue.cc file of ns-3.25 version with reference to pfifo-vs-red.cc file. 
<li> Run the pfifo-vs-blue.cc file to test the implemented changes by comparing the drops due to probability mark and queue_limit in both versions.
</P> 
<h2><a href="https://github.com/darshanv6/tcp-veno-dce/wiki/Week-4">Week 4</a></h2>
<li> Implemented changes in test-suit-blue.cc file of ns-3.25 version with reference to test-suit-red.cc file. 
<li> Run the test-suit-blue.cc file to test the implemented changes by comparing and passing the test cases due to probability mark and queue_limit in both versions.
</P> 
