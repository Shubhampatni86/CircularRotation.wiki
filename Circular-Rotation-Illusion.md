A demonstration to display Circular view illusion. In one of prototype work I found there is no SDK support to rotate views as group in Clock direction. I give it my try.

**Audience:** Andorid application developer.


**Prerequisites:**
You should have a basic understanding of Android application development. A basic understanding of runtime play with view is a plus.


**What is expectation:** Views should be move in clock or anti-clock wise direction.


**Implementation requirement:**
1) Layout with required arrangement: This is design part, done from layout designing.

2) Some event to rotate view.: I used here Seek-Bar to read event values.

3) Find if going clock or anti-clock wise direction.: This is done using Seek Bar implementation.


**Code Instruction:**
1) A array of view is used to get runtime acess of display layout, name defined as 'viewArray'.

2) 'validViewArray' conatin information of required view that wanted to be highlight, rest mark as -1.

More Info: Mention in code implementation details.


**Final Result:**

![Circular Rotation](http://s17.postimg.org/zbqf2ke7z/Screen_Shot_2015_06_28_at_2_26_41_am.png)