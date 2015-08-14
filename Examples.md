# Examples

Some sample output from some of the examples in the Toolbox.

## Genetics
### Example 1 -- A "traditional" style genetic algorithm (one that can learn a specific task)

This is an example based on the tutorial here: http://www.ai-junkie.com/ga/intro/gat1.html

    $ ./example
    Please enter the flock size.  This represents the number of organisms that
    will be used to search for a solution to this problem.  A healthy place to
    start is a flock size of 100 looking for a target number of 42.
    Flock size: 100
    Flock size set to: 100
    Please enter a target number: 42
    Searching for a solution with an answer of 42...
    Solution found!  (294 generations)
    Genome: MathBot
        Allele 0: 6
        Allele 1: 5
        Allele 2: 1
        Allele 3: *
        Allele 4:  
        Allele 5: 7
        Allele 6: 4
        Allele 7: /
        Allele 8: *
        ----------
        Allele 0: 6
        Allele 1: 5
        Allele 2: 1
        Allele 3: *
        Allele 4:  
        Allele 5: 7
        Allele 6: 4
        Allele 7: /
        Allele 8: *
    Phenotype: MathBot
      Allele 0: 6
      Allele 1: 5
      Allele 2: 1
      Allele 3: *
      Allele 4:  
      Allele 5: 7
      Allele 6: 4
      Allele 7: /
      Allele 8: *
        Formula:     6 * 7 
        Total value: 42



### Example 2 -- A "non-traditional" genetic algorithm that more closely mimics real life

This example is intended to show how this library was originally built to be used; as a procedural generation style genetic algorithm (for creating video game NPCs, etc.)

    ------------------------------------------------------------
    Genome: Adam
      Physical Traits:
        Dominance: 100  Gender: 
          Height:      1.65
          Weight:      75
        Dominance: 80  Gender: 
          Height:      1.45
          Weight:      65
      Behavioral Traits:
        Dominance: 100  Gender: 
          Helpful:     1
          Aggressive:  1
        Dominance: 75  Gender: 
          Helpful:     0
          Aggressive:  0
      Sex-Linked Traits:
        Dominance: 100  Gender: X
          Hemophilia:  A
        Dominance: 60  Gender: Y
          Hair Length: Bald
          Color Blind: 1
    ------------------------------------------------------------
    Genome: Eve
      Physical Traits:
        Dominance: 90  Gender: 
          Height:      1.6
          Weight:      63
        Dominance: 0  Gender: 
          Height:      1.85
          Weight:      80
      Behavioral Traits:
        Dominance: 85  Gender: 
          Helpful:     1
          Aggressive:  0
        Dominance: 65  Gender: 
          Helpful:     0
          Aggressive:  0
      Sex-Linked Traits:
        Dominance: 120  Gender: X
          Hemophilia:  -
        Dominance: 60  Gender: X
          Hemophilia:  -
    ------------------------------------------------------------
    Mutating char (factor: 1)
    Mutating bool (factor: 1)
     -- Before: 1
     -- After: 0
    ------------------------------------------------------------
    Genome: Adam Gamete
      Physical Traits:
        Dominance: 80  Gender: 
          Height:      1.45
          Weight:      65
      Behavioral Traits:
        Dominance: 100  Gender: 
          Helpful:     0
          Aggressive:  1
      Sex-Linked Traits:
        Dominance: 100  Gender: X
          Hemophilia:  A
    ------------------------------------------------------------
    Genome: Eve Gamete
      Physical Traits:
        Dominance: 90  Gender: 
          Height:      1.6
          Weight:      63
      Behavioral Traits:
        Dominance: 85  Gender: 
          Helpful:     1
          Aggressive:  0
      Sex-Linked Traits:
        Dominance: 120  Gender: X
          Hemophilia:  -
    ------------------------------------------------------------
    Genome: Embryo
      Physical Traits:
        Dominance: 90  Gender: 
          Height:      1.6
          Weight:      63
        Dominance: 80  Gender: 
          Height:      1.45
          Weight:      65
      Behavioral Traits:
        Dominance: 85  Gender: 
          Helpful:     1
          Aggressive:  0
        Dominance: 100  Gender: 
          Helpful:     0
          Aggressive:  1
      Sex-Linked Traits:
        Dominance: 120  Gender: X
          Hemophilia:  -
        Dominance: 100  Gender: X
          Hemophilia:  A
    ------------------------------------------------------------
    Genome: Offspring
      Physical Traits:
        Dominance: 90  Gender: 
          Height:      1.6
          Weight:      63
        Dominance: 80  Gender: 
          Height:      1.45
          Weight:      65
      Behavioral Traits:
        Dominance: 85  Gender: 
          Helpful:     1
          Aggressive:  0
        Dominance: 100  Gender: 
          Helpful:     0
          Aggressive:  1
      Sex-Linked Traits:
        Dominance: 120  Gender: X
          Hemophilia:  -
        Dominance: 100  Gender: X
          Hemophilia:  A
    ------------------------------------------------------------


