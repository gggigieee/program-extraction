# llm-archives

### Instructions

Click the "Use this template" button for this repository and choose "Create a new repository". You can give it the same name (llm-archives).

Once it's ready, go to [Groq](https://console.groq.com/keys) and follow the directions to get an API key. You'll need to login (or create an account if you don't have one).

Copy the API key value and then click on the Settings of your GitHub repository and click on "Secrets and variables" on the left side, then choose "Codespaces"

Click the green "New Repository Secret" button and paste your API Key into the "Secret" box, then put GROQ_API_KEY in the Name box above it. Click "Add Secret" and click on the name of the repository to return to the main page.

From there, click the green "Code" button and create a new Codespace in the Codespaces tab.

In the Terminal type the following: pip install requests groq beautifulsoup4 feedparser and hit enter.

Then type: python get_stories.py

You should see a file called maryland_matters_posts.json appear. Let's look at it. It contains some details of recent Maryland Matters stories.

Back in the Terminal, type: python entity_extraction.py and watch the output.


As usual, this is a very complicated and exhausted part when it comes to GitHub, when we have to do  the program ourself and actually have to think and firgue it out what we should do next. For the great part, I see that it pointed out artist names and city correctly. It identified pretty well the media is Hyperallergic news organization. Locations are identified as well. However, there is still a problem that sticks with me since we start assignment with Github. It is too complicated. WE had to go through like 30 steps to do an assignment, and easy to get lost. Maybe this is the point of this class and this type of assignment, but this is too exhausting for everytime have to go through it. I can tell that this thing will be very effective for my Hyperallergic idea - to use extracted information from the story or picture to lik with the search bar so readers can narrow down their field when they have interest. I am using bolt for creating the visualization of my project. I hope it will be easier way to do this than doing it everytime.