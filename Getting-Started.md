This page guides you through setting up your local environment to run **campus-plug67**.
# 📋 Prerequisites
Before you start, make sure you have installed:
* Node.js (v18 or higher recommended)
* Git
* Package Manager: npm or yarn
# ⚙️ Local Installation
1. Clone the repository
`git clone https://github.com
cd campus-plug67`
2. Install dependencies:
`npm install`
3. Environment Setup:
Create a `.env` file in the root directory and add your keys:
`PORT=5000
DATABASE_URL=your_database_url
JWT_SECRET=your_secret_key`
4. Run the application:
`npm run dev`