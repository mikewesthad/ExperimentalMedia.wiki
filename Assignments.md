#### Due Week 4
1.	Read Chapters 4, 5, 8 in Programming Interactivity
2.  Program an Arduino to blink the message `What hath God wrought` in American Morse Code on an LED.  Use one variable to control the length of the `dits` and and one variable to control the length of the `dahs`.  Do not "[hard code](http://en.wiktionary.org/wiki/hard_code)" any numbers in your program, except when assigning variables.
	- Place program in folder `ExperimentalMedia/people/YOUR_USERNAME/Week4/Arduino/MorseBasic`
3.  __Bonus__ Modify the Arduino program to encode any arbitrary string in morse code using the LED.
	- Place program in folder `ExperimentalMedia/people/YOUR_USERNAME/Week4/Arduino/MorseAdvanced`
4.  __Bonus__ Use the camera and openFrameworks to watch the LED, decipher the message and print it on the screen.
	- Place program in folder `ExperimentalMedia/people/YOUR_USERNAME/Week4/openFrameworks/MorseDecoder`
5.  Render [_Sol LeWitt’s 1971 Wall Drawing for the School of the MFA Boston_](http://galleristny.com/2012/10/here-are-the-instructions-for-sol-lewitts-1971-wall-drawing-for-the-school-of-the-mfa-boston/) in openFrameworks.  Save your output as a `.pdf`.  (hint: consider `ofGetWidth()`, `ofGetHeight()`, `ofRandom()`, `ofLine()`, `ofCircle()`, `examples/pdfExample`).
	- Place program in folder `ExperimentalMedia/people/YOUR_USERNAME/Week4/openFrameworks/SolLewitt1971`
	- Place `pdf` in folder `ExperimentalMedia/people/YOUR_USERNAME/Week4/openFrameworks/SolLewitt1971/bin/*.pdf`
6.	__Bonus__ Add the ability to generate a new (and different) rendering of the piece each time the spacebar is pressed.
	- Place program in folder `ExperimentalMedia/people/YOUR_USERNAME/Week4/openFrameworks/SolLewitt1971Advanced`
7.  Add all of your programs and output to your fork of our class repository and issue a pull request to me before class begins.
8.  Be able to answer the following questions without googling it:
	- What do `int`, `long`, `short` and `byte` have in common?  How are they different?
	- What do `float` and `double` have in common?  How are they different?
	- What does the `unsigned` mean when used with `int`, `long`, `short` and `byte`?
	- What is the function of the `void setup()` function in both openFrameworks and Arduino?
	- What is the function of the `void loop()` in Arduino and `void draw()` in openFrameworks?
	- What is a preprocessor?
	- What is a compiler?
	- What is a linker?
	- What is an IDE? 
	- What programming language forms the foundation of both Arduino and openFrameworks?  Who invented the language and when?
8.  Remember to work together!
9.  Bring your Arduino to class.

----
#### Due Week 3
1.	Command Line Tasks (hint: learn more about command options with `man` - e.g. `man ls`)
	- Download and save this [image](http://2.bp.blogspot.com/-eCCCdBG4TAM/UXOMfNo981I/AAAAAAAAIe0/MqACCbdjNtk/s320/best+puppies+picture34.jpg) file with `curl`.
	- Change the name of the image file above using `mv`.
	- Make a duplicate of the image file using `cp`.
	- List the contents of your home directory using the _long_ form.  Now do it using `~`.  Now do it printing each file's serial number.
	- Count the number of Presidential orders on the topic of "Fitness" in [this file](https://explore.data.gov/api/views/ps37-i6ce/rows.csv?accessType=DOWNLOAD) using `curl`, pipes `|`, `wc` and `grep`.  Do it all in a single line.  Confirm your answer using Excel or Google docs.
2.  Get familiar with Git / Github.  Check out this brief github [Bootcamp](https://help.github.com/categories/54/articles).
	- Set up git for your platform.  Instructions [here](https://help.github.com/articles/set-up-git).  While git will suggest that you "Forget the terminal. Download our native app instead.", please use the command-line version for this assignment, rather than the native app.  If you hate the command line version, you're free to use the native app after this! 
	- Fork our class repository (you may have already done this in class).
	- Clone your fork of our repository into `YOUR_OPEN_FRAMEWORKS_ROOT/ExperimentalMedia`
	- Create a folder called `YOUR_OPEN_FRAMEWORKS_ROOT/ExperimentalMedia/people/YOUR_USERNAME` (fill in the blanks appropriately)
	- Using `nano` on the command line, create a markdown file in your folder called `about.md` and add some information about yourself.  Try out some of the markdown formatting features.  Get a quick markdown tutorial [here](https://help.github.com/articles/github-flavored-markdown).
	- Add your new file to a change set (hint: use `git add`)
	- Commit your changes (hint: use `git commit -m "Your commit note here ...")
	- Push your commit(s) online to github (hint: use `git push origin`).
	- Once back on the github site, you should see your changes.  Issue a "Pull Request" for me to merge your changes into the main repository.
	- Work together on this!  Teach each other!  If you get stuck, open an issue and I'll jump in.
	- Bonus:  Once you see that other people's changes are showing up the the main class repository, "pull" those changes into your repository, so your repository stays synchronized with the main repository. (hint: `git pull upstream master`)
3.  Make sure you read chapter 6 from Programming Interactivity.
4.  Sign up for the [openFrameworks forum](forum.openframeworks.cc/index.php).  Browse around and see what people are up to.  Perhaps consider introducing yourself.
5.  If you are an IRC user, you can usually find other openFrameworks users [here](http://webchat.freenode.net/?channels=openframeworks&uio=MT1mYWxzZSY5PXRydWUmMTE9Mjk39).
6.  If you are a Twitter user, consider following [@openframeworks](https://twitter.com/openframeworks) and [@ofxaddons](https://twitter.com/ofxaddons).
7.  Using the tag [openFrameworks](https://vimeo.com/search?q=openframeworks) find at least openFrameworks works that you find particularly interesting.
8.  __Bring your Arduino to class for week 3.__

----
#### Due Week 2

1. Get Books!
	- Getting Started with Arduino, Second Edition, By Massimo Banzi
	    - _This is optional because Programming Interactivity covers most of it, but it’s a nice handly little guide if you want to drop an extra $5._
	- [Programming Interactivity](http://shop.oreilly.com/product/0636920021735.do), Joshua Noble
		- _This will be our main reference._
	- Note: Both books are available in DRM-free eBook/PDF form from http://oreilly.com/  Steep discounts (50%+) are available: http://www.google.com/?q=coupon+oreilly.com  
2. Read!
	- Ch. 1, 2 and 6 of Programming Interactivity
3. Install!
	- OpenFrameworks (0.8.0 for your platform) http://www.openframeworks.cc/download/
		- You will also need to install the IDE / Developer tools for your platform
		- OS X - Install XCode from the App Store
			- Note: This documentation is mostly wrong : http://www.openframeworks.cc/setup/xcode/.  Ignore it.
		- Windows - Install Visual Studio 2012 or Codeblocks
			- Note: This documentation is mostly right:  http://www.openframeworks.cc/setup/vs/  Do what it says!
		- Linux - Install Codeblocks and oF dependencies
			- Note: This documentation is mostly right: http://www.openframeworks.cc/setup/linux-codeblocks/ Do what it says.
	- Arduino (latest version) http://arduino.cc/en/Main/Software
	- Processing (latest version) http://processing.org/download/
		- Why?! We may occasionally cross-reference our oF work with Processing.
	- Fritzing (latest version) http://fritzing.org/download/
	- Git (follow the instructions for your platform here: http://git-scm.com/downloads)
4. Sign up!
	- Sign up for the blog! http://courses.christopherbaker.net/2013/Fall/ExperimentalMedia/wp-login.php?action=register
	- Sign up for http://github.com.  Just get a free account.
5. Get Equipment
	- Acquire an Arduino UNO or newer ( in reality older ones with the Atmega 328 or better will be fine).  Arduino UNOs are available in SAIC resale or in the vending machines.  You are welcome to get a newer Arduino (like a Due), but you probably won’t need it.  That said. the Leonardo is pretty rad since it can emulate USB devices like a keyboard.
6. Do it!
	- Attempt to get openFrameworks Examples running!
