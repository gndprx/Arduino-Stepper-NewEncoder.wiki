You will most often find quadrature encoders used for MPG or manual pulse generators. These are step encoders that are cheap and easy to implement and the same dial can be found in many commercially available MPG pendants.

Typically connected to a 5v signal, the output is a 2 phase square wave (A and B phases) with an 1/4 offset that creates 4 possible states as the wheel is turned: 00, 10, 11, 01 for CW rotation and 00, 01, 11, 10 for CCW rotation. 

Using the wave output below you would read Left to Right for clockwise rotation and Right to Left for counter-clockwise rotation to generate each of the 4 states.

## Signal Output
<img src="https://user-images.githubusercontent.com/8764001/222147994-58a1b3f9-5a52-44f4-a8d6-bc03bf1c56e9.png" width="600" />

Image credit https://commons.wikimedia.org/w/index.php?curid=22725391

## Common 100 pulse per revolution encoder example
<img src="https://user-images.githubusercontent.com/8764001/222157565-a5aa0f12-4079-42d3-91a6-14a54b588dd2.png" width="200" />
