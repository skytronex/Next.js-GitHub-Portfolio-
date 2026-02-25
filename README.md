# Next.js-GitHub-Portfolio-
My top projects

Setup & Deployment Guide: Antonio Walker Portfolio

Follow these steps to clone the project into your IDE (Antigravity) and push updates to your GitHub repository: https://github.com/skytronex/Next.js-GitHub-Portfolio-.git.

1. Clone to your IDE

Open your terminal in the Antigravity IDE and run the following commands to pull the repository:

# Clone the repository
git clone [https://github.com/skytronex/Next.js-GitHub-Portfolio-.git](https://github.com/skytronex/Next.js-GitHub-Portfolio-.git)

# Enter the project directory
cd Next.js-GitHub-Portfolio-


2. Initialize and Install Dependencies

If you are starting from a fresh Next.js installation as previously planned:

# Create a new Next.js app if the repo is empty
npx create-next-app@latest . --tailwind --eslint

# Install required icons library
npm install lucide-react


3. Apply the Portfolio Code

Open app/page.js (or pages/index.js).

Delete the existing code.

Copy and paste the entire content of portfolio.jsx into that file.

4. Run the Development Server

To see your changes live in the IDE preview:

npm run dev


The app should now be running, typically on http://localhost:3000.

5. Push Updates to GitHub

Once you have customized your profile and verified the "google" username has been replaced with your own, push the final version:

# Stage changes
git add .

# Commit changes
git commit -m "Update: Added Skytronex theme, animations, and GitHub API integration"

# Push to main
git push origin main


6. Deployment (Vercel/Netlify)

For a permanent live link:

Go to Vercel.com.

Click New Project.

Select your Next.js-GitHub-Portfolio- repository.

Click Deploy.

Reminder: Ensure you have updated the githubUsername in portfolio.jsx to your own GitHub handle so the "Featured Projects" section displays your work!
