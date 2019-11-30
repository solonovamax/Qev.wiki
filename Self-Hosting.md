# Self Hosting

Just an fyi:
I have basically negative clue what I'm doing. As such, if I wrote something wrong here, go yell at me on discord or something.

## Instructions
1. Clone the github. This can be done by running `git clone https://github.com/solonovamax/Qev.git`
2. Import into IntelliJ or your IDE of choice.
3. Run the gradle dependencies task. This will install all the required libraries
4. Create a new artifact that contains the following files:
    - The manifest file (.\src\main\resources\META-INF\MANIFEST.MF)
    - Everything within the resources folder (.\src\main\resources)
    - All the libraries installed by gradle
5. Build the artifact that you have just created.
6. Run this artifact.
    - The first time you run it, with will generate a file where you need to input information. It requires your discord bot token, the id of the owner of the bot, the default prefix, a YouTube api key, an imgur API key, and the support server.
7. After adding all the required things, run the bot again and it will start. You can then invite it like any normal bot.
