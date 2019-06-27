# Tutorial
## Prerequisites
You need:
 - A Docker-Hub account
 - A Dropbox account
 - A Google account
 - A machine running Linux (any PC powerful enough for a web-browser will do)

Some knowledge about Linux also won't hurt!

### Getting the Dropbox token
The token is what imasubreddit uses to log into your Dropbox. 
It is more secure than giving out your password as it's randomly generated and you can revoke access of specific tokens at any time. 
Log into your Dropbox account. It is recommended not to use your personal one. 
Go to the [Dropbox app console](https://www.dropbox.com/developers/apps). 
Then just follow these steps:
 1. Create a new app. 
 2. Choose Dropbox API
 3. Give it access to your entire Dropbox
 4. Choose any name you want, any name can only be used once
 5. Click Create App
![screenshot](https://imgur.com/17GVSaD.png)
You'll find yourself on the settings page. 
Click enable additional users (This is not strictly necessary, but good practice)
Under "Generated access token" click on "generate". Refresh the page to generate another one.
Take note of this token, this is what gives my app access to your Dropbox to store its data. 

## Getting the data
### Docker runtime
For this step we'll need a docker runtime.
You can use any service or PC that is capable of running docker images. 
If you're running Linux, just install docker for your distro and open up a terminal. 
Another possibility is using a hosted service like Heroku or AWS. 
A quick and easy way is using a temporary sandbox environment like [play-with-docker](https://labs.play-with-docker.com/). If you're going for one of the other methods, you probably know what you're doing. For the sandbox, go to the website, log in with your docker account and click "start". Add a new instance with the button on the left and you got yourself a full on linux machine with docker installed running in the cloud. As it says, this VM is only for playing around. Using credentials is discouraged, another reason why I recommend a throw-away Dropbox account for this. Also it gets deleted once the countdown in the top-left corner reaches zero. Once you got a command-line and docker in front of you, move on to the next step. 
### Running the scraper. 
This one's easy. Tpye the following command in the command line and fill in your details. 
```sh
docker run -e REDDIT=yourreddit -e LIMIT=yourlimit -e DROPTOKEN=yourdropboxtoken -it paperbenni/reddit
```
#### Explanation
 - **REDDIT:** The subreddit you want to get the data from. Do **not** include the "r/"
 - **LIMIT:** The amount of comment-answer pairs you want to scrape. Higher limits obviously take longer, so make sure to keep track of the countdown when using play-with-docker. Also be aware that smaller subreddits might not have the specified amount of comments with answers. 
 - **DROPTOKEN:** The app will use this to upload the scraped data to your Dropbox. 

#### Example
```sh
docker run -e REDDIT=space -e LIMIT=10000 -e DROPTOKEN=_FoM9MfK1pAAAAAursAAAl-IylDPdYQQ0e3r-4N9M9NWA0oiJHDWssi6UdAlaKLaO -it paperbenni/reddit
```
## Filtering, combining and formatting the data
In this step we'll prepare the downloaded data for training the bot. 
Go into your Dropbox. You should see a bunch of folders if you ran my docker container on a few subreddits. Download them all to your hard drive. Next, put all of the data (it should be in txt format) you want your bot to use into a separate folder. You may combine multiple subreddits to get a "mixed" bot.  
Example:
![example](https://imgur.com/V59MDNz.png)
Then open up a bash shell. If you're on Linux that's what's running in your terminal by default. 
type
``sh
cd /path/to/your/reddit/data
``
(replace the path with the location of wherever your data is)
you can use tab-completion for path names
after that, copy-paste the following command:
```
source <(curl https://raw.githubusercontent.com/paperbenni/imasubreddit/master/utilities/unite.sh)
```
Depending on your available computing resources and your file size this is going to take a while. 
When it's done you should see a temp folder and a bunch of files next to it. 
![files](https://imgur.com/CWtVLkd.png)
## Training the bot
We'll be using Google Colab as a platform to train the bot. For this, sign into your Google account first. 
Then open up [this Colab-notebook](https://colab.research.google.com/github/paperbenni/imasubreddit/blob/master/chatbot.ipynb) and click the run button next to the one-liner. 
![screenshot](https://imgur.com/MK4DRYn.png)
A below the text should appear. Click it and it will prompt you for files to upload. Navigate to the folder with your reddit-data and select **all files** except train.txt and the temp-folder. 
They are now uploading and training should begin automatically. 
## Talking to the bot
After a while you should see an ngrok link appearing in the text output. Click on it and you'll be greeted by the familiar interface of vs-code, but running in your web browser, connected to a PC with a 4000$ graphics-card.  
**Keep both the tab with Colab and VS-Code open!**
You will have to wait a while before the bot is trained enough to be able to be talked to.
For talking to the bot, switch to the VS-Code tab in your browser and click terminal --> create new terminal.
You can resize the terminal in the bottom
Type imatalk and press enter to start the chatbot. 
You can now Type and phrase and see the chatbot's responses to it. Green means it's pretty sure a member of a subreddit would answer that, red means it knows it's not doing good. 
Pres Ctrl-C to exit out and type imatalk again to see talk to it again, but including the training-progress done till then. 
## Saving the bot
If you are happy with the state of your chatbot and would like to have a permanent copy of it, exit out of the talking-script and type imasave. Then switch back to the colab-tab and open the side bar. Click on "files" and you should see chatbot.zip. Right click on it and choose download. It will **not** use your default download-manager, instead you can see the progress on the circle next to the file-name. The size of a neural net may well be over a gigabyte, so you have to be patient. 
## Talking to a saved bot
To talk to a previously downloaded bot, unzip the bot and open [this](https://colab.research.google.com/github/paperbenni/colab/blob/master/code.ipynb) notebook. Click run and you should again see a button prompting you for files. This time choose the folder with the bot. After uploading the files you should again see a link appearing. Click it, open a terminal like before and type imatalk to talk to the bot.  