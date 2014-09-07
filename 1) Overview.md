This repo contains MATLAB code for pre-processing SDPs using techniques described in the paper *Partial facial reduction: simplified, equivalent SDPs via approximations of the PSD cone* by Permenter and Parrilo.  

Given an SDP, the code searches for a lower dimensional face of the PSD cone containing the feasible set. If the search succeeds, the code reformulates the SDP explicitly over this face. This results in an SDP with "smaller" semidefinite constraints, i.e. if the original SDP contained a single nxn semidefinite constraint the reformulation will contain a single dxd constraint with d < n.

The search space for a face is controlled by a specified approximation of the PSD cone.   The better approximation, the larger the search space.  By specifying the approximation, the user trade offs pre-processing effort with potential problem simplifications. Approximations currently supported are non-negative diagonal matrices and  [diagonally-dominant](http://en.wikipedia.org/wiki/Diagonally_dominant_matrix) matrices, which reduce the search for a face to a linear program (LP).

 

## Installation
To install frlib, clone the latest version to your machine and run 'setup.m' from the MATLAB command prompt.  This script updates your MATLAB path and checks that a valid LP solver is installed. Manually save the updates to your path if you want frlib to remain installed for future MATLAB sessions.

## Using frlib option #1: YALMIP interface
Once installed, the easiest way to use frlib is via the parser YALMIP. 

## Using frlib option #2: direct interface

