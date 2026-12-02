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

### This program did a very good job at identifying all the different places and organizations mentioned in this story, which was rather dense and not that relatable to a lot of people who'd potentially be reading it. The only thing I think that this missed was calling North Providence's building and zoning offives "town's" and not directly identifying it as NP's. This actually gives me a throwback to some of the stories in Maine, it's just too bogged down in language and doesn't provide enough substance for that I think. I think this would be beneficial for my news organization from the perspective of a wholesale avaluation of how biased its coverage is. If we look at people and entities and compare how often different ones are referenced, that can tell us about what we inherently cover more as an organization. 