## NeuralNetwork

### Example 1 -- XOR (The "Hello World!" of Neural Networks)

    $ ./example
    ---------------------------------------
     XOR
    ---------------------------------------
      The initial XOR network state:
      ---------------------------------------
      -- Bias: 0xe91d10
      -- Inputs --
        Neuron: Input 1
          Value: 0  (Prev: 0)
          Dendrites (0):
          Axons (2):
            0xe91fc0, 0xe920f0
        Neuron: Input 2
          Value: 0  (Prev: 0)
          Dendrites (0):
          Axons (2):
            0xe91fc0, 0xe920f0
      -- Hidden Layers --
        -- Hidden 1 --
          Neuron: 0xe91fc0
            Value: 0  (Prev: 0)
            Dendrites (3):
              0xe91d10 (0.550791), Input 1 (0.332874), Input 2 (-0.301117)
            Axons (1):
              Output
          Neuron: 0xe920f0
            Value: 0  (Prev: 0)
            Dendrites (3):
              0xe91d10 (-0.325125), Input 1 (-0.381734), Input 2 (0.122594)
            Axons (1):
              Output
      -- Outputs --
        Neuron: Output
          Value: 0  (Prev: 0)
          Dendrites (3):
            0xe91d10 (-0.560627), 0xe91fc0 (0.64016), 0xe920f0 (0.117797)
          Axons (0):
      ---------------------------------------
      Training XOR dataset... (ON: 0.999, OFF: 0.001)
      * XOR dataset learned.  (Cycles: 11388, Error: 0.000999949)
      The trained XOR network state:
      ---------------------------------------
      -- Bias: 0xe91d10
      -- Inputs --
        Neuron: Input 1
          Value: 0.999  (Prev: 0.999)
          Dendrites (0):
          Axons (2):
            0xe91fc0, 0xe920f0
        Neuron: Input 2
          Value: 0.999  (Prev: 0.999)
          Dendrites (0):
          Axons (2):
            0xe91fc0, 0xe920f0
      -- Hidden Layers --
        -- Hidden 1 --
          Neuron: 0xe91fc0
            Value: 0.0377688  (Prev: 0.000182691)
            Dendrites (3):
              0xe91d10 (-2.99393), Input 1 (5.38052), Input 2 (-5.62461)
            Axons (1):
              Output
          Neuron: 0xe920f0
            Value: 0.0304209  (Prev: 0.93284)
            Dendrites (3):
              0xe91d10 (-3.37935), Input 1 (-6.1051), Input 2 (6.02264)
            Axons (1):
              Output
      -- Outputs --
        Neuron: Output
          Value: 0.023081  (Prev: 0.977955)
          Dendrites (3):
            0xe91d10 (-4.34592), 0xe91fc0 (8.87445), 0xe920f0 (8.7225)
          Axons (0):
      ---------------------------------------
      Validating XOR dataset...
      * XOR dataset validated.  (Error: 0.000999949)
      Manual validation of XOR dataset (allows for visualization too):
      OFF, OFF: 0.0256973
       ON, OFF: 0.977564
      OFF,  ON: 0.977955
       ON,  ON: 0.023081
    ---------------------------------------

### Example 2 -- Another tutorial implementation

    ---------------------------------------
     http://mattmazur.com/2015/03/17/a-step-by-step-backpropagation-example/
    ---------------------------------------
      The initial network state:
      ---------------------------------------
      -- Bias: 0x1c0ad10
      -- Inputs --
        Neuron: 1
          Value: 0.05  (Prev: 0.05)
          Dendrites (0):
          Axons (2):
            0x1c0afc0, 0x1c0b0f0
        Neuron: 2
          Value: 0.1  (Prev: 0.1)
          Dendrites (0):
          Axons (2):
            0x1c0afc0, 0x1c0b0f0
      -- Hidden Layers --
        -- Hidden 1 --
          Neuron: 0x1c0afc0
            Value: 0  (Prev: 0)
            Dendrites (3):
              0x1c0ad10 (0.35), 1 (0.15), 2 (0.2)
            Axons (2):
              1, 2
          Neuron: 0x1c0b0f0
            Value: 0  (Prev: 0)
            Dendrites (3):
              0x1c0ad10 (0.35), 1 (0.25), 2 (0.3)
            Axons (2):
              1, 2
      -- Outputs --
        Neuron: 1
          Value: 0  (Prev: 0)
          Dendrites (3):
            0x1c0ad10 (0.6), 0x1c0afc0 (0.4), 0x1c0b0f0 (0.45)
          Axons (0):
        Neuron: 2
          Value: 0  (Prev: 0)
          Dendrites (3):
            0x1c0ad10 (0.6), 0x1c0afc0 (0.5), 0x1c0b0f0 (0.55)
          Axons (0):
      ---------------------------------------
    Out 1: 0.751365  Out 2: 0.772928
    Error 1: 0.274811  Error 2: 0.02356  Total Error: 0.298371
    ---------------------------------------
    