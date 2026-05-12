# Text-to-Learn: AI-Powered Course Generator

**Text-to-Learn** is a web app that takes any topic you want to learn about and automatically turns it into a structured mini-course. It creates video lessons, interactive slides, and a voice reading the content out loud to you. 

## How It Works (The Structure)
The app breaks down your topic into bite-sized, easy-to-learn pieces:
* **Topic to Course:** You type in a topic, and the AI designs a full course outline.
* **Course to Chapters:** The course is split into up to 3 main chapters.
* **Chapters to Lessons:** Each chapter is broken down into smaller lessons, which are shown as animated slides with a voiceover. 

## Top Features
* **Instant Course Creation:** Just type what you want to learn, and the AI does the rest.
* **Video & Audio:** The app builds interactive video slides and uses AI to generate a natural-sounding voiceover for the lessons.
* **Saved to Your Account:** Secure login ensures that any course you create is saved to your personal library so you can return to it later.
* **Works Anywhere:** The design is fully responsive, meaning it looks great on both your phone and your computer.
* **Watch or Read:** You can watch the lessons like a video, or you can switch to a "Notes View" to just read the slides and text at your own pace.

## How to Use the App
1. **Pick a Topic:** Go to the homepage and type in what you want to learn.
2. **Sign In:** Create an account or log in securely.
3. **Generate:** The AI quickly builds your course outline.
4. **Create Media:** The app automatically generates the slides and the voiceover audio for each chapter.
5. **Learn:** Sit back and watch your custom course!

## Tools & Technology Used
We kept the tech stack modern and fast:
* **Website Building:** Next.js and React (for the structure) and Tailwind CSS (for the styling).
* **AI Brains:** Azure OpenAI (to write the course and slides) and Fonada (to create the voiceover).
* **Video Engine:** Remotion (to turn the code and audio into a playable video).
* **Database & Storage:** PostgreSQL (to save user data and courses) and Azure (to store the audio files).
* **Security:** Clerk (for user login).

## How to Run It on Your Own Computer
If you want to download the code and run it yourself:
1. Download the code from the repository.
2. Open your terminal and run `npm install` to get all the required packages.
3. Create a `.env.local` file and add in your API keys (for Azure, Clerk, Fonada, and your database).
4. Push the database setup by running `npx drizzle-kit push`.
5. Start the app by running `npm run dev`.
6. Open your web browser and go to `localhost:3000`.

## What We Want to Add in the Future (Current Limitations)
Right now, the app works great, but it generates audio one chapter at a time, which can take a minute. You also can't edit the course once it's made. In the future, we want to add:
* Downloadable PDF summaries.
* Interactive quizzes to test what you learned.
* The ability to edit the text on the slides yourself.
* Faster audio generation.
* More voice options and multiple languages.