

These two files simulated a data driven model of the Superior Colliculus. 

We model this network as a Locally Connected Random Network (LCRN) with Excitatory and Inhibitory spiking neurons. 

There are 12800 neuron. 6400 Exc. and 6400 Inh.
Neurons are arranged on a uniform grid. 
Neurons are connected in a distance dependent manner. 
Connection probability decreases in a Gaussian fashion. 
The square grid is folded to form a torus to ensure that all neurons have same number of inputs and there are no boundary effects.

Neurons are driven by Poisson input. 
Input corresponding to the stimulus is also provided as additional Poisson input to selected neurons

File names carry the weight information used. 
Membrane potential and synaptic conductances are recorded in one file and spike in a separate
Both types of file have same initial prefix.


The code runs with NEST 3.4

sc_surround_supression_main.py -- This simulates the effect of local connections. Here we can show that Exc to Exc is the most important descriptor, of course this effect is mediated by Exc to Inh and Inh to Exc connections. 
 sc_surround_supression_weak_ee_compensate.py -- Here we can change Exc to Exc recurrent and corresponding synaptic weight to see the effect of connectivity and synaptic stength

