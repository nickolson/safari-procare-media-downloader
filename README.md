# safari-procare-media-downloader
Safari browser console script that can be run to download all the images and videos from a Procare (daycare) website

# Disclosure
This code is fully written by ChatGPT. Because of that, I wanted to make it available to anyone who might be looking for a solution to get photos and videos out of their child's Procare account. Generating this script required some back and forth with ChatGPT to provide the specific HTML elements plus some usability iterations. 

# Notice
This code is provided as-is. It worked as of late August 2026. No guarantees it will continue to work going forward and I have no intent to maintain this code. If you find it's not working, feel free to dump the code into an LLM and iterate on it. You can fork this repo and provide a pull request if you want but if not, no worries. 

# Instructions
On your Procare dashboard page click the Photos/Videos link (right hand side of the screenshot below). 

<img width="727" height="93" alt="Procare Screenshot" src="https://github.com/user-attachments/assets/a28421ae-7100-4fcb-a334-683bc13efcd9" />

Once you're on the Photos or Videos tab, open the Safari developer console (OPT + CMD + C). Copy this script and paste it into the line with the blinking caret at the bottom of the terminal. Hit ENTER and you'll be good to go. It'll prompt you for how many days back in time and then it'll start running and downloading everything. 

NB - if there are a lot of images and videos it might take some time.